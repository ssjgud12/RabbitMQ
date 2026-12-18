# RabbitMQ Lab 8 — Observations

1. If both order.# and order.* are bindings to the SAME queue, does one publication create two copies in that queue?

No. RabbitMQ deduplicates routing per destination queue, so even if multiple bindings on the same queue match a routing key, the queue receives only a single copy of the message.

2. What happens to an event published before its intended queue and binding exist?

The exchange drops/discards the message because no queue is bound to receive it at that moment. Unless an alternate exchange is configured, the message is lost and will not be stored when the queue is created later.

3. Why would you use fanout rather than topic in the OrderCreated example?

Fanout is simpler when every bound service needs an identical copy of every event, without needing to filter by routing-key patterns. Topic routing adds unnecessary complexity when no selective delivery based on routing keys is required.

Section 5 record (why lab8.audit receives messages lab8.orders doesn't):

lab8.audit uses multi-word wildcards (order.# and payment.#), while lab8.orders uses order.*, which only matches exactly one word after order. As a result, lab8.audit receives multi-segment order keys like order.created.online and payment events like payment.failed.card that lab8.orders does not.

