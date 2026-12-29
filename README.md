# IT Asset Warranty

> Java web app with an overview dashboard and an alerts dashboard.

## About

Reads `data.csv` and flags each asset that matches this rule: warranty ends within 60 days. The included data is made-up sample data. Replace it with your own and refresh the page.

## Features

- Overview dashboard with counts by type
- Alerts dashboard
- CSV input, no external libraries

## Tech stack

Java 17 or newer, built-in HTTP server, HTML and CSS

## How to run

```bash
java App.java
```

Open http://localhost:8080. To run the check: `java App.java --test`.

The server listens on your own computer only and has no login.

## Results

### Overview

![Overview](results/overview.png)

### Alerts

![Alerts](results/alerts.png)

## License

MIT
