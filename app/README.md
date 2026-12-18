# RabbitMQ Lab 7 — Observations

## 1. What is the difference between a producer, a queue and a consumer?
- **Producer**: The application component that creates and publishes messages (here, the FastAPI `/orders` endpoint via `aio_pika`).
- **Queue**: The broker buffer that stores messages until a consumer is ready to receive them (`orders_queue`).
- **Consumer**: The application component that subscribes to the queue, receives messages, processes them, and sends an acknowledgement (ACK) (here, `app/worker.py`).  
Together they decouple the sender from the processor.

## 2. When the worker was stopped, why did the Ready count increase?
Because no active consumer was connected to drain `orders_queue`. Newly published orders remained stored in the queue waiting for delivery, so RabbitMQ reported them as **Ready**.

## 3. What changed in RabbitMQ Management while the worker was processing a message?
When the worker received a message, the count moved from **Ready** to **Unacknowledged** (in-flight). During the 12-second processing delay, the message remained Unacknowledged. After the worker finished and sent ACK, the Unacknowledged count dropped back to 0 and the message was removed from the queue.

## 4. What does HTTP 202 Accepted tell the client, and what does it not guarantee?
HTTP 202 Accepted tells the client that the server has accepted the request for asynchronous processing (e.g., queued it), without waiting for the work to finish.  
It does **not** guarantee that the order has already been processed, nor does it guarantee final business completion without downstream failures/retries.

## 5. Why is `await` useful when a FastAPI endpoint communicates with RabbitMQ?
`await` allows the coroutine to pause while waiting for network I/O (connecting, declaring queues, publishing) and yield control back to the event loop. That lets Uvicorn/FastAPI handle other requests concurrently instead of blocking the thread while waiting on RabbitMQ.

## 6. What changed when you set `prefetch_count=2`? Did the worker actually process two orders at the same time?
With `prefetch_count=2`, RabbitMQ was allowed to send up to two unacknowledged messages to that consumer at once, so **Unacknowledged** could reach 2 during the delay.  
The worker did **not** process two orders simultaneously, because the `async for` loop still handled messages one at a time sequentially before moving to the next delivery.

## 7. With two consumers using `prefetch_count=1`, what did the Consumers and Unacknowledged counts show?
- **Consumers** showed **2**, confirming two worker processes were subscribed to `orders_queue`.
- With `prefetch_count=1` per consumer, each worker could hold at most one unacked message at a time, so total **Unacknowledged** could reach up to **2** while both were processing. Orders were distributed between workers rather than duplicated to both.

## 8. What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice?
When Worker A stopped before ACK, its connection/channel closed. RabbitMQ detected the closed connection and requeued the unacknowledged message so Worker B could receive it, and the Consumers count dropped from 2 to 1.  
The same message can be delivered twice because RabbitMQ provides **at-least-once delivery**: if a consumer crashes or disconnects after receiving a message but before ACKing it, the broker must redeliver it.

## 9. In your own words, what does an event loop do while an async function is awaiting a network operation?
The event loop pauses that coroutine at the `await` point and uses the time to run other ready tasks/coroutines. It monitors I/O readiness; once the awaited network operation finishes, it resumes the suspended coroutine with the result. This gives non-blocking concurrency on a single thread.