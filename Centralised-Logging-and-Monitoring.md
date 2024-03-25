# Centralised Logging and Monitoring

DiSSCo uses the [Elastic Stack](https://www.elastic.co/elastic-cloud-kubernetes#logs) as a centralised solution for its monitoring and logging solution.
Elasticsearch is used broadly within the DiSSCo infrastructure, so it makes sense to extend this for system logging and monitoring.
It provides functionality to search and visualize metrics and logging and many features function out-of-the-box.

## Logging
As logging tool we use [Filebeat](https://www.elastic.co/beats/filebeat) from Elastic.
Filebeat is a lightweight application which collects and parses log lines from applications.
These log lines are then pushed with additional metadata towards elasticsearch.
For Traefik we use a specific [Traefik Filebeat module](https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-module-traefik.html) which immediately parses the log correctly.
This module is added to the application via a kubernetes annotation, see the [Traefik deployment file](https://github.com/DiSSCo/dissco-core-deployment/blob/main/test/traefik/deployment.yaml).
For Java applications it is a bit more complex as we need our own parser and Java can throw multiline exceptions.
This is why we made added our own Java processor to the filebeat configuration.
This processor will only apply for applications which has the label `language: java`.
Additionally, we added the annotation for the [multiline Filebeat pattern](https://www.elastic.co/guide/en/beats/filebeat/current/multiline-examples.html) to process exceptions correctly.
The current retention for application logs is set in elasticsearch on 7 days to limit the memory impact.

## Monitoring
Collecting monitoring information is done by [Metricbeat](https://www.elastic.co/guide/en/beats/metricbeat/current/metricbeat-overview.html).
It is similar to Filebeat but instead of the log lines, Metricbeat collects information about the system.
It will poll the metrics endpoint and send the information to Elasticsearch.
In Elasticsearch we can aggregate the data and within Kibana can create dashboards to monitor the system.
The current retention for metrics is set in elasticsearch on 7 days to limit the memory impact.

## Visualisation
In [Kibana](https://www.elastic.co/kibana) we can monitor the system en create dashboards with the available information from File/Metricbeat.
Some default dashboards and visualisations have been created out-of-the-box, such as a dashboard for Traefik.
A DiSSCo specific dashboard needs to be created and Kibana needs to be a public endpoint maybe with whitelist.

## Alerts
Alerts to Slack are not part of the community version of Elastic Stack, see [here](https://www.elastic.co/subscriptions).
We need to review if we can use a workaround.


