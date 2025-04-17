# Sciigilo API Documentation

## Overview

Sciigilo is a system monitoring service that provides metrics collection, alerting, and logging capabilities through a REST API.

## Endpoints

### Health

#### `GET /health`

Returns the system health status.

**Response:**
```json
{
  "status": "ok",
  "version": "[version]",
  "hostname": "[hostname]",
  "uptime": [uptime_seconds]
}
```

### Metrics

#### `GET /metrics/cpu`

Returns the latest CPU metrics.

**Response:**
```json
{
  "Cpu": {
    "usage": [percentage],
    "cores": [number_of_cores],
    "timestamp": [unix_timestamp]
  }
}
```

#### `GET /metrics/cpu/history`

Returns historical CPU metrics.

**Query Parameters:**
- `start_time` (optional): Unix timestamp to start from
- `end_time` (optional): Unix timestamp to end at

**Response:**
```json
[
  ["timestamp", usage_percentage],
  ...
]
```

#### `GET /metrics/memory`

Returns the latest memory metrics.

**Response:**
```json
{
  "Memory": {
    "total": [total_bytes],
    "used": [used_bytes],
    "free": [free_bytes],
    "timestamp": [unix_timestamp]
  }
}
```

#### `GET /metrics/memory/history`

Returns historical memory metrics.

**Query Parameters:**
- `start_time` (optional): Unix timestamp to start from
- `end_time` (optional): Unix timestamp to end at

**Response:**
```json
[
  ["timestamp", {
    "total": [total_bytes],
    "used": [used_bytes],
    "free": [free_bytes]
  }],
  ...
]
```

#### `GET /metrics/disk`

Returns the latest disk metrics.

**Response:**
```json
{
  "Disk": {
    "total": [total_bytes],
    "used": [used_bytes],
    "free": [free_bytes],
    "timestamp": [unix_timestamp]
  }
}
```

### Alerts

#### `GET /alerts/get`

Returns all configured alerts.

**Response:**
```json
[
  {
    "uuid": "string",
    "name": "string",
    "description": "string",
    "field": "string",
    "condition": "string",
    "threshold": number,
    "enabled": boolean
  },
  ...
]
```

#### `POST /alerts/create`

Creates a new alert.

**Request Body:**
```json
{
  "uuid": "string",
  "name": "string",
  "description": "string",
  "field": "string",
  "condition": "string",
  "threshold": number,
  "enabled": boolean
}
```

**Response:**
```json
{
  "Ok": "Success"
}
```

#### `GET /alerts/delete/{uuid}`

Deletes an alert by its UUID.

**Response:**
```json
{
  "Ok": "Success"
}
```

#### `POST /alerts/update`

Updates an existing alert.

**Request Body:**
```json
{
  "uuid": "string",
  "name": "string",
  "description": "string",
  "field": "string",
  "condition": "string",
  "threshold": number,
  "enabled": boolean
}
```

**Response:**
```json
{
  "Ok": "Success"
}
```

#### `GET /alerts/fields`

Returns all available fields that can be used in alerts.

**Response:**
```json
[
  "field1",
  "field2",
  ...
]
```

### Logs

#### `GET /logs/get`

Returns system logs.

**Query Parameters:**
- `n` (optional): Number of log entries to return. If not provided, returns all logs.

**Response:**
```json
[
  "log entry 1",
  "log entry 2",
  ...
]
```

## Error Handling

Most endpoints will return appropriate HTTP status codes:
- 200 OK: Request successful
- 400 Bad Request: Invalid input
- 404 Not Found: Resource not found
- 500 Internal Server Error: Server-side error