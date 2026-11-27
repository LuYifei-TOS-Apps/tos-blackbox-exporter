# Blackbox Exporter on TOS privacy policy

The NAS administrator operates the exporter and controls its clients, destinations, proxy and logs.

## Processing and storage

The exporter processes configured probe options, destinations and response details to calculate metrics. Recent probe logs can include target addresses, error details and timestamps. The package uses no data volume. Separate monitoring clients can store returned metrics and destination labels.

## Sharing and external services

The exporter listens on NAS loopback by default. When it receives a probe request, it contacts the specified destination and returns metrics to the requesting monitoring client. The destination receives protocol and connection details necessary for the probe. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub.

## Retention and data requests

The administrator manages access, probe targets, logging and any metric retention configured in separate monitoring clients. Leave out private targets, request details and credentials when reporting packaging issues.
