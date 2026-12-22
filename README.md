# LE Pulse

![LE Pulse console, Overview screen: summary tiles above the list of 52 monitors with state, type, latency, 24-hour uptime and last error, next to open incidents, response times and recent alerts (lab copy, invented data)](assets/le-pulse-overview.png)

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs around the clock on my own server and monitors my real services.

LE Pulse is a self-hosted monitoring system for one operator and a handful of hosts. It checks websites, ports, DNS names, certificates, databases and cron jobs, opens an incident when a check keeps failing, sends the alert to Telegram, a webhook or e-mail, and publishes a status page. A small agent adds host metrics, logs, containers and processes, and the same console shows traces, application errors and real-user page speed, so one tool answers "is it down" and "why".

## Tech stack

| Layer | Technologies |
|---|---|
| Server and agent | Rust, axum, tokio |
| State | SQLite (monitors, incidents, alert log, settings) |
| Telemetry | ClickHouse (metrics, logs, processes, spans, errors, page views) |
| Console and status page | HTML, CSS, JavaScript, SVG charts, strict Content Security Policy |
| Agent sources | `/proc` and `/sys`, Docker, journald, log files, eBPF, OpenTelemetry (OTLP) |
| Alert channels | Telegram, JSON webhook (Slack, Discord, Teams), SMTP |

## Uptime monitors

The Monitors screen lists every check with its state, type, latency, 24-hour uptime and last error; selecting one shows its settings, a response-time chart, the last 60 results as a strip of beads and the most recent checks with their detail text. **Check now**, **Pause**, **Edit** and **Delete** act on the selected monitor.

![Monitors screen: 36 checks of every type with the selected website check, its 24-hour response-time chart, result beads and recent checks (lab copy, invented data)](assets/le-pulse-monitor.png)

The check types are HTTP(S) with accepted status codes and a keyword that must be present or absent, TCP port, UDP port, ping (ICMP echo), DNS name with an optional expected address, TLS certificate expiry with full verification (default warning 14 days ahead), domain registration expiry read from RDAP (default warning 30 days ahead), SMTP, POP and IMAP greetings (the check never logs in), and browser checks. A browser check opens the page in headless Chromium and judges what a visitor sees: visible text, a CSS selector that must be visible and, optionally, JavaScript errors; on failure it keeps a screenshot of the page. Browser checks run at most every 5 minutes, one browser at a time.

Database monitors cover PostgreSQL and TimescaleDB, Redis, MariaDB and MySQL, InfluxDB 1.x, and the Apache and nginx status pages. They report whether the server answers and record its own statistics as metrics, so charts and alert rules can use them. Passwords are never stored in the database; a monitor names an environment variable that holds the password. **Databases** in the Monitors screen lists the databases found on the machine (Docker containers and listening loopback ports, each confirmed in the database's own protocol without logging in) and opens the monitor form pre-filled for any of them. Nothing is added automatically.

Heartbeat monitors watch cron jobs and services that call in instead of being called: each gets a secret URL, and a `GET` or `POST` to it records a check-in. A heartbeat fails when no check-in arrives within its period plus a grace time (60 seconds by default).

Each monitor has its own interval (10 seconds to 24 hours), timeout and number of confirmations. One recurring maintenance window per monitor (from and to time, weekdays, time zone) stops its checks, incidents and notifications while it is active.

## Incidents and timeline

An incident opens after a set number of failed checks in a row (2 by default; heartbeats and rules open on the first) and resolves on the first successful check, or after an optional recovery period of consecutive good checks. Every step lands in the incident's timeline: opened with the failure cause, acknowledged, reminders, resolved. The Incidents screen lists open and past incidents with their duration and cause; **Acknowledge** stops the reminders.

![Incidents screen: open, acknowledged and resolved incidents with duration and cause, and the timeline of the selected one (lab copy, invented data)](assets/le-pulse-incident.png)

## Alerts

Telegram, a JSON webhook and SMTP e-mail (port 587 with STARTTLS or 465 with TLS) are set up and tested on the Alerts screen and apply immediately, with no restart. The screen never shows a stored secret again, only its last four characters. Each channel is an engineer channel (full alert), a customer channel (a short notice for monitors shown on the status page) or both, and **Send samples** sends one example of every alert type marked as a sample.

New incidents and recoveries are always sent. Reminders repeat every 30 minutes by default until someone acknowledges, and quiet hours hold reminders back. A per-minute throttle caps the number of messages (20 by default); a failed delivery caused by a network error, HTTP 429 or 5xx, or a temporary SMTP error is retried after 5 seconds, 30 seconds, 2 minutes and 5 minutes. Every attempt, successful or failed, is written to the alert log on the same screen. A network access list on the same screen restricts which addresses may open the console at all, before any token check; a list that would lock out the current address is refused.

![Alerts screen: the alert log with channel, result and incident, next to the Telegram, webhook and e-mail settings and the network access list (lab copy, invented data)](assets/le-pulse-alerts.png)

## Public status page

The status page lists the monitors marked public, each with its state (operational, degraded, down, maintenance), 24-hour, 7-day and 30-day uptime and a strip of 30 daily bars, followed by the incidents of the last 30 days. It shows names and states only, never error details, and refreshes every minute.

![Public status page: services with state, uptime percentages and 30 daily bars (lab copy, invented data)](assets/le-pulse-status.png)

## Host telemetry agent

`pulse-agent` is one small process per watched host. Every 10 seconds it reads CPU (usage, iowait, steal), load, memory and swap, disk space, inodes and I/O per device, network per physical interface, and TCP retransmits and connections from `/proc` and `/sys`. It ranks the busiest processes by CPU and by memory, reporting the short process name only because command lines often hold secrets, and it lists Docker containers with CPU, memory, limit and process count from the cgroup files. Logs come from journald, resuming at a saved cursor, and from named log files with rotation and truncation handled. While the server is unreachable the agent retries with backoff from a bounded buffer and drops the oldest rows first, counting them. An agent token can only send data, so a taken-over host cannot read or change anything.

With the eBPF probes enabled (they need the `CAP_BPF` and `CAP_PERFMON` capabilities) the agent also records HTTP request rate, errors and latency per service, outgoing TCP connections per process or container with failures and handshake time, and sampled request spans, without changing the applications.

![Host screen: summary tiles, 17 time-series charts from CPU, memory, disk and network to HTTP requests, errors and latency per service, and the process and container tables (lab copy, invented data)](assets/le-pulse-host.png)

![Hosts screen: ten hosts with CPU, memory, disk, load and agent state (lab copy, invented data)](assets/le-pulse-hosts.png)

The Hosts screen lists every reporting host and opens a per-host view with charts, time ranges from 15 minutes to 7 days, hover values, and process and container tables. **Alert** on a chart turns it into a rule, and **+ Dashboard** adds it to a dashboard.

## Alert rules on telemetry

Rules are evaluated by the same incident and alert engine as the uptime checks. A metric rule compares the average, maximum or minimum of a metric (optionally one mount, device, interface or container) over a window with a threshold, and can alert on a trend such as a disk filling within a number of hours. A log rule counts lines with a text and/or level in a window. An agent rule fires when a host sends nothing for a set time. An SQL rule alerts on any read-only ClickHouse query. A real-user rule judges Web Vitals and JavaScript errors from a site's page views. Every rule can choose whether missing data counts as a failure.

![Alert rules screen: 16 metric, log, agent, SQL and real-user rules with the selected disk rule and its recent evaluations (lab copy, invented data)](assets/le-pulse-rules.png)

## Logs

The Logs screen filters by host, unit and level and searches text. A volume histogram splits lines by level, a list shows the top units, live tail follows new lines, and **load older** pages back. **Alert** turns the current filter into a log rule. Units or application names can be put on an ignore list (with a `*` wildcard): their lines no longer count for log rules and are hidden unless "Show their lines" is on, and every change is written to the alert log.

![Logs screen: level histogram, log lines with host, unit and level, top units and the ignore list (lab copy, invented data)](assets/le-pulse-logs.png)

## Dashboards

A dashboard is a saved grid of panels, each one a host chart or a read-only SQL query shown as a table or a line chart. Panels are added with **+ Dashboard** on a host chart or the SQL screen, or in the dashboard's edit mode, and each panel takes a third, half, two thirds or the full width of the row.

![Dashboard with 14 panels: host charts for CPU, HTTP requests, latency, disk, memory and network next to SQL panels for errors, slow routes, orders and disks (lab copy, invented data)](assets/le-pulse-dashboards.png)

## SQL and storage

The SQL screen runs read-only queries over the `metrics`, `logs` and `processes` tables, limited to 10 seconds and 1,000 rows, with example queries, and a query can become a dashboard panel or an alert rule. Next to it, the storage panel shows the ClickHouse size, per-table rows, size, compression ratio and oldest row, the ingest counters and the retention (30 days of metrics, 14 of logs, 7 of processes, 7 of traces by default, all configurable).

![SQL screen: a query for errors and warnings per unit with its result, next to the telemetry store and its table sizes (lab copy, invented data)](assets/le-pulse-sql.png)

## Traces

Applications that speak OpenTelemetry send traces, logs and metrics to the server's OTLP endpoints with the agent token, and eBPF-sampled requests appear as spans for services that send nothing. The Traces screen lists traces with root span, service, span count, errors and duration, filters by service, minimum duration, text or trace id, and shows a per-service summary. A trace opens as a waterfall of nested spans with a button to its logs.

![Traces screen: recent traces with root span, services, span count, errors and duration, and a summary per service (lab copy, invented data)](assets/le-pulse-traces.png)

![Trace waterfall: a checkout request with 13 nested spans across 7 services and their durations (lab copy, invented data)](assets/le-pulse-trace.png)

## Application errors

Tracebacks and panics found in journald and Docker logs, in OTLP exceptions and in application log files are assembled into one event each and grouped by service, error type and the frame where it was raised. The Errors screen shows each group with its count, first and last seen, and **Resolve** and **Ignore** actions. A new or returned group raises one alert, at most 6 an hour, naming the service, type, file and function only; the message and the stack never leave the console because they can hold tokens and URLs. A resolved group that occurs again is reopened. Errors that existed before the feature was switched on are listed without an alert during a first 24-hour learning period.

![Errors screen: open error groups with service, place in code, count, first and last seen and Resolve and Ignore buttons (lab copy, invented data)](assets/le-pulse-errors.png)

## Real users

A one-line JavaScript tag, about 2 KB gzipped, sends each page view's path (without query), referrer host, TTFB, FCP, LCP, INP and CLS and up to five JavaScript errors to a write-only collector. It uses no cookies and no storage, and the visitor's IP address is never stored. The Real users screen shows Web Vitals graded against Google's thresholds at the 75th percentile, pages, referrers and error lists per site; sites and their allowed origins are managed on the same screen, which also shows the snippet to paste.

![Real users screen: page views, JavaScript errors and Web Vitals tiles, traffic and vitals charts, pages, referrers, errors, browsers, devices and countries (lab copy, invented data)](assets/le-pulse-real-users.png)

## Service map

The Service map screen draws who talks to whom on a host from the eBPF connection records: client processes or containers on the left, destinations on the right, one curve per edge, with connects per second, failed connects per second, handshake time and traffic in both directions over a window of up to 24 hours, plus a table of every edge.

![Service map: processes on the left linked to destinations on the right, failing connections in red, above the table of connections (lab copy, invented data)](assets/le-pulse-service-map.png)

## Console

The console is a single page with a labelled side panel (collapsible, remembered, a drawer on phones), one scrollbar per screen and no sideways scrolling; the layout is measured at 390, 820, 1440, 1920 and 2560 pixels. It sets a strict Content Security Policy with no inline script or style, builds its DOM without `innerHTML`, and can be served over HTTPS with a self-signed certificate. The admin token and the agent token are separate, and monitors can target internal addresses by design, so the API is admin-only.

---

Private code: [le-pulse](https://github.com/logicencoder/le-pulse)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
