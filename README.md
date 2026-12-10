# OpenTelemetry Trace Propagation through a Message Broker (RabbitMQ)

> **In one sentence:** this project shows how to carry the *same* trace from a **producer** to a **consumer** even though they only talk through **RabbitMQ**, so that in **Jaeger** you see both sides joined into one trace.

---

## 📚 Table of contents

1. [What's the problem we're solving?](#-whats-the-problem-were-solving)
2. [The big idea (in plain words)](#-the-big-idea-in-plain-words)
3. [What's inside the box?](#-whats-inside-the-box)
4. [How to run it](#-how-to-run-it)
5. [How it works: the full flow](#-how-it-works-the-full-flow)
6. [How the code works, file by file](#-how-the-code-works-file-by-file)
7. [What you'll see in Jaeger](#-what-youll-see-in-jaeger)
8. [Glossary](#-glossary)
9. [Things to know / gotchas](#gotchas)
10. [Ideas for next steps](#-ideas-for-next-steps)
11. [Troubleshooting](#-troubleshooting)

---

## 🤔 What's the problem we're solving?

Imagine two services:

- **Service A (producer)** sends a message.
- **Service B (consumer)** receives it later from a queue.

With HTTP, tracing is easy: the trace info rides along in the HTTP headers automatically (if you use the instrumented libraries).

But with a **message broker** like RabbitMQ, there's no HTTP request between A and B. A drops a message in the queue, B picks it up. If you don't do anything special, Jaeger shows **two separate traces** that have nothing to do with each other:

```
Without propagation:            With propagation (this repo):

Trace 1: [producer]             Trace 1: [producer]
Trace 2: [consumer]                         └── [consumer]
  (no link between them 😢)       (same trace, parent → child 🎉)
```

**So the question is:** *"How do I get B to know which trace A was in?"*

**Answer:** put the trace info **inside the message headers**, and read it back on the other side. That's all this repo does.

---

## 💡 The big idea (in plain words)

Think of it like a **package with a tracking label**:

1. The producer starts a trace. OpenTelemetry gives it an ID.
2. The producer writes that ID on a "label" (the `traceparent` string) and **sticks it on the message** (as a RabbitMQ header).
3. The message travels through RabbitMQ.
4. The consumer reads the label, and tells OpenTelemetry: *"hey, I'm continuing **this** trace, not starting a new one."*
5. Both sides send their spans to Jaeger, and Jaeger connects them using that ID.

The "label" follows the **W3C Trace Context** standard. It looks like this:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                                │                │
             │  └── trace-id (32 hex chars)      │                └── flags (01 = sampled)
             └── version                         └── parent span-id (16 hex chars)
```

OpenTelemetry has two helper words for this:

| Word        | What it means                                                        | Where it happens here     |
|-------------|----------------------------------------------------------------------|---------------------------|
| **Inject**  | "Take the trace from my `context` and write it into these headers."  | `producer/producer.go`    |
| **Extract** | "Read these headers and give me a `context` that holds that trace."  | `consumer/consumer.go`    |

---

## 📦 What's inside the box?

### Tech used

| Thing                      | Why it's here                                                    |
|----------------------------|------------------------------------------------------------------|
| **Go 1.22+**               | The language of the app.                                         |
| **RabbitMQ**               | The message broker (the "mailbox" between producer and consumer).|
| **Jaeger (all-in-one)**    | Receives the traces and shows them in a web UI.                  |
| **OpenTelemetry Go SDK**   | Creates spans and sends them to Jaeger via OTLP/gRPC.            |
| **Docker Compose**         | Starts RabbitMQ and Jaeger with one command.                     |

### Folder layout

```
.
├── main.go                 # Entry point: sets up the queue, starts producer + consumer
├── producer/
│   └── producer.go         # Starts a span, INJECTS trace into headers, publishes 5 messages
├── consumer/
│   └── consumer.go         # Reads messages, EXTRACTS trace from headers, starts child span
├── pkg/
│   ├── otel/
│   │   └── otel.go         # Small wrapper: builds a tracer that exports to Jaeger (OTLP gRPC)
│   └── rabbitmq/
│       └── rabbitmq.go     # Small wrapper: connect, publish (with headers), consume
├── script/
│   └── script.go           # Creates the "example" queue before anything runs
├── docker-compose.yml      # RabbitMQ + Jaeger
├── makefile                # `make run` = start containers, wait, run the app
├── go.mod / go.sum
└── .gitignore
```

### The ports

| Port    | Service  | What it's for                                         |
|---------|----------|-------------------------------------------------------|
| `5672`  | RabbitMQ | AMQP: the app connects here.                          |
| `15672` | RabbitMQ | Management web UI → http://localhost:15672 (`root`/`root`) |
| `16686` | Jaeger   | Jaeger web UI → http://localhost:16686                |
| `4317`  | Jaeger   | OTLP over **gRPC**: our app sends spans here.         |
| `4318`  | Jaeger   | OTLP over HTTP (not used by this app, but open).      |

---

## 🚀 How to run it

### What you need first

- **Go** 1.22 or newer
- **Docker** with the **Compose** plugin (`docker compose`, not the old `docker-compose`)
- Ports `5672`, `15672`, `16686`, `4317` and `4318` free on your machine

### Option 1: the easy way (makefile)

```bash
make run
```

What this does, step by step:

1. `docker compose up --build -d` starts RabbitMQ and Jaeger in the background.
2. `sleep 15` waits 15 seconds, because RabbitMQ takes a moment to boot.
3. `go run main.go` runs the app.

### Option 2: step by step (handy when something breaks)

Start the containers:

```bash
docker compose up -d
```

Check they're up (both should say `running`):

```bash
docker compose ps
```

Wait until RabbitMQ is ready (look for "Server startup complete"):

```bash
docker logs -f rabbitmq
```

Run the app:

```bash
go run main.go
```

### What you'll see in the terminal

Something like this (the UUIDs will be different):

```
acess http://localhost:16686/ to check traces
[*] event sent - 1b0c7f3e-...
[*] event sent - 6a2d91aa-...
[*] event sent - ...
[*] event consume {"body": "1b0c7f3e-...", "header": "map[traceID:00-4bf9...-00f0...-01]"}
[*] event consume {"body": "6a2d91aa-...", "header": "map[traceID:00-4bf9...-00f0...-01]"}
...
```

Notice that **every message has the same `traceID` header**. More on why in the [gotchas](#gotchas).

> ⏳ **Wait about 5–10 seconds** before looking in Jaeger. Spans are sent in batches (every ~5s by default), not right away.

The app **keeps running forever** (`select {}` in `main.go`). Stop it with `Ctrl+C`.

### Seeing the traces

1. Open **http://localhost:16686**
2. In **Service**, pick `producer` (or `consumer`)
3. Click **Find Traces**
4. Open the trace: you should see the `producer` span with `consumer` spans under it.

### Cleaning up

```bash
docker compose down
```

---

## 🔄 How it works: the full flow

### 1. The big picture

```mermaid
flowchart LR
    subgraph App["Go app (one process)"]
        P["🟦 Producer<br/>span: producer"]
        C["🟩 Consumer<br/>span: consumer"]
    end

    R[("🐰 RabbitMQ<br/>queue: example")]
    J["🔍 Jaeger<br/>:16686 UI"]

    P -- "publish message<br/>+ header traceID=traceparent" --> R
    R -- "deliver message<br/>+ same header" --> C
    P -. "export span<br/>OTLP gRPC :4317" .-> J
    C -. "export span<br/>OTLP gRPC :4317" .-> J
```

### 2. What `main.go` does when you start the app

```mermaid
flowchart TD
    A([go run main.go]) --> B[Print Jaeger URL]
    B --> C["script.Script()<br/>connect to RabbitMQ<br/>declare queue 'example'"]
    C --> D{Queue OK?}
    D -- no --> X([💥 panic: can't connect / declare])
    D -- yes --> E["go producer.Producer()"]
    D -- yes --> F["go consumer.Consumer()"]
    E --> G["select {}<br/>block forever"]
    F --> G
```

The producer and the consumer run **at the same time** as goroutines, in the same process. In real life they'd be two different services. Here they're together to keep the demo simple, but they **don't share anything in memory**: the only thing linking them is the message header.

### 3. Step by step: the life of one trace

```mermaid
sequenceDiagram
    autonumber
    participant P as Producer
    participant OTEL as OpenTelemetry SDK
    participant R as RabbitMQ
    participant C as Consumer
    participant J as Jaeger

    P->>OTEL: tracer.Start(ctx, "producer")
    OTEL-->>P: ctx (holds trace-id + span-id)
    P->>OTEL: propagator.Inject(ctx, headers)
    OTEL-->>P: headers["Traceparent"] = "00-{trace-id}-{span-id}-01"
    loop 5 times
        P->>R: Publish(body=uuid, header traceID=Traceparent)
    end
    R->>C: Deliver message (with traceID header)
    C->>C: rebuild headers {"Traceparent": traceID}
    C->>OTEL: propagator.Extract(headers)
    OTEL-->>C: ctx (now holds the PRODUCER's trace)
    C->>OTEL: tracer.Start(ctx, "consumer")
    Note over C,OTEL: new span is a CHILD of the producer span ✅
    P--)J: export "producer" span (batched)
    C--)J: export "consumer" spans (batched)
    J->>J: same trace-id → shows them together
```

### 4. Where the trace info lives at each step

It changes "shape" a few times on the way. This was the trickiest part to understand, so here it is:

```mermaid
flowchart LR
    A["Go context.Context<br/>(in memory, producer)"]
    B["map[string][]string<br/>{'Traceparent': ['00-...']}"]
    C["amqp.Table<br/>{'traceID': '00-...'}"]
    D["amqp.Table on the delivery<br/>{'traceID': '00-...'}"]
    E["map[string][]string<br/>{'Traceparent': ['00-...']}"]
    F["Go context.Context<br/>(in memory, consumer)"]

    A -- "Inject()" --> B
    B -- "rabbitmq.Publish()<br/>renames key" --> C
    C -- "travels through<br/>RabbitMQ" --> D
    D -- "consumer.go<br/>renames key back" --> E
    E -- "Extract()" --> F
```

**Why the renaming?** OpenTelemetry's `HeaderCarrier` works like HTTP headers (`Traceparent`), but the code stores it in RabbitMQ under a custom key called `traceID`. So the consumer has to put it back under `Traceparent` before calling `Extract()`. (See [gotchas](#gotchas) for a simpler way.)

---

## 🧩 How the code works, file by file

### `main.go`: the conductor

```go
script.Script()          // 1. make sure the queue exists
go producer.Producer()   // 2. start sending
go consumer.Consumer()   // 3. start listening
select {}                // 4. never exit
```

**Why `select {}`?** Both producer and consumer run in goroutines. If `main` returned, the program would exit and kill them. An empty `select` blocks forever. It also gives the OpenTelemetry batcher time to send the spans to Jaeger.

---

### `script/script.go`: prepare the queue

Connects to `amqp://root:root@localhost:5672/` and declares a queue called **`example`** (the `rabbitmq.QUEUE` constant).

Queue settings: **not durable**, not auto-delete, not exclusive. In other words, a simple throwaway queue. If RabbitMQ restarts, the queue is gone, and `Script()` creates it again next run.

> **Q: Why do this before the producer and consumer?**
> A: If the consumer tries to consume from a queue that doesn't exist, RabbitMQ returns an error. Declaring it first avoids that race.

---

### `pkg/otel/otel.go`: build a tracer

This is a small wrapper so the rest of the code doesn't deal with OpenTelemetry setup.

```mermaid
flowchart TD
    A["New(ctx, serviceName)"] --> B["otlptracegrpc.NewClient(WithInsecure)<br/>→ talks to localhost:4317"]
    B --> C["otlptrace.New(ctx, client)<br/>= the exporter"]
    C --> D["sdktrace.NewTracerProvider(<br/>  WithBatcher(exporter),<br/>  WithResource(service.name, version)<br/>)"]
    D --> E["provider.Tracer(serviceName)"]
    E --> F["returns *openTelemetryTrace"]
```

Piece by piece:

| Piece                         | What it does                                                                                   |
|-------------------------------|------------------------------------------------------------------------------------------------|
| `otlptracegrpc.NewClient(...)`| A gRPC client to send spans. With no endpoint given, it uses the default **`localhost:4317`**. `WithInsecure()` = no TLS. |
| `otlptrace.New(...)`          | Wraps the client as an **exporter** (the thing that ships spans out).                          |
| `WithBatcher(exporter)`       | Spans are buffered and sent in **batches** (not one by one). That's why Jaeger has a small delay. |
| `newResource(service)`        | Labels every span with `service.name` (`"producer"` or `"consumer"`) and `service.version` (`"0.0.1"`). This is the name you pick in Jaeger's "Service" dropdown. |
| `Start(ctx, name)`            | Starts a span and returns the new `ctx` plus a small span wrapper.                             |
| `End()`                       | Ends the span. A span is only exported **after** it ends.                                       |

> **Q: Why does each side call `New()` with its own name?**
> A: So they show up as **two different services** in Jaeger (`producer` and `consumer`), just like two real microservices.

---

### `pkg/rabbitmq/rabbitmq.go`: talk to RabbitMQ

| Function          | What it does                                                                                     |
|-------------------|--------------------------------------------------------------------------------------------------|
| `New()`           | Opens a **new connection** to RabbitMQ (`root:root@localhost:5672`). Panics if it can't.         |
| `DeclareQueue()`  | Declares a queue. (Not used right now; `script.Script()` does this job.)                         |
| `Publish(ctx, body, header)` | Opens a channel, copies `header["Traceparent"][0]` into an AMQP header called **`traceID`**, and publishes to the `example` queue via the default exchange (`""`). |
| `Consume()`       | Opens a channel and starts consuming from `example` with **auto-ack = true** (messages are removed as soon as they're delivered). Returns a Go channel of deliveries. |

The key part for tracing is just these two lines in `Publish`:

```go
msgHeader := make(amqp.Table)
msgHeader["traceID"] = header["Traceparent"][0]   // ← the "tracking label" goes on the message
```

---

### `producer/producer.go`: start the trace and INJECT it

```mermaid
flowchart TD
    A[context.Background] --> B["tracer = otel.New(ctx, 'producer')"]
    B --> C["ctx, span = tracer.Start(ctx, 'producer')"]
    C --> D["otelHeader = empty map"]
    D --> E["propagator.Inject(ctx, HeaderCarrier(otelHeader))<br/>→ otelHeader['Traceparent'] = '00-...'"]
    E --> F{"i < 5 ?"}
    F -- yes --> G["body = random UUID"]
    G --> H["rabbitmq.New().Publish(ctx, body, otelHeader)"]
    H --> I["print '[*] event sent'"]
    I --> F
    F -- no --> J["span.End() (deferred)"]
```

Things worth noticing:

- The **propagator** is a *composite* of `TraceContext` (the `traceparent` header) and `Baggage` (extra key/values). Only `Traceparent` is actually copied to RabbitMQ, though.
- `Inject` is called **once, before the loop**, so all 5 messages carry the **same** `traceparent`. That means all consumer spans will be children of the same producer span.
- The producer span ends when `Producer()` returns, right after the 5 publishes.

---

### `consumer/consumer.go`: EXTRACT the trace and continue it

```mermaid
flowchart TD
    A["msgs = rabbitmq.New().Consume()"] --> B["goroutine: for m := range msgs"]
    B --> C["rabbitHeader = m.Headers['traceID'].(string)"]
    C --> D["otelHeader = {'Traceparent': [rabbitHeader]}"]
    D --> E["ctx = propagator.Extract(Background, HeaderCarrier(otelHeader))"]
    E --> F["tracer = otel.New(ctx, 'consumer')"]
    F --> G["span = tracer.Start(ctx, 'consumer')<br/>→ CHILD of producer span ✅"]
    G --> H["print '[*] event consume'"]
    H --> I["counter++"]
    I --> J{"counter >= 5 ?"}
    J -- no --> B
    J -- yes --> K["break → goroutine returns<br/>→ all deferred span.End() run"]
```

The magic line is:

```go
ctx := p.Extract(context.Background(), propagation.HeaderCarrier(otelHeader))
```

After this, `ctx` "remembers" the producer's trace-id and span-id. So when we call `trace.Start(ctx, "consumer")`, OpenTelemetry makes the new span a **child** of the producer span instead of starting a brand-new trace.

> **Q: What if I passed `context.Background()` to `Start` instead of the extracted `ctx`?**
> A: You'd get a brand-new, unrelated trace. That's exactly the "two separate traces" problem from the top of this README.

---

## 🔍 What you'll see in Jaeger

Open a `producer` trace and you should see something like:

```
producer: producer   ████████████████████████████
  consumer: consumer     ██████████████████████
  consumer: consumer     ████████████████████
  consumer: consumer     ██████████████████
  consumer: consumer     ████████████████
  consumer: consumer     ██████████████
```

- **1 parent span** from the `producer` service
- **5 child spans** from the `consumer` service, one per message
- All with the **same Trace ID** 🎯

---

## 📖 Glossary

| Term                   | Simple meaning                                                                            |
|------------------------|-------------------------------------------------------------------------------------------|
| **Trace**              | The whole story of one request/operation, across services.                                |
| **Span**               | One step in that story (e.g. "producer sent", "consumer handled").                        |
| **Trace ID**           | The ID shared by all spans of the same trace.                                             |
| **Span ID**            | The ID of one single span.                                                                |
| **Parent / child span**| The child span happened "because of" the parent span.                                    |
| **Context propagation**| Passing the trace info from one service to another so the trace continues.                |
| **Propagator**         | The OpenTelemetry component that knows how to Inject/Extract trace info into/from headers.|
| **Carrier**            | The thing that holds the headers (here a `map[string][]string` via `HeaderCarrier`).       |
| **W3C Trace Context**  | The standard format for the `traceparent` header.                                          |
| **Baggage**            | Optional extra key/values that travel with the trace (not really used here).              |
| **OTLP**               | OpenTelemetry Protocol: the format used to send spans to Jaeger.                          |
| **Exporter**           | The piece that ships finished spans out (here to Jaeger over gRPC).                        |
| **Tracer Provider**    | The "factory" that creates tracers and holds the exporter + resource.                     |
| **Resource**           | Labels describing who produced the span (`service.name`, `service.version`).              |
| **AMQP**               | The protocol RabbitMQ speaks.                                                             |
| **Exchange / queue**   | In RabbitMQ, producers send to an exchange, which routes to queues. `""` = default exchange, which routes by queue name. |

---

<a id="gotchas"></a>

## ⚠️ Things to know / gotchas

This is a **learning / demo** project, so some things are simplified on purpose. Good to know before copying it into real code:

1. **Only `traceparent` travels.** The producer injects `Traceparent` **and** maybe `Baggage` / `Tracestate`, but `Publish` only copies `Traceparent` into the AMQP `traceID` header. Baggage is lost.

2. **Custom header name.** The header is stored as `traceID` in RabbitMQ, but it actually holds the full `traceparent` string (not only the trace id). The consumer has to rename it back.

3. **Same `traceparent` for all 5 messages.** `Inject` runs once before the loop, so every message points to the same parent span.

4. **The consumer panics if the header is missing.** `m.Headers["traceID"].(string)` will panic on a message without that header (e.g. one you publish by hand from the RabbitMQ UI).

5. **Consumer spans end late.** `defer span.End()` is inside a loop, in a goroutine. Defers run when the **goroutine function returns**, not at the end of each loop turn. So all 5 consumer spans end together after the 5th message. If fewer than 5 messages arrive, the spans **never end** and never show up in Jaeger.

6. **A new tracer provider every time.** `opentelemetry.New()` builds a new exporter + provider on each call (the consumer calls it once per message). The providers are also never `Shutdown()`. It works here because the app runs forever and the batcher flushes on its own, but in real code you'd create **one** provider at startup and shut it down on exit.

7. **A new RabbitMQ connection per publish.** `rabbitmq.New()` is called inside the loop, opening a new connection for each message, and channels aren't closed.

8. **Hard-coded config.** RabbitMQ URL (`root:root@localhost:5672`) and the OTLP endpoint (default `localhost:4317`) are in the code.

9. **`docker-compose.yml` uses `version: "3"`**, which newer Docker Compose ignores with a warning. Harmless.

10. **Typo in the console message:** `acess` → `access`. Also `otelInstrumentarion` in `otel.go`. Cosmetic only.

---

## 🌱 Ideas for next steps

If you come back to this to make it better, here's a short wishlist:

- [ ] Put **all** propagated fields into the AMQP headers with a custom `TextMapCarrier` over `amqp.Table` (so no renaming, and baggage works too).
- [ ] Set the global propagator once with `otel.SetTextMapPropagator(...)` and use `otel.GetTextMapPropagator()` on both sides.
- [ ] Create **one** `TracerProvider` at startup, set it with `otel.SetTracerProvider`, and call `Shutdown(ctx)` on exit.
- [ ] End the consumer span **per message** (call `span.End()` at the end of each loop turn, not `defer`).
- [ ] Inject **per message** in the producer (one span per publish) to get a more realistic trace.
- [ ] Use span kinds: `trace.WithSpanKind(trace.SpanKindProducer)` / `SpanKindConsumer`, plus messaging semantic-convention attributes (`messaging.system=rabbitmq`, `messaging.destination.name=example`, ...).
- [ ] Handle a missing header gracefully instead of panicking.
- [ ] Reuse one RabbitMQ connection, and read config from environment variables.
- [ ] Replace the `sleep 15` in the makefile with a healthcheck in `docker-compose.yml`.
- [ ] Try the same thing with **Kafka** (the repo name says "msg-brokers" 😉).

---

## 🛠 Troubleshooting

**`Failed to connect to RabbitMQ: ... connection refused`**
RabbitMQ isn't ready yet. Wait a few more seconds and run `go run main.go` again, or check `docker logs rabbitmq`.

**Nothing shows up in Jaeger**
- Wait ~10 seconds (spans are batched).
- Make sure Jaeger is up: `docker compose ps`.
- Make sure port `4317` is reachable (the app sends spans there).
- Remember the consumer spans only end after **5** messages (see gotcha #5).

**Producer and consumer show as separate traces**
The header didn't make it, or `Extract` didn't find it. Check the printed `header` in the consumer log: it should contain `traceID:00-...`.

**`panic: interface conversion: interface {} is nil, not string`**
A message without the `traceID` header got into the `example` queue (see gotcha #4). Purge the queue in the RabbitMQ UI (http://localhost:15672) and run again.

**Port already in use**
Something else is using `5672`, `15672`, `16686`, `4317` or `4318`. Stop it, or change the left-side ports in `docker-compose.yml`.
