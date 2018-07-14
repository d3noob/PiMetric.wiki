The framework for PiMetric was designed around trying to combine logical functions.
 
# Overview

![Structural overview](https://github.com/d3noob/PiMetric/raw/master/img/PiMetricOverview.png)

It uses the concept of 'metrics'. Each 'metric' has a measurable value which is recorded and evaluated for correct operation.

![The metric checking process](https://github.com/d3noob/PiMetric/raw/master/img/MetricChecking.png)

Examples of the type of metrics include;

- Data pulled from SNMP requests (hard drive space, memory, CPU load)
- Information scraped from a web page.
- Values parsed from a text file (logs)
- HTTP RESTful/API queries (via Nagios, bespoke systems, external providers)
- Database content
