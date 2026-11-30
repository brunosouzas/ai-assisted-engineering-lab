# Architecture

One Mule 4 application, built with APIkit, that holds independent exercises. Each exercise has its own RAML contract, route prefix, Mule file, flow prefix and MUnit suites. The exercises share the HTTP listener configuration (`http-listener-config`) and the shape of the error body and of the `x-correlation-id` response header. All data is synthetic.

## Context

```mermaid
flowchart LR
    Client[HTTP client] --> Listener[Shared HTTP listener]
    Listener -->|/api/customer-lookup/*| CL[Customer lookup]
    Listener -->|/api/order-status/*| OS[Order status]
    CL --> Fixture[Fixed values in the flow]
    OS -->|HTTP| Store[Order Store, synthetic and never reachable]
    MUnit[MUnit] -.->|plays the Order Store with mocks| OS
```

## Customer lookup

`GET /api/customer-lookup/customers/{customerId}`. The implementation flow calls `customer-lookup-handler`, which runs `customer-lookup-process` and maps its errors. There is no backend.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as customer-lookup-api-main
    participant I as get customers flow
    participant H as customer-lookup-handler
    participant P as customer-lookup-process
    C->>A: GET customer
    A->>I: APIkit router
    I->>H: customer ID and correlation ID
    H->>P: process
    alt CUST-001
        P-->>H: customer summary, 200
    else invalid, unknown or inactive customer
        P-->>H: business error, 400
    else CUST-500
        P-->>H: controlled failure, 500
    end
    H-->>C: body and x-correlation-id
```

The router's own errors (400, 404, 405, 406, 415, and 500 for any other) are mapped in `customer-lookup-api-main`.

## Order status

`GET /api/order-status/orders/{orderId}`. [Requirements](order-status/requirements.md); the [README](../README.md#order-status-exercise) lists the status codes and test traceability.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as order-status-api-main
    participant H as order-status-handler
    participant P as order-status-process
    participant S as Order Store
    C->>A: GET order status
    A->>H: APIkit router and implementation flow
    H->>P: process with a request deadline
    P->>S: GET order
    S-->>P: order
    P->>P: check line count and status code
    par each distinct product, at most five at once
        P->>S: GET product
        S-->>P: name, or 404 which gives a null name
    end
    P-->>H: response mapped by orderStatusMapping
    H-->>C: status, body and x-correlation-id
```

- Failures map in `order-status-handler`: order not found 404, timeout or spent budget 504, Order Store unreachable 503, anything else 502.
- A failed product read fails the whole request. Each parallel route reports its error type, and the most telling one wins: time, then connectivity, then the rest.
- The deadline is checked before each Order Store call. A call already started is bounded by the connector timeouts.
- Properties are in `order-status.yaml` (`orderStore.*`, `orderStatus.*`).

## Module map

| Path | Content |
|---|---|
| `src/main/mule/customer-lookup-api.xml` | Customer lookup flows and the shared listener configuration |
| `src/main/mule/order-status-api.xml` | Order status flows and the Order Store request configuration |
| `src/main/resources/api/` | One RAML contract per exercise |
| `src/main/resources/dwl/orderStatusMapping.dwl` | Pure mapping functions of the order status |
| `src/main/resources/order-status.yaml` | Order status properties |
| `src/test/munit/customer-lookup-*-parameterized-suite.xml` | Success and error cases, with data in `src/test/resources/munit/`; they call the handler directly, not the listener or the router |
| `src/test/munit/order-status-suite.xml` | Order status tests, with the Order Store mocked; most go through the listener and the router |
| `openspec/` | OpenSpec scaffold, with no change in it |
| `docs/experiment.md` | Record of the AI-assisted contract experiment |

The listener reads `http.port`, which no flow loads from a properties file (`src/main/resources/config.yaml` declares it, but nothing references that file). Pass it as a system property when you run the application; MUnit assigns it a free port.

## Build, test and CI

[`.github/workflows/ci.yml`](../.github/workflows/ci.yml) runs on every pull request and on pushes to `main`: Java 17 and a checksum-verified Maven 3.9.11, then `mvn -B -ntp clean package -DskipMunitTests`. It uses no secrets.

CI does not run MUnit, which needs credentials of the MuleSoft Enterprise repository. Run `mvn clean package` locally. The POM reports coverage and sets no threshold.

Nothing is deployed.

## Decision records

None in this repository. The contract decision of the customer lookup is recorded in the [experiment record](experiment.md).
