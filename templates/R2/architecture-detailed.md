# Detailed Architecture (C4 Level 3) - Ring 2

**Domain:** [Domain Name]
**Version:** 2.0
**Date:** [Date]
**Solution Architect:** [Name]
**Status:** Detailed Design / Ready for Implementation

---

## 1. System Context & Containers (Review from R1)

```
[DIAGRAM PLACEHOLDER: Updated C4 Level 1 & 2 diagrams with R2 details]
```

---

## 2. Component Architecture (C4 Level 3)

### Component 1: [Component Name] (in Container X)

**Responsibility:**
[What does this component do?]

**Key Classes/Modules:**
```
ComponentX
├── Service1
│   └── Handles [responsibility 1]
├── Service2
│   └── Handles [responsibility 2]
├── Repository
│   └── Data access for [Entity]
└── Adapter
    └── Integration with [External system]
```

**Dependencies:** [Uses ComponentY, integrates with SystemZ]

**Interfaces (Public Methods):**
```
- operation1(param1: Type1): Result
  * Purpose: [What does it do?]
  * Called by: [Other components]
  * Throws: [Exceptions]

- operation2(param2: Type2): Result
  * Purpose: [What does it do?]
  * Called by: [Other components]
```

---

### Component 2: [Component Name] (in Container X)

[Format as above]

---

### Component 3: [Component Name] (in Container Y - Service)

[Format as above]

---

## 3. API Specifications (Detailed)

### API 1: [API Name / Domain Service]

**Base URL:** `https://api.example.com/v1/domains/[domain]/[resource]`

**Authentication:** [OAuth 2.0 / API Key / JWT details]

---

#### Endpoint: POST /create

**Purpose:** [What does this endpoint do?]

**Request Headers:**
```
Authorization: Bearer [token]
Content-Type: application/json
X-Idempotency-Key: [UUID for idempotency]
```

**Request Body Schema:**
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "field1": {
      "type": "string",
      "pattern": "[regex if applicable]",
      "maxLength": 100
    },
    "field2": {
      "type": "number",
      "minimum": 0
    }
  },
  "required": ["field1"]
}
```

**Response (200 Created):**
```json
{
  "id": "resource-id-uuid",
  "status": "created",
  "timestamp": "2026-03-13T10:00:00Z",
  "data": { ... }
}
```

**Response (400 Bad Request):**
```json
{
  "error_code": "INVALID_INPUT",
  "message": "Field1 is required",
  "field_errors": [
    {
      "field": "field1",
      "error": "Field is required"
    }
  ]
}
```

**Status Codes:**
- `200 OK`: Success
- `201 Created`: Resource created
- `400 Bad Request`: Invalid input
- `401 Unauthorized`: Missing/invalid auth
- `403 Forbidden`: Insufficient permissions
- `409 Conflict`: Resource already exists
- `429 Too Many Requests`: Rate limit exceeded (retry after X-RateLimit-Reset-After)
- `500 Internal Server Error`: Unexpected error

**Rate Limiting:**
- `X-RateLimit-Limit: 1000`
- `X-RateLimit-Remaining: 999`
- `X-RateLimit-Reset-After: 3600`

---

#### Endpoint: GET /[id]

[Detailed spec as above]

---

### API 2: [Another Service API]

[Document similarly]

---

## 4. Data Model (Detailed)

### Entity: [Entity Name]

```sql
CREATE TABLE [entity_name] (
  id UUID PRIMARY KEY,
  field1 VARCHAR(100) NOT NULL,
  field2 INT CHECK (field2 >= 0),
  field3 TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  field4_id UUID REFERENCES [other_entity](id),
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  version INT DEFAULT 1,
  UNIQUE(field1)
);

CREATE INDEX idx_entity_field2 ON [entity_name](field2);
CREATE INDEX idx_entity_created_at ON [entity_name](created_at DESC);
```

**Relationships:**
- [Entity 1] has many [Entity 2] (1:N relationship)
- [Entity A] belongs to [Entity B] (N:1 relationship)

**Attributes:**
| Attribute | Type | Nullable | Constraints | Notes |
|-----------|------|----------|-------------|-------|
| id | UUID | No | Primary Key | Generated at creation |
| field1 | String | No | Unique, Max 100 | User-facing identifier |
| field2 | Integer | No | >= 0 | Business metric |

---

### Entity: [Another Entity]

[Document similarly]

---

### Event Schema

**Event:** `[aggregate].entity.[action]`

```json
{
  "event_id": "uuid",
  "event_type": "entity.created",
  "aggregate_id": "entity-uuid",
  "aggregate_type": "Entity",
  "timestamp": "ISO 8601",
  "version": 1,
  "data": {
    "id": "entity-uuid",
    "field1": "value",
    "field2": 123
  },
  "metadata": {
    "correlation_id": "request-uuid",
    "causation_id": "parent-event-id",
    "user_id": "user-uuid",
    "tenant_id": "tenant-uuid"
  }
}
```

---

## 5. Integration Details

### Synchronous Integration: [System A ↔ System B]

**Protocol:** REST API / gRPC / SOAP

**Contract:** [Reference API spec section or OpenAPI spec]

**Failure Handling:**
- **Timeout:** [X seconds]
- **Retry Strategy:** [Exponential backoff with jitter, max 3 attempts]
- **Circuit Breaker:** [Open after X failures, reset after Y seconds]
- **Fallback:** [What do we do if integration fails?]

**Monitoring:**
- **Key Metrics:** [Latency, error rate, availability]
- **Alerting:** [Alert if error rate > 5%]

---

### Asynchronous Integration: [Event Source → Consumer]

**Transport:** Kafka / RabbitMQ / SNS+SQS

**Topic/Queue:** `domain.entity.created`

**Payload Schema:** [Reference data model section]

**Consumer Details:**
- **Consumer Group:** `[service]-[consumer]-group`
- **Partition Key:** `aggregate_id` (ensures ordering per entity)
- **Processing Guarantee:** [At-least-once / Exactly-once]
- **Dead Letter Queue:** `domain.entity.created.dlq`

**Failure Handling:**
- **Retry:** [Exponential backoff, X retries]
- **Dead Letter:** [Events that fail X retries go to DLQ]
- **Monitoring:** [Track DLQ messages, alert if > N per hour]

---

### Data Synchronization: [Legacy System → Target]

**CDC (Change Data Capture) Tool:** [Debezium / Fivetran / etc.]

**Source:**
- **System:** [Legacy system]
- **Tables:** [Table1, Table2, ...]
- **Change Detection:** [Log-based, query-based, polling]

**Target:**
- **Service:** [Target microservice]
- **Database:** [PostgreSQL / MongoDB / etc.]
- **Latency SLA:** [Real-time / < X seconds]

**Initial Load:**
- **Strategy:** [Full snapshot, followed by CDC]
- **Volume:** [X million records]
- **Duration:** [Estimated time]
- **Validation:** [How do we verify correctness? Row counts, checksums, spot checks?]

---

## 6. Deployment Architecture (Detailed)

### Deployment Diagram

```
[DIAGRAM PLACEHOLDER: Detailed deployment showing all components, databases, cloud services, networking]
```

### Infrastructure Components

**Cloud Provider:** [AWS / GCP / Azure]
**Region:** [Primary region, disaster recovery region]

#### Kubernetes Cluster
- **Version:** [K8s version]
- **Node Pools:**
  - `api-pool`: [# nodes, instance type, auto-scaling]
  - `worker-pool`: [# nodes, instance type, auto-scaling]
- **Namespaces:**
  - `production`: [Where live services run]
  - `staging`: [Where pre-release testing happens]

#### Managed Services
- **Database:** [RDS PostgreSQL 14, Multi-AZ, automated backups]
  - **Backup Retention:** [X days]
  - **Backup Schedule:** [Daily at X:00 UTC]
- **Cache:** [ElastiCache Redis, Multi-AZ]
- **Message Queue:** [Managed Kafka or RabbitMQ]
- **Object Storage:** [S3 / GCS / Azure Blob Storage]

#### Networking
- **VPC:** [CIDR range, subnets across Y AZs]
- **Load Balancer:** [ALB / NLB, SSL termination]
- **API Gateway:** [Kong / AWS API Gateway / etc.]
- **DNS:** [Route 53 / Cloud DNS, health checks, failover]

#### Security Groups / Firewall Rules
- Inbound: [From load balancer on port 443]
- Outbound: [To databases, external APIs]
- [Blocked traffic rules]

---

### Deployment Process

**CI/CD Pipeline:**
1. Commit to Git triggers automated tests
2. Build container image and push to registry
3. Automated integration tests against staging database
4. Manual approval for production deployment
5. Blue-green deployment to production
6. Smoke tests validate new version

**Rollback Procedure:**
- Automated: [If health checks fail, revert to previous version]
- Manual: [On-call engineer can trigger rollback]

---

## 7. Testing Strategy (Detailed)

### Unit Tests
- **Coverage Target:** [> 80%]
- **Tools:** [JUnit, pytest, etc.]
- **Run Time:** [< 5 minutes for full suite]

### Integration Tests
- **Scope:** [Component-to-component, component-to-database]
- **Tools:** [TestContainers, Embedded databases]
- **Run Time:** [< 15 minutes]

### Contract Tests
- **Tool:** [Pact / Spring Cloud Contract]
- **Coverage:** [All API contracts with other services]

### End-to-End Tests
- **Scope:** [Full business flows]
- **Tools:** [Selenium / Cypress]
- **Environment:** [Staging environment]
- **Run Time:** [< 30 minutes]

### Performance Tests
- **Tool:** [JMeter / Gatling / Locust]
- **Scenarios:**
  - **Baseline:** [X concurrent users, normal load]
  - **Peak:** [10X concurrent users, for 5 minutes]
  - **Sustained:** [X concurrent users for 1 hour]
- **Acceptance Criteria:** [Latency < X ms for 95th percentile]

### Security Tests
- **Tool:** [OWASP ZAP / Burp Suite]
- **Scope:** [API security, SQL injection, XSS, etc.]

---

## 8. Monitoring & Observability (Detailed)

### Logs

**Tool:** [ELK Stack / CloudWatch / Datadog]

**Log Format:** [JSON structured logs]

```json
{
  "timestamp": "2026-03-13T10:00:00.000Z",
  "level": "INFO",
  "logger": "com.example.Service",
  "message": "Operation completed",
  "correlation_id": "request-uuid",
  "user_id": "user-uuid",
  "duration_ms": 125,
  "status": "success"
}
```

**Retention:** [30 days hot, 90 days cold]

---

### Metrics

**Tool:** [Prometheus / CloudWatch / Datadog]

**Key Metrics:**
```
- http_requests_total{method="POST", endpoint="/create", status="200"}
- http_request_duration_seconds{endpoint="/create", quantile="0.95"}
- database_connection_pool_active_connections
- cache_hit_ratio
- queue_depth{topic="domain.entity.created"}
```

**Dashboards:**
- Service Health: [Latency, error rate, availability]
- Business Metrics: [Transactions per minute, success rate]
- Resource Utilization: [CPU, memory, disk, network]

---

### Tracing

**Tool:** [Jaeger / AWS X-Ray / Datadog]

**Instrumentation:**
- Distributed tracing headers propagated across services
- Sampling rate: [1% of requests in production, 100% in staging]

---

### Alerting

| Alert | Condition | Severity | Action |
|-------|-----------|----------|--------|
| High Latency | P95 latency > X ms for 5 min | Warning | Page on-call engineer |
| High Error Rate | Error rate > 5% for 5 min | Critical | Page on-call engineer + team lead |
| DB Connection Pool Exhausted | Available connections < 5 | Critical | Page DBA |

---

## 9. Security Architecture (Detailed)

### Authentication & Authorization

**Authentication Flow:**
```
[DIAGRAM: Auth flow with OAuth 2.0 or similar]

1. User logs in via [Identity Provider]
2. Receives JWT token with claims [sub, iat, exp, roles]
3. Token validated on API Gateway
4. Token claims passed to services via headers
```

**JWT Token Example:**
```json
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "roles": ["domain-admin", "viewer"],
  "tenant_id": "tenant-uuid",
  "iat": 1615634400,
  "exp": 1615638000
}
```

**Authorization Model:**
- **Role-Based Access Control (RBAC):**
  - `domain-admin`: Can view and modify all entities
  - `domain-editor`: Can modify owned entities
  - `viewer`: Can view all entities

---

### Data Encryption

**In Transit:**
- TLS 1.3 for all API calls
- Certificate management: [AWS ACM / LetsEncrypt]

**At Rest:**
- Database: [RDS encryption with KMS]
- Backup: [Encrypted with customer-managed KMS key]
- Cache: [Redis encryption enabled]
- Object Storage: [S3 server-side encryption with KMS]

**Key Management:**
- KMS key rotation: [Annual]
- Key policy: [Only [service] can decrypt]

---

### Network Security

**WAF Rules:**
- Rate limiting: [1000 requests per minute per IP]
- IP Whitelist: [Office IPs, VPN]
- SQL Injection Prevention: [Enabled]
- XSS Prevention: [Enabled]

---

### Secrets Management

**Tool:** [AWS Secrets Manager / Vault]

**Secrets:**
- Database credentials: [Rotated every 90 days]
- API keys: [For integrations with external services]
- Encryption keys: [For application-level encryption]

**Access Control:**
- Only [service] can read its own secrets
- Audit log: [All access logged]

---

## 10. Disaster Recovery

### Backup Strategy
- **Frequency:** [Daily at X:00 UTC]
- **Retention:** [30 days full backups, X daily incremental backups]
- **Verification:** [Weekly restore test to staging]

### Recovery Time Objective (RTO)
- **Database Failure:** [< 15 minutes to restore from backup]
- **Application Failure:** [< 5 minutes (automated failover)]

### Recovery Point Objective (RPO)
- **Data Loss Tolerance:** [< 1 hour of data]
- **Point-in-time Recovery:** [Supported back to last 7 days]

---

## 11. Known Limitations & Future Improvements

- **Limitation 1:** [What's not optimal?]
  * Workaround: [How do we manage it?]
  * Future Improvement: [How will we address it?]

---

## 12. R2→R3 Readiness Checklist

- [ ] All components documented with responsibilities and interfaces
- [ ] API contracts finalized with OpenAPI specs or equivalent
- [ ] Data model normalized and reviewed by Data Architect
- [ ] Integration specifications with dependent systems detailed
- [ ] Deployment architecture documented with infrastructure templates (IaC)
- [ ] Testing strategy defined with acceptance criteria
- [ ] Monitoring & observability dashboards designed
- [ ] Security architecture reviewed and approved by Security team
- [ ] Disaster recovery procedures documented and tested
- [ ] Solution Architect & Enterprise Architect sign-off obtained

---

## Appendices

### A. OpenAPI / Swagger Specification
[Reference or embedded OpenAPI spec]

### B. Database Schema SQL
[Complete DDL statements]

### C. Deployment Templates (IaC)
[Terraform / CloudFormation / Helm templates]

### D. Architecture Decision Records Referenced
- [ADR-001: Technology choice]
- [ADR-002: Data architecture]
- [ADR-003: Security approach]

### E. References to Other Specifications
- [Functional Spec: Link]
- [BPMN L3: Link]
- [Security Architecture: Link]
