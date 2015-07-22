This article explains how the production database at Compose (previously
MongoHQ) is synced to the developmnent database.

```
┌─────────┐   ┌─────────────┐   ┌─────────┐
│ ntbprod │ ⇒ │ Transporter │ ⇒ │ ntbprod │
└─────────┘   └─────────────┘   └─────────┘
```
