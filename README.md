# Support agent productivity

**[▶ Try it live](https://renec003-cpu.github.io/support-agent-productivity/)** — no install, works in your browser.

![Dashboard screenshot](screenshot.webp)

*By [Rene Cordova](https://renec003-cpu.github.io/) — Director, Global Software Customer Support (IDEXX), now building with AI. Open to Director/VP support & CX roles, remote or Greater Boston: [LinkedIn](https://www.linkedin.com/in/renecordova/) · renec003@gmail.com*

A one-page dashboard for coaching customer support agents. It shows each agent's metrics against targets, and what they needed help with.

All agents, cases, metrics and the product are made up. No real employee or customer data is included.

## What it shows

- **Agent:** ASA, AHT, ACW, abandon rate, CSAT and backlog, with a daily trend for each
- **Knowledge gaps:** past help requests by topic, showing whether to coach the agent or write a new article
- **Team:** all agents side by side
- **Help requests:** 36 sample troubleshooting records
- **Knowledge base:** nine sample articles
- **Data:** daily metrics for October 1 to December 31, 2026

## How to use it

Open the [live dashboard](https://renec003-cpu.github.io/support-agent-productivity/), or download `index.html` and open it in a browser. There is nothing to install, and it works offline.

To try other metrics, open **Data**, then **Use your own data**, and paste a CSV with these columns:

```
date,agent,offered,abandoned,asa_sec,talk_sec,acw_sec,csat_responses,csat_positive,backlog
```

Pasted data stays in the browser tab. Help requests and articles are sample records in the page's code.

## How the numbers work

- Period totals are weighted by contact volume, not averaged from daily averages.
- AHT is talk and hold time plus after-call work.
- CSAT is the share of survey replies scoring 4 or 5 out of 5.
- Targets are examples. Change them in the `METRICS` list in `index.html`.

ASA and abandon rate also depend on staffing and routing, so this is meant for coaching, not ranking people.

## About

Built with Claude as a learning project.
