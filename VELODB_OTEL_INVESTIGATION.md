# VeloDB (Apache Doris) OpenTelemetry Integration Investigation

## Overview

This repository is the **Apache Doris OpenTelemetry Demo** - a comprehensive implementation that uses Apache Doris 3.0.5 as the primary storage backend for all OpenTelemetry observability signals (logs, metrics, and traces).

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Demo Microservices                       │
│  (Frontend, Cart, Checkout, Payment, Product Catalog, etc.) │
└───────────────────────┬─────────────────────────────────────┘
                        │ OTLP (gRPC: 4317, HTTP: 4318)
                        ▼
┌─────────────────────────────────────────────────────────────┐
│              OpenTelemetry Collector                        │
├─────────────────────────────────────────────────────────────┤
│ Receivers:                                                  │
│  • OTLP (traces, metrics, logs)                            │
│  • Host metrics (CPU, memory, disk, network)               │
│  • Docker stats, Redis, HTTP health checks                 │
├─────────────────────────────────────────────────────────────┤
│ Processors:                                                 │
│  • Memory limiter (80% threshold, 25% spike)               │
│  • Transform (trace name normalization)                    │
│  • Batch (10,000 records, 10s timeout)                     │
│  • Span metrics connector (derive metrics from traces)     │
└───────────────────────┬─────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┬──────────────┐
        ▼               ▼               ▼              ▼
┌──────────────┐ ┌─────────────┐ ┌──────────┐ ┌──────────┐
│ Apache Doris │ │   Jaeger    │ │Prometheus│ │  Debug   │
│   (Primary)  │ │  (Traces)   │ │ (Metrics)│ │Exporter  │
└──────────────┘ └─────────────┘ └──────────┘ └──────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────┐
│              Grafana + Doris App Plugin                  │
│  • Discover (Full-text log search)                       │
│  • Traces (Distributed trace visualization)              │
│  • Metrics (QPS & latency analysis)                      │
└──────────────────────────────────────────────────────────┘
```

## OpenTelemetry Signal Support

### 1. Traces

**Storage**: `otel.otel_traces` table

**Key Fields**:
- `trace_id` - Distributed tracing identifier
- `span_id` - Unique span identifier
- `parent_span_id` - Parent span reference
- `span_name` - Operation name
- `span_kind` - INTERNAL, SERVER, CLIENT, PRODUCER, CONSUMER
- `service_name` - Originating service
- `timestamp` - Event timestamp
- `duration` - Span duration (nanoseconds)
- `status_code` - STATUS_CODE_OK, STATUS_CODE_ERROR, STATUS_CODE_UNSET
- `status_message` - Error details
- `resource_attributes` - Service-level attributes (VARIANT/JSON)
- `span_attributes` - Span-level attributes (VARIANT/JSON)
- `scope_name` - Instrumentation library name

**Processing Pipeline**:
```
OTLP Receiver → Memory Limiter → Transform → Batch → [Doris, Jaeger, Span Metrics]
```

**Features**:
- Trace aggregation and correlation across services
- Parent-child span relationships
- Error tracking and status monitoring
- Service topology derivation
- Duration analysis (min/max/avg)

### 2. Metrics

**Storage**:
- `otel.otel_metrics` - Standard metrics
- `otel.otel_metrics_histogram` - Histogram metrics derived from traces

**Key Fields**:
- `timestamp` - Metric timestamp
- `service_name` - Originating service
- `metric_name` - Metric identifier
- `attributes` - Metric dimensions (map)
- `value` - Metric value (double)
- `count`, `sum`, `min`, `max` - Aggregations

**Sources**:
- OTLP receiver (application metrics)
- Host metrics (CPU, memory, disk, filesystem, network)
- Redis performance metrics
- Docker container stats
- HTTP health checks
- Span metrics connector (derived from traces)

**Processing Pipeline**:
```
Multiple Receivers → Memory Limiter → Batch → [Doris, Prometheus, Debug]
```

**Features**:
- QPS (Requests Per Second) calculation
- Average latency per operation
- Time-series analysis
- Histogram storage and querying

### 3. Logs

**Storage**: `otel.otel_logs` table

**Key Fields**:
- `timestamp` - Log timestamp
- `service_name` - Originating service
- `severity_text` - Log level (TRACE, DEBUG, INFO, WARN, ERROR, FATAL)
- `body` - Log message content
- `trace_id` - Optional trace correlation
- `span_id` - Optional span correlation
- `resource_attributes` - Service attributes (VARIANT)
- `log_attributes` - Log-specific attributes (VARIANT)

**Processing Pipeline**:
```
OTLP Receiver → Memory Limiter → Batch → [Doris, Debug]
```

**Features**:
- Full-text search with inverted indexes (Lucene support)
- Severity level filtering
- Trace ID correlation for distributed tracing
- Service filtering
- MATCH, MATCH_ANY, MATCH_PHRASE search operators

## Doris Exporter Configuration

**Location**: `src/otel-collector/otelcol-config.yml:93-123`

```yaml
doris:
  # Endpoints
  endpoint: "http://doris:8040"        # HTTP API for data ingestion
  mysql_endpoint: "doris:9030"         # MySQL protocol for DDL operations

  # Database configuration
  database: otel
  username: admin
  password: ""

  # Table mapping
  table:
    logs: otel_logs
    traces: otel_traces
    metrics: otel_metrics

  # Schema management
  create_schema: true                  # Auto-create database and tables
  timezone: Asia/Shanghai
  history_days: 30                     # Data retention period
  replication_num: 1

  # Performance tuning
  batch_size: 10000                    # Records per batch
  timeout: 10s                         # Batch timeout

  # Reliability configuration
  sending_queue:
    enabled: true
    num_consumers: 10                  # Concurrent workers
    queue_size: 1000                   # Pending batches

  retry_on_failure:
    enabled: true
    initial_interval: 5s
    max_interval: 30s
    max_elapsed_time: 300s

  # HTTP headers for load control
  headers:
    max_filter_ratio: "1"
```

## Sample Data Generation System

### Load Generator

**Technology**: Locust (Python-based load testing framework)

**Location**: `src/load-generator/`

**Access**: http://localhost:8089/loadgen/ (Web UI)

**Configuration**:
```env
LOCUST_USERS=5                          # Concurrent users
LOCUST_HOST=http://frontend-proxy:8080
LOCUST_HEADLESS=false                   # Interactive mode
LOCUST_AUTOSTART=true                   # Auto-start generation
LOCUST_BROWSER_TRAFFIC_ENABLED=true     # Browser simulation
LOCUST_WEB_PORT=8089
```

### Traffic Simulation Tasks

Weighted task distribution simulating realistic e-commerce behavior:

| Task | Weight | Description |
|------|--------|-------------|
| `browse_product()` | 10 | Product browsing (highest frequency) |
| `flood_home()` | 5 | Configurable homepage traffic |
| `get_recommendations()` | 3 | Recommendation API calls |
| `get_ads()` | 3 | Ad service requests |
| `view_cart()` | 3 | Cart viewing |
| `add_to_cart()` | 2 | Adding items to cart |
| `checkout()` | 1 | Single item checkout |
| `checkout_multi()` | 1 | Multi-item checkout (2-4 items) |
| `index()` | 1 | Homepage access |

**Wait Time**: 1-10 seconds (randomized between tasks)

### Demo Data Files

1. **`people.json`** - User data including:
   - Email addresses
   - Mailing addresses (City, State, Country, Zip)
   - Credit card information (dummy test cards)
   - Currency preferences

2. **Product Catalog**:
   - 10 predefined product IDs (0PUK6V6EV0, 1YMWWN1N4O, etc.)
   - 7 categories (binoculars, telescopes, accessories, assembly, travel, books, random)

3. **Currency Data** (`src/currency/data/currency_conversion.json`):
   - 34+ currency conversion rates
   - EUR as base currency

### OTLP Data Generation

**Exporters** (to `otel-collector:4317`):
- `OTLPSpanExporter` - Traces via gRPC
- `OTLPMetricExporter` - Metrics via gRPC
- `OTLPLogExporter` - Logs via gRPC

**Instrumentation Libraries**:
```python
Jinja2Instrumentor()        # Template rendering
RequestsInstrumentor()      # HTTP requests
SystemMetricsInstrumentor() # System metrics
URLLib3Instrumentor()       # URL library
```

**Browser Simulation** (Playwright):
- Headless Chromium browser
- Real user interactions (click, navigate, wait)
- Automatic trace propagation

**Synthetic Request Tagging**:
```python
ctx = baggage.set_baggage("synthetic_request", "true")
ctx = baggage.set_baggage("session.id", str(uuid.uuid4()))
```

All generated requests include:
- `synthetic_request=true` in W3C baggage
- `app.synthetic_request=true` span attribute
- Unique session IDs for correlation

### Dynamic Control via Feature Flags

**Location**: `src/flagd/demo.flagd.json`

**Key Flags**:
```json
{
  "loadGeneratorFloodHomepage": {
    "variants": {
      "on": 100,      // 100 requests per execution
      "off": 0        // Disabled
    },
    "defaultVariant": "off"
  }
}
```

**Chaos Engineering Flags**:
- `productCatalogFailure` - Simulate catalog service failures
- `adHighCpu` - Trigger high CPU usage in ad service
- `paymentFailure` - Simulate payment processing errors

**OpenFeature Integration**:
- Connects to flagd service (`flagd:8016`)
- Dynamic adjustment without code changes
- Real-time traffic control

## Grafana Integration

### Data Source Configuration

**Type**: MySQL-compatible connection

**Connection Details**:
```yaml
datasources:
  - name: Doris
    type: mysql
    url: doris:9030              # MySQL protocol endpoint
    database: otel
    timezone: Asia/Shanghai
    isDefault: true
```

### Doris App Plugin

**Location**: `src/grafana/plugins/doris-app/`

**Type**: Backend app plugin (`gpx_doris-app`)

**Features**:
- **Discover**: Full-text search and SQL querying for logs
  - Lucene search support
  - MATCH/MATCH_ANY/MATCH_PHRASE operators
  - Field filtering and aggregations

- **Traces**: Distributed trace visualization
  - Flame graphs
  - Span relationships
  - Service topology
  - Error highlighting

- **Metrics**: Performance analysis
  - QPS calculation
  - Latency percentiles
  - Service-level metrics

- **Advanced Capabilities**:
  - VARIANT data type support for semi-structured JSON
  - Inverted index support for full-text search
  - Direct SQL query interface
  - Template variables for dynamic filtering

### Dashboards

**Location**: `src/grafana/provisioning/dashboards/doris_demo/`

1. **logs.json** - Log browsing and filtering
2. **traces.json** - Distributed trace visualization
3. **trace_detail.json** - Individual trace details with spans
4. **metrics.json** - Performance metrics visualization

## Key Technical Features

### 1. Auto-Schema Creation

- Automatic database and table creation on first run
- Optimized column types for each signal
- Support for distributed deployment with replication

### 2. Data Retention

- Default 30-day retention window (`history_days: 30`)
- Configurable historical data initialization
- Efficient time-series partitioning

### 3. Performance Optimizations

- **Batch Processing**: 10,000 records per batch
- **Queue-Based Buffering**: 1,000 pending batches with 10 concurrent workers
- **Memory Management**: 80% limit with 25% spike allowance
- **Full-Text Indexing**: Inverted indexes on log body fields
- **Connection Pooling**: MySQL protocol for efficient queries

### 4. Reliability Features

- **Automatic Retry**: Exponential backoff (5s → 30s, max 5min)
- **Queue Persistence**: 1,000 batch queue for fault tolerance
- **Timeout Protection**: 60s per-request timeout
- **Load Control**: `max_filter_ratio: "1"` header for data quality

### 5. Advanced Data Types

- **VARIANT Type**: Flexible storage for semi-structured JSON attributes
- **Inverted Indexes**: Full-text search on log bodies
- **Map Types**: Efficient attribute storage and querying

## Operational Considerations

### Resource Allocation

```yaml
Load Generator:
  memory: 1500M limit

OTel Collector:
  memory_limiter: 80% threshold, 25% spike
  batch_size: 10,000 records
  batch_timeout: 10s
  concurrent_workers: 10

Doris:
  replication: 1
  retention: 30 days
```

### Monitoring Endpoints

- **Load Generator UI**: http://localhost:8089/loadgen/
- **Grafana**: http://localhost:8080/grafana/
- **Jaeger UI**: Available for trace visualization
- **Prometheus**: Metrics backend (secondary)

### Data Volume Control

1. **Adjust concurrent users**:
   ```env
   LOCUST_USERS=5  # Increase/decrease traffic
   ```

2. **Toggle browser traffic**:
   ```env
   LOCUST_BROWSER_TRAFFIC_ENABLED=false  # Disable browser simulation
   ```

3. **Feature flags**:
   - Modify `src/flagd/demo.flagd.json`
   - Set `loadGeneratorFloodHomepage` to control burst traffic

4. **Batch size tuning**:
   - Increase `batch_size` for higher throughput
   - Decrease for lower latency

## Summary

This repository demonstrates a **production-grade OpenTelemetry integration** with Apache Doris featuring:

✅ **Complete Signal Support**: All three OTLP signals (logs, metrics, traces)
✅ **Realistic Data Generation**: Locust-based load generator with weighted tasks
✅ **Auto-Schema Management**: Zero-configuration database setup
✅ **High Performance**: 10K records/batch with 10 concurrent workers
✅ **Full-Text Search**: Inverted indexes with Lucene support
✅ **Advanced Visualization**: Custom Grafana plugin with trace correlation
✅ **Dynamic Control**: Feature flags for traffic and chaos engineering
✅ **Multi-Backend Export**: Doris, Jaeger, and Prometheus simultaneously
✅ **Browser Simulation**: Playwright-based realistic user behavior
✅ **Flexible Data Types**: VARIANT support for semi-structured attributes

The system provides a comprehensive reference implementation for building observability platforms using Apache Doris as a unified storage backend for OpenTelemetry data.
