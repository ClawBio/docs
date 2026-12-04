---
title: Observability (OTLP export)
description: Send ClawBio's audit spans to Phoenix or any OpenTelemetry collector
---

# Observability (OTLP export)

Every `clawbio run` records an OpenTelemetry span. By default it goes only to a
local file. Set one environment variable and the same spans also go to a
tracing backend such as [Phoenix](https://github.com/Arize-ai/phoenix), or any
other OpenTelemetry collector that accepts OTLP over HTTP.

Export is off unless you turn it on. With it off, nothing leaves the machine and
the exporter package is not imported.

## What gets recorded

Each run writes one `skill_run` span. The audit module can also record a child
span per tool call (`tool_call()` in `clawbio/common/audit.py`, named
`execute_tool <tool>`), but no skill calls it yet.

By default spans are appended to `~/.clawbio/audit.jsonl`. Set
`CLAWBIO_AUDIT_LOG` to put that file somewhere else. A record looks like this:

```json
{
  "timestamp": "2026-12-03T11:03:47.550229+00:00",
  "event": "skill_run",
  "trace_id": "efa609a911178020a2378f63d21db624",
  "span_id": "8a0a4715fef492e0",
  "duration_ms": 159.267,
  "status": "OK",
  "gen_ai.agent.id": "pharmgx",
  "gen_ai.agent.version": "0.1.0",
  "openinference.span.kind": "CHAIN",
  "clawbio.sandbox.enabled": false,
  "output.value": "/home/you/pgx-out"
}
```

## Turn on export

1. Install the exporter, which is an optional extra:

    ```bash
    uv sync --extra otlp
    ```

2. Point `CLAWBIO_OTLP_ENDPOINT` at your collector, then run any skill:

    ```bash
    export CLAWBIO_OTLP_ENDPOINT=http://localhost:6006
    uv run --extra otlp python clawbio.py run pharmgx --demo --output /tmp/pgx
    ```

    Give the collector's base URL, or the full `/v1/traces` URL. ClawBio adds
    `/v1/traces` when it is missing.

ClawBio reads `CLAWBIO_OTLP_ENDPOINT`, not the standard
`OTEL_EXPORTER_OTLP_ENDPOINT`, so that an organisation-wide OTel setting doesn't
start sending spans that carry file paths to a collector nobody chose for
ClawBio.

If the variable is set but the extra is not installed, the run still completes,
and prints:

```text
clawbio: CLAWBIO_OTLP_ENDPOINT is set but the exporter is not installed (pip install 'clawbio[otlp]'); spans stay in the local audit log only.
```

## Quickstart with Phoenix

Phoenix runs on your own machine, so this setup keeps every span local.

```bash
uvx --from arize-phoenix phoenix serve      # UI and OTLP/HTTP on :6006
```

In a second terminal, run a skill as in [Turn on export](#turn-on-export). Then
open <http://localhost:6006>. The run appears under the **clawbio** project as a
`skill_run` span of kind `CHAIN`.

## Name the project

Spans carry `service.name=clawbio` and `openinference.project.name=clawbio`.
Phoenix groups traces by `openinference.project.name`. Override either one
with the standard OTel variables:

```bash
export OTEL_SERVICE_NAME=my-agent
export OTEL_RESOURCE_ATTRIBUTES=openinference.project.name=my-agent
```

## Nest ClawBio under your agent's trace

An agent that runs ClawBio as a subprocess can pass its current span in the
[W3C `TRACEPARENT`](https://www.w3.org/TR/trace-context/) variable. ClawBio's
`skill_run` span then joins the agent's trace as a child of that span:

```bash
TRACEPARENT=00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01 \
  uv run python clawbio.py run pharmgx --demo --output /tmp/pgx
# skill_run gets trace_id 0af7651916cd43dd8448eb211c80319c, parent b7ad6b7169203331
```

ClawBio records the span even if `TRACEPARENT` marks the trace as not sampled.
The local audit log keeps every run.

## What leaves the machine, and how to redact it

!!! warning "Spans carry file paths and command lines"
    A span can include the input file path, the output directory, each tool's
    command line and arguments, up to 500 characters of `stderr` on failure, and
    the error text. Those can contain sample identifiers. A collector on
    `localhost` keeps them on this machine. A remote collector does not, so use
    an `https://` URL and only send to one you are allowed to share this data with.

Two OpenInference flags replace values with `__REDACTED__`:

| Variable | Hides |
|---|---|
| `OPENINFERENCE_HIDE_INPUTS=true` | input path, tool command lines and arguments, error text, `stderr` |
| `OPENINFERENCE_HIDE_OUTPUTS=true` | output directory, tool exit codes, error text, `stderr` |

They hide values only. Span names, tool names and attribute keys are always
sent. The input checksum is not hidden either.

For the complete list of what ClawBio sends, skill by skill, see
[Data handling](https://github.com/ClawBio/ClawBio/blob/main/docs/data-handling.md).

## Environment variables

| Variable | Default | Effect |
|---|---|---|
| `CLAWBIO_OTLP_ENDPOINT` | unset | Turns on OTLP/HTTP export to this URL |
| `CLAWBIO_AUDIT_LOG` | `~/.clawbio/audit.jsonl` | Where the local JSONL log goes |
| `OTEL_SERVICE_NAME` | `clawbio` | `service.name` on every span |
| `OTEL_RESOURCE_ATTRIBUTES` | `openinference.project.name=clawbio` | Extra or overriding resource attributes |
| `OPENINFERENCE_HIDE_INPUTS` | unset | Redacts input values |
| `OPENINFERENCE_HIDE_OUTPUTS` | unset | Redacts output values |
| `TRACEPARENT` | unset | Parent span for the run |

## Troubleshooting

- **No traces in the backend.** Check that the extra is installed (look for the
  warning above), and that the endpoint takes OTLP over HTTP, not gRPC. Phoenix
  takes OTLP/HTTP on `:6006` and gRPC on `:4317`. ClawBio speaks HTTP, so use
  `:6006`.
- **A run pauses at the end and prints `Failed to export spans batch`.** The
  collector is down or unreachable. ClawBio flushes spans before it exits: it
  retries a refused connection for about 3 seconds, and waits up to 5 seconds
  for a collector that never answers. The run still exits normally, and the
  span is still in the local audit log.
