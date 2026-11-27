# Grafana Alloy for TOS 7

This package runs Grafana Alloy 1.22.0 as UID and GID `473`. On the NAS, open `http://127.0.0.1:19293` for diagnostics and configure local applications to export OTLP over HTTP to `http://127.0.0.1:19294`. Both published ports bind to the NAS loopback. To view diagnostics from a workstation with NAS SSH access, forward the NAS port with `ssh -L 19293:127.0.0.1:19293 user@NAS` and open the forwarded address.

The initial pipeline writes OpenTelemetry records to `telemetry.jsonl` in the app's `DockerAppData/grafana-alloy` directory. This file exporter is a public-preview component in Alloy 1.22.0. To use a different destination, stop the app, edit `config.alloy` in the same directory, and restart the app. Preserve the service account's access to the configuration and the `state` directory. Keep the data directory protected. To clear the local JSONL export, stop the app, remove or secure its existing export file, then start the app. The starter configuration appends to the file, so manage file size and retention for ongoing collection.

[Privacy policy](PRIVACY.md) · [Grafana Alloy configuration guide](https://grafana.com/docs/alloy/latest/configure/) · [Upstream license](https://github.com/grafana/alloy/blob/v1.22.0/LICENSE)
