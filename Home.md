# Project Sciigilo

Sciigilo is a standalone, lightweight and memory-safe safe metrics monitoring app written in Rust. 

## Metrics Collection
- **CPU Metrics**
  - Usage percentage per core
  - Load average (1min, 5min, 15min)
  
- **Memory Metrics**
  - Total RAM
  - Available RAM
  - Used RAM
  - Swap usage
  
- **Disk Metrics**
  - Overall disk (or partition?) usage
  - Available space

## Libs


| Purpose  | Library | Link |
| -------- | -------- | ------- |
| Web/API     | Axum     | https://docs.rs/axum/latest/axum/ |
|SQLite intergration | sqlx| https://docs.rs/sqlx/latest/sqlx/ |
|System metrics | sysinfo| https://docs.rs/sys-info/latest/sys_info/ |
|Configs / API serialisation | serde| https://docs.rs/serde/latest/serde/ |

## Architecture 

```mermaid
classDiagram
    class MetricsCollector {
        +collect_cpu_metrics()
        +collect_memory_metrics()
        +collect_disk_metrics()
    }
    
    class DataStorage {
        +store_metric(Metric)
        +get_metrics(TimeRange)
    }
    
    class AlertSystem {
        +check_rules(Metric)
        +create_alert(Rule, Value)
    }
    
    class WebAPI {
        +get_current_metrics()
        +get_historical_metrics()
        +get_alerts()
        +create_alert_rule()
    }
    
    MetricsCollector --> DataStorage
    AlertSystem --> DataStorage
    WebAPI --> DataStorage
    WebAPI --> AlertSystem

```
---

```mermaid
flowchart TD
    A[MetricsCollector] -->|Raw Metrics| B[DataStorage]
    B -->|Stored Metrics| C[AlertSystem]
    B -->|Query Results| D[WebAPI]
    C -->|Alert Status| D
    E[(SQLite DB)] <-->|Read/Write| B
```

*(I'm afraid to fail because of lack of time, so I try to keep it minimal)*

---
```mermaid
sequenceDiagram
    participant MC as Metrics Collector
    participant DS as Data Storage
    participant AS as Alert System
    participant API as Web API
    
    loop Every 5 seconds
        MC->>DS: Collect system metrics
        DS->>DB: Store metrics
        DS->>AS: Check alert rules
        AS->>API: Send alert (if triggered)
    end
```

## Alerts json config

```json=
{
  "alerts": [
    {
      "metric_id": "swap_usage_mb",
      "logic": "(eq, gt, lt, gte, lte)",
      "value": "(some value)",
      "request": {
        "type": "(GET, POST)",
        "url": "example.com",
        "body": {
          "format": "(application/json or x-www-urlencoded)",
          "payload": "Hello world!"
        }
      }
    }
  ]
}
```
| Key                              | Type                                      | Description |
|----------------------------------|-------------------------------------------|-------------|
| `alerts`                         | Array                                    | List of alert rules. |
| `alerts[].metric_id`             | String                                   | The metric to monitor (e.g., `swap_usage_mb`). |
| `alerts[].logic`                 | `"eq" \| "gt" \| "lt" \| "gte" \| "lte"`    | Logical comparison operator for the alert condition. |
| `alerts[].value`                 | Number                                   | Threshold value for triggering an alert. |
| `alerts[].request`               | Object                                   | HTTP request details for triggered alerts. |
| `alerts[].request.type`          | `"GET" \| "POST"`                          | HTTP method to use for the request. |
| `alerts[].request.url`           | String                                   | Target URL for the request. |
| `alerts[].request.body`          | Object (Optional)                        | Request body details (applicable for `POST`). |
| `alerts[].request.body.format`   | `"application/json" \| "x-www-urlencoded"` | Format of the request body. |
| `alerts[].request.body.payload`  | String                                   | Payload content (e.g., `"Hello world!"`). |


## DB to use

At the end of the day I chose **SQLite** as TSDB for keeping metrics, and that's way:
- Project is considered to be lightweight, and SQLite allows us to make one monolithic application with SQlite embeded.
- De plus, it is fast and has no network load.

A thing to consider is the fact that SQLite doesn't have good async and high concurrency by default. In my case it is solved with library `sqlx` used. It relies on `tokio` async framework, which allows `sqlx` to manage a pool of connections efficiently.

## Patterns used in the app
- [**Singleton**](https://refactoring.guru/design-patterns/singleton) will ensure that configuration and database connection has only one instance.
- [**Observer**](https://refactoring.guru/design-patterns/observer) pattern will be used for polling updates and alerts.
- [**Factory**](https://refactoring.guru/design-patterns/factory-method) pattern will be used for creating and distributing objects for various metrics stucts.

## Front-end part
In the front-end part user can observe the current metrics, check active alerts, and configure them in separate tabs.
```mermaid
graph TD
    A[Main Dashboard] --> B[Metrics Tab]
    A --> C[Alerts Tab]
    A --> D[Configuration Tab]
    B --> E[CPU Metrics Grid]
    B --> F[Memory Metrics Grid]
    B --> G[Disk Metrics Grid]
```
> [I don't know if I should write it from zero or if I can use LLM instead, because if I write it from scratch, I doubt it will look beautiful in any way]


## SQL scheme

```mermaid
classDiagram
    class CpuMetrics {
        +DATETIME timestamp (Primary Key, Default CURRENT_TIMESTAMP)
        +REAL usage_percentage (NOT NULL)
        +REAL load_average_1m (NOT NULL)
        +REAL load_average_5m (NOT NULL)
        +REAL load_average_15m (NOT NULL)
    }

    class MemoryMetrics {
        +DATETIME timestamp (Primary Key, Default CURRENT_TIMESTAMP)
        +INTEGER total_memory (NOT NULL)
        +INTEGER used_memory (NOT NULL)
        +INTEGET total_swap (NOT NULL)
        +INTEGER used_swap (NOT NULL)
    }

    class DiskMetrics {
        +DATETIME timestamp (Primary Key, Default CURRENT_TIMESTAMP)
        +REAL disk_usage_percentage (NOT NULL)
        +INTEGER available_space (NOT NULL)
        +INTEGER total_space (NOT NULL)
    }
```

At first I have decided to go with just three tables for three metrics, but then I thought that if I would want to unite all metircs to make some correlations or sth, it could be inconsistent because timestamp field in metrics may differ. This layer of normalization may add complexity for inserting metrics, but in the end it will give more flexibility.

## Alternatives of Sciigilo

| Project               | Language/Platform       | Lightweight   | Open Source? | Memory Safety              | Easy Configuration                   | Use Case                                             | Comments                                                                                   |
|-----------------------|-------------------------|---------------|--------------|----------------------------|--------------------------------------|------------------------------------------------------|--------------------------------------------------------------------------------------------|
| **Sciigilo**          | Rust                    | High          | Yes          | Guaranteed by Rust         | Simple & minimal                     | Lightweight system metrics monitoring in self–hosted setups  | Standalone design with embedded SQLite; ideal for resource–constrained environments.         |
| **Nagios**            | C (with plugins)        | Medium        | Yes          | Not inherent (C risks)     | Complex (manual file–based config)   | Traditional IT monitoring for legacy/mixed environments | Highly extensible with a vast plugin ecosystem, but known for a steep learning curve and dated UI. |
| **Prometheus**        | Go                      | Medium        | Yes          | Go’s garbage collection    | Moderate (YAML config)               | Scalable, multi–dimensional monitoring (e.g., Kubernetes)  | Feature–rich and widely adopted; requires a learning curve for configuration and PromQL queries. |
| **Netdata**           | C                       | High          | Yes          | Not inherent (C risks)     | Very easy (plug–and–play)             | Real–time performance monitoring for small/medium setups   | Ultra–lightweight with ready–to–use dashboards; potential memory safety issues due to C.      |
| **Telegraf**          | Go                      | Medium        | Yes          | Go’s GC provides safety    | Moderate (plugin–driven)             | Metrics collection in cloud, IoT, and container environments | Flexible and extensible; straightforward configuration for users familiar with its plugins.  |
| **Collectd**          | C                       | High          | Yes          | Not inherent (C risks)     | Simple but less user–friendly        | Time–proven metric collection for legacy systems           | Mature with minimal overhead; requires careful configuration due to low–level implementation.|
| **Vector**            | Rust                    | High          | Yes          | Guaranteed by Rust         | Straightforward YAML configuration   | Building observability pipelines for logs and metrics       | Modern, fast, and memory–efficient; concise and flexible configuration.                      |
| **Datadog**           | SaaS (varied agents)    | Medium        | No           | N/A                        | Very easy (auto–instrumented & hosted)| Full–stack cloud & infrastructure monitoring for large–scale environments | Comprehensive and integrated solution with extensive out–of–the–box integrations; subscription–based. |
| **New Relic**         | SaaS (varied agents)    | Medium–Heavy  | No           | N/A                        | Easy (auto–instrumentation agents)   | APM and end–to–end observability for enterprises             | Robust analytics and real–time dashboards, ideal for deep application performance monitoring.|
| **Dynatrace**         | SaaS (varied agents)    | Heavy         | No           | N/A                        | Very high (auto–discovery & AI–driven)| Enterprise–grade full–stack monitoring with automatic root–cause analysis | Expensive but offers in–depth, automated insights; best suited for large organizations.      |
| **SolarWinds SAM**    | SaaS/Proprietary        | Medium        | No           | N/A                        | Moderate (requires dedicated setup)  | Monitoring servers & applications in enterprise IT environments | Rich feature set with many integrations; configuration can be more involved and licensing is subscription–based or perpetual. |
