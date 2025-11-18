# Overview

This solution provides a cloud-native, guaranteed-delivery auditing framework for HTTP requests across distributed microservices hosted in Azure.

It ensures that every inbound request and outbound response is captured, persisted, and reliably delivered to a designated sink system (such as Artemis, Azure Service Bus, or an HTTP endpoint) — without affecting user-facing performance or transactional integrity.

The implementation will be delivered as a Java JAR targeting the SpringBoot framework.

## Core Objectives

| **Objective**               | **Description**                                                                                                     |
|-----------------------------|---------------------------------------------------------------------------------------------------------------------|
| **Guaranteed delivery**     | Every audit event is durably persisted before response completion and retried until successfully delivered.         |
| **Isolation of concerns**   | The main application logic remains unaware of auditing; all processing is handled by a reusable functionality.      |
| **Asynchronous dispatch**   | The network delivery to sinks happens out-of-band (asynchronously), ensuring no latency impact on the request path. |
| **Traceability**            | Each audit event carries an X-Correlation-Id for distributed tracing across services and sinks.                     |
| **Configurability**         | Each microservice selects **one active sink** (e.g., ARTEMIS or HTTP or SysOut) via configuration.                  |
| **Cloud-ready scalability** | Stateless microservices + horizontally scalable ETL dispatcher running in Azure App Service or AKS.                 |


## High-Level sequence diagram

```mermaid
sequenceDiagram
    autonumber
    participant Client as External Client/API
    participant Filter as Audit Filter
    participant Controller as Business Controller
    participant Outbox as AuditOutboxService
    participant DB as AuditOutbox Database (PostgreSQL)
    participant ETL as Async ETL Dispatcher
    participant Sink as SinkClient (Artemis / HTTP)

    Note over Client,Filter: Start of HTTP Request
    Client->>Filter: HTTP Request (includes or generates X-Correlation-ID)


    %% TX1 – Request Transaction
    rect rgba(255, 230, 153, 0.3)    
        Note over Filter,DB: **TX1 – Request Transaction (Synchronous)**<br/>AuditFilter & OutboxService insert JSON into DB
    
        Filter->>+Outbox: Add AuditEnvelope to Request Context
        Outbox->>Outbox: Build AuditEnvelope {ctx, traceId, request, response, metadata} 
        Outbox->>Outbox: Add AuditEnvelope to the Request Context
        Outbox-->>-Filter: return

        Filter->>Controller: Forward request
        Controller->+Outbox: recordRequest(RequestCtx, AuditPayload) 
        Outbox->>DB: INSERT INTO audit_outbox (status=PENDING, payload_json)
        Outbox-->>-Controller: Commit successful (ACID)

        Controller-->Controller: Process request
        Controller-->>Filter: Response from business logic
    end

    Filter-->>Client: HTTP Response returned (fast, no sink call)
    Note over Client,DB: Record safely persisted in database

    %% TX2 – ETL Transaction
    rect rgba(153, 204, 255, 0.3)
    Note over ETL,DB: **TX2 – ETL Transaction (Asynchronous)**<br/>Periodic polling, sending, commit or retry
    loop Periodic Polling
        ETL->>DB: SELECT ... FOR UPDATE SKIP LOCKED LIMIT N
        DB-->>ETL: Return locked pending rows
        ETL->>Sink: Send envelope payload
        alt Success
            Sink-->>ETL: Acknowledgement
            ETL->>DB: DELETE processed rows
            Note over ETL,DB: Commit TX2 — marks delivery complete
        else Failure
            Sink-->>ETL: Error / Timeout
            ETL->>DB: UPDATE status=FAILED, next_attempt_at=backoff_time
            Note over ETL,DB: Commit TX2 — record retried later
        end
    end
    end

    Note over Client,Sink: X-Correlation-ID propagated end-to-end
```