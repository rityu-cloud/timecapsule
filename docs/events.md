
# TimeCapsule Events

## Event: capsule.sealed

The `capsule.sealed` event is published when a user successfully seals a capsule.

### Event payload

```json
{
  "eventId": "uuid",
  "eventType": "capsule.sealed",
  "occurredAt": "2026-12-07T12:00:00Z",
  "schemaVersion": 1,
  "capsuleId": "123"
}
```

### Field description

| Field | Description |
|---|---|
| `eventId` | Unique identifier of the event |
| `eventType` | Event type: `capsule.sealed` |
| `occurredAt` | Date and time when the capsule was sealed |
| `schemaVersion` | Version of the event schema |
| `capsuleId` | Identifier of the sealed capsule |

### Consumer requirements

The mailer Lambda function needs the `capsuleId` to retrieve the necessary information from the database and prepare the notification.

The `eventId` can be used to identify duplicate events and prevent duplicate processing.

### Data that should not be included

The event should not contain:

- Database credentials
- Passwords or authentication tokens
- User session data
- Full capsule contents
- Unnecessary personal information

Sensitive information should be retrieved directly from the database when required.

### Processing flow

1. The application seals the capsule.
2. The application publishes the `capsule.sealed` event to SNS.
3. SNS delivers the event to the SQS mail queue.
4. The mailer Lambda function processes the event.
5. The mailer retrieves the required information and creates a notification.
