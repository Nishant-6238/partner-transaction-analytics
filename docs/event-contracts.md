# Event Contracts

All partner events follow a common envelope to ensure
versioning, traceability, and idempotency.

## Standard Event Envelope

{
  "eventId": "uuid",
  "eventType": "PaymentCompleted",
  "eventVersion": "1.0",
  "partnerId": "partner-123",
  "occurredAt": "ISO-8601 timestamp",
  "sentAt": "ISO-8601 timestamp",
  "correlationId": "uuid",
  "payload": { }
}

## Supported Event Categories
- Transaction Events
- Operational Events
- System Events
