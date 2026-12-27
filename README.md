# LE Pulse

![LE Pulse console, Overview screen: summary tiles above the list of 52 monitors with state, type, latency, 24-hour uptime and last error, next to open incidents, response times and recent alerts (lab copy, invented data)](assets/le-pulse-overview.png)

LE Pulse was another thing I wanted to try, to put new findings to use. One of them is monitoring at a low level, right from the Linux kernel, and it is tested and working.

A usual monitor tells you that something is down. LE Pulse also helps you find out why. It checks websites, ports, certificates, databases and cron jobs, writes to you when something fails and has a status page for others. A small agent on each machine reads what is going on in the system itself, down to the Linux kernel, and the logs, errors and slow requests are in the same place. It runs on your own server and is made for one person who looks after a few machines.

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs around the clock on my own server and monitors my real services.

## Tech stack

| Layer | Technologies |
|---|---|
| Server and agent | Rust, axum, tokio |
| Settings and incidents | SQLite |
| Telemetry | ClickHouse |
| Console and status page | HTML, CSS, JavaScript, SVG charts |
| Agent sources | `/proc` and `/sys`, Docker, journald, log files, eBPF, OpenTelemetry (OTLP) |
| Alert channels | Telegram, JSON webhook (Slack, Discord, Teams), SMTP |

## Uptime monitors

The first thing you want to know is whether everything is up. The Monitors screen lists every check with its state, response time, uptime for the last 24 hours and last error. Click one and you see its chart, the last 60 results as a strip of beads and what each check found. From there you can run it at once, pause it, change it or delete it.

![Monitors screen: 36 checks of every type with the selected website check, its 24-hour response-time chart, result beads and recent checks (lab copy, invented data)](assets/le-pulse-monitor.png)

You can watch a website and say which text must or must not be on it, a TCP or UDP port, a ping, a DNS name, or a mail server (SMTP, POP or IMAP, it never logs in). It also warns you before a certificate expires (14 days ahead by default) or a domain (30 days ahead).

A website can answer "OK" and still be broken for the visitor. For that there is a browser check: it opens the page in a real browser without a window, looks whether the text or element is really visible, can watch for JavaScript errors, and keeps a screenshot when it fails. It runs at most every 5 minutes, one browser at a time.

Databases can be watched too: PostgreSQL and TimescaleDB, Redis, MariaDB and MySQL, InfluxDB 1.x, and also the status pages of Apache and nginx. Besides "it answers", their own statistics are recorded for charts and alerts. The app finds the databases on the machine by itself and prepares the form for you, but adds nothing without you.

Cron jobs work the other way round, they report themselves. Each calls when it finishes, and when it does not call in time, you hear about it.

Each monitor has its own interval, from 10 seconds to 24 hours, and its own number of confirmations. For planned work you can set a maintenance window, and it stays quiet during that time.

## Incidents and timeline

One failed check does not have to mean anything, so an incident opens only after several in a row, 2 by default. Heartbeats and rules open it on the first one. It closes with the first good check, or after a recovery time if you set one.

The newest incident is open on the right, with the last 24 hours of its monitor and the other incidents it had. Everything is written into its timeline: when it started and why, who took it over, the reminders and the end. When you press **Acknowledge**, the reminders stop, because you already know about it.

![Incidents screen: open, acknowledged and resolved incidents with duration and cause; on the right the selected one with its timeline, the monitor's last 24 hours and its other incidents (lab copy, invented data)](assets/le-pulse-incident.png)

## Alerts

Alerts go to Telegram, a JSON webhook or e-mail. You set them up and test them right on this screen, without a restart, and **Send samples** shows you what each kind of message looks like. Some channels can get the full technical message and others only a short notice for customers.

You always hear about a new incident and about the recovery. Reminders come every 30 minutes until somebody acknowledges, and quiet hours hold them back. So that one big failure does not flood your phone, you decide how many messages may come at once. Every message is in the log.

![Alerts screen: the alert log with channel, result and incident, next to the Telegram, webhook and e-mail settings and the network access list (lab copy, invented data)](assets/le-pulse-alerts.png)

## Public status page

If other people depend on your services, give them this page and they do not have to ask you. It shows the monitors you marked as public, their uptime for 24 hours, 7 days and 30 days, a bar for each of the last 30 days and the latest incidents. Only names and states are there, never the details of an error.

![Public status page: services with state, uptime percentages and 30 daily bars (lab copy, invented data)](assets/le-pulse-status.png)

## Host telemetry agent

This is the low-level part. A small program, `pulse-agent`, runs on each machine and every 10 seconds reads straight from the Linux kernel, from `/proc` and `/sys`, what the processor, memory, swap, disks and network are doing. It also sees which processes and Docker containers take the most, and collects logs from journald and from the files you name.

When the connection drops for a while, the data are not lost.

With eBPF switched on it goes one level deeper. It watches in the kernel how many HTTP requests each service handles, how many fail and how long they take, and which process connects where. The applications do not have to be changed at all.

![Host screen: summary tiles, 18 time-series charts from CPU, memory, disk and network to HTTP requests, errors and latency per service, and the process and container tables (lab copy, invented data)](assets/le-pulse-host.png)

![Hosts screen: ten hosts with CPU, memory, load, disk, network and agent state, and below them the last hour of one host in charts (lab copy, invented data)](assets/le-pulse-hosts.png)

All machines are together on the Hosts screen, with the last hour of the one you choose under the table, and each opens into its charts, from the last 15 minutes to 7 days, with its processes and containers. When a chart shows something you want to keep an eye on, **Alert** makes a rule from it and **+ Dashboard** puts it on a dashboard.

## Alert rules on telemetry

A rule can be simple: tell me when the disk is over a certain level. It can also look ahead and warn you that the disk will be full in a few hours, which is much more useful.

There are rules for metrics, for the number of lines in a log, for a machine that went silent, for page speed and JavaScript errors of real visitors, and for any read-only SQL query. For each one you choose whether missing data counts as a problem.

![Alert rules screen: 16 metric, log, agent, SQL and real-user rules with the selected disk rule and its recent evaluations (lab copy, invented data)](assets/le-pulse-rules.png)

## Logs

Logs from all machines are in one place, so you do not have to log in to each of them. You can filter by machine, service and level, search in the text, follow new lines live or go back in time. The chart above shows when the errors started to grow.

Some programs write nonsense all the time. Put them on the ignore list, and their lines are hidden and do not raise alerts. And when you find a line you want to know about next time, **Alert** makes a rule from the current filter.

![Logs screen: level histogram, log lines with host, unit and level, top units and the ignore list (lab copy, invented data)](assets/le-pulse-logs.png)

## Dashboards

Put the charts you look at most on one page. A panel can be a chart of a machine or the result of an SQL query, as a table or a line, and you choose how wide it is: a third, a half, two thirds or the whole row. The list of dashboards shows a preview of one under the table.

![Dashboard with 14 panels: host charts for CPU, HTTP requests, latency, disk, memory and network next to SQL panels for errors, slow routes, orders and disks (lab copy, invented data)](assets/le-pulse-dashboards.png)

## SQL and storage

When the ready-made screens do not have the answer, you can ask the data directly. Queries run over metrics, logs, processes, traces, errors and page views. There are examples to start from and a list of the columns, and a good query can become a panel or an alert.

Next to it you see how much space the data takes and how long it is kept, and you can change it.

![SQL screen: a query for errors and warnings per unit with its result, next to the telemetry store, its table sizes and the columns you can query (lab copy, invented data)](assets/le-pulse-sql.png)

## Traces

One click on a website can go through many services. A trace shows the whole way of one request and how long each part took, so you see which one was slow. The slowest requests have their own list. Applications with OpenTelemetry send traces themselves, and for services that send nothing, sampled requests come from eBPF.

![Traces screen: recent traces with root span, services, span count, errors and duration, a summary per service and the slowest root spans (lab copy, invented data)](assets/le-pulse-traces.png)

You can filter by service, duration, text or trace id. An open trace is drawn as a waterfall, with a button to the logs of the same request. Under it is the own time of each step and each service, so you see where the time really went.

![Trace waterfall: a checkout request with 13 nested spans across 7 services, with the own time of each span and service below (lab copy, invented data)](assets/le-pulse-trace.png)

## Application errors

When a program falls over, it usually leaves a long error text somewhere in a log where nobody looks. LE Pulse collects these from journald, Docker, OpenTelemetry and log files, puts each one together and groups the same ones, so instead of a thousand lines you see one error with its count and when it was seen first and last.

A new error sends one alert, and the full text is in the console. Mark an error as resolved, and if it comes back it opens again.

![Errors screen: open error groups with service, place in code, count, first and last seen and Resolve and Ignore buttons (lab copy, invented data)](assets/le-pulse-errors.png)

## Real users

It is good to know how fast your page is for people who really visit it, not only for you. You paste one line into the page, about 2 KB, and see page views, where the visitors came from, loading times rated by Google's limits and JavaScript errors.

It uses no cookies and stores nothing in the visitor's browser, and the IP address is never saved.

![Real users screen: page views, JavaScript errors and Web Vitals tiles, traffic and vitals charts, pages, referrers, errors, browsers, devices and countries (lab copy, invented data)](assets/le-pulse-real-users.png)

## Service map

The Service map draws who talks to whom on a machine. Programs and containers are on the left, where they connect to is on the right, and connections that fail are red. The table below has every connection with its traffic, failures and response time, for up to the last 24 hours. It is made from what eBPF sees in the kernel, so nothing has to be set up in the applications.

![Service map: processes on the left linked to destinations on the right, failing connections in red, above the table of connections (lab copy, invented data)](assets/le-pulse-service-map.png)

## Console

Everything is on one page with a side panel that can be folded and turns into a drawer on a phone. It is measured from 390 to 2560 pixels wide, with no scrolling sideways.

---

Private code: [le-pulse](https://github.com/logicencoder/le-pulse)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
