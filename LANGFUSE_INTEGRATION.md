# Langfuse Telemetry Integration for Letta

## Problem

Letta's OpenTelemetry setup uses **gRPC** exporter (`OTLPSpanExporter` from `opentelemetry.exporter.otlp.proto.grpc`), but Langfuse **only supports HTTP/protobuf** for its OTEL endpoint.

From Langfuse docs: "Please note that Langfuse does not support gRPC for the OpenTelemetry endpoint. Please use HTTP/protobuf instead."

## Current State

- Letta OTEL code: `letta/otel/tracing.py` line ~121 uses `OTLPSpanExporter` (gRPC)
- Your .env has HTTP endpoint which won't work with gRPC exporter

## Solution Options

### Option 1: Add OTEL Collector (Recommended - No Code Changes)

Add an OpenTelemetry Collector container that:
- Receives gRPC from Letta on port 4317
- Forwards to Langfuse via HTTP/protobuf

**Files to create/modify in parent directory (`../`):**

1. Create `otel-collector-config.yaml`:
```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024

exporters:
  otlphttp:
    endpoint: http://host.docker.internal:3044/api/public/otel
    headers:
      Authorization: "Basic <BASE64_ENCODED_KEYS>"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp]
```

Generate the base64 auth string:
```bash
echo -n "pk-lf-9fd6eeea-bc15-45ff-ac29-003fab1dd55d:sk-lf-6a1000f2-17dd-4212-b1fb-93778b734578" | base64
```

2. Update `compose.yaml` - add OTEL Collector service:
```yaml
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    volumes:
      - ./otel-collector-config.yaml:/etc/otelcol-contrib/config.yaml
    ports:
      - "4317:4317"
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

3. Update `.env`:
```
LETTA_OTEL_EXPORTER_OTLP_ENDPOINT=otel-collector:4317
```
(Remove the HTTP URL, use the collector's gRPC endpoint)

4. Update `letta_server` in compose.yaml to depend on otel-collector

### Option 2: Modify Letta Code (Alternative)

Change `letta/otel/tracing.py` to use HTTP exporter instead of gRPC:

```python
# Change this import:
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

# To:
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
```

And update the exporter initialization to handle headers for auth.

## Recommendation

Use **Option 1** (OTEL Collector) because:
- No code changes to Letta
- More flexible (can add other exporters later)
- Standard pattern in observability setups
- Collector handles retries, batching, etc.
