# Coding agents in an operational context

This repository provides a playground to experiment with coding agents in an operational context. The goal is to explore how coding agents can be used to for IT operations.

# Demos

We have two demos in this repository:
- `analyse-log-file`: Simple demo that shows how to use a coding agent to analyse a log file and extract useful information from it.
- `flog-promtail-loki-grafana`: More complex demo that shows how to use a coding agent to interact with apis and services.

# Getting started

## analyse-log-file

run
```bash
cd analyse-log-file
./download_logs.sh
```
to download the log files used in the demo.

Then, ask your coding agent a prompt like
```markdown
We have received alerts of suspicious activity on our OpenSSH server. We have collected the log files from the server and we want to analyse them to extract useful information. Can you help us analyse them and extract useful information?
```

## flog-promtail-loki-grafana

To run the `flog-promtail-loki-grafana` demo, you need to have Docker installed on your machine. Then, run the following command to start the services:
```bash
docker compose up -d
```

Then ask your coding agent a prompt like
```markdown
Some users report elevated error rates on our application. Can you query the loki instance to see which users are affected by the elevated error rates and which errors they are experiencing?
```
