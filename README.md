# Free Realtime/WebSocket Checklist (Dec 25)

Before live chat, presence, collaborative editing or instant alerts depend on a free realtime/WebSocket tier, verify:

1. **Cap math** — connections + messages including presence, typing, reconnects, retries, bots, previews and tests.
2. **Channels/rooms** — presence rules and multi-device counting.
3. **Delivery** — ordering, guarantees, history and replay after reconnect; idempotent resends.
4. **Safety** — auth, per-channel permissions, rate limits, abuse controls.
5. **Latency** — regions and long-poll/refresh fallback.
6. **Payloads** — size/binary limits; attachments elsewhere.
7. **Observability** — logs, metrics, quota warnings, export.
8. **Quota end + exit** — pause, drop, degrade or bill; portable protocol/data.

Daily free-tier checklists: https://t.me/day_method
