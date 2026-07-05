# k8s-platform

Helm charts and compose files for deploying the Heliora Labss stack:

- edge-gateway, telemetry-ingest, control-api, auth-service, fleet-dashboard
- kafka (topics device.telemetry.raw / device.telemetry.parsed / device.commands are created by
  the `kafka-init` job)
- postgres `heliora_fleet`, S3 IRSA for `telemetry-lake`
