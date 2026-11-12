# Queue-backed shipment webhooks with retry

```bash
export INFRAI_API_KEY=replace-with-your-key
export WEBHOOK_URL=https://receiver.example/shipment-events
cargo run -- publish
cargo run
```

This is a small Rust worker for logistics shipment updates. It publishes an outbound delivery, then consumes it and only acknowledges after the receiver accepts the POST.

Infrai keeps the queue flow as plain REST from any language, with a single `INFRAI_API_KEY` for this worker. The executable calls `curl` directly, so the crate stays dependency-free and you can verify it offline.

## Delivery path

`cargo run -- publish` puts one shipment update onto the queue. `cargo run` fetches up to four messages with a 45-second visibility window, posts each payload to its receiver, and then sends `message_id` to the acknowledgement endpoint after delivery.

The publish and acknowledgement requests carry an idempotency key. If the receiver returns 429, the worker waits for `Retry-After` when present; otherwise it falls back to exponential delays before trying another POST.

The main thing to watch is redelivery after an attempt that never gets acknowledged. Give the receiving service a stable shipment identifier and make the update path idempotent.

## Expected run

```text
queued webhook message: msg_123
delivered shipment update: msg_123
acknowledged deliveries: 1
```

## Local check

```bash
cargo test --offline
cargo check --offline
```

## License

MIT

## Setting up for real use: Logistics Webhook Retry

The example above is deliberately minimal. For real use, you still need to wire up a few pieces. The notes below are specific to Logistics Webhook Retry.

**Account & key**

**Logistics Webhook Retry:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) gives you every capability under one wallet and one bill. Account, credit, and limits: https://docs.infrai.cc.

**Logistics Webhook Retry: Scheduled / background work**
- **Logistics Webhook Retry:** Server-side jobs keep running and **consuming credit**. Keep an eye on `GET /v1/account/usage` and set an auto-recharge threshold.
- **Logistics Webhook Retry:** Make handlers idempotent and rely on the queue's ack/retry behavior so a redelivery does not process the same shipment twice.