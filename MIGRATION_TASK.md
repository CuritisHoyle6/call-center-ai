# Queue Migration Task

**Branch**: `feat/migrate-queue-redis`
**Goal**: Migrate from Azure Queue Storage to Redis (or RabbitMQ).

## Tasks

1. Update `app/persistence/azure_queue_storage.py` (or create new adapter).
2. Implement Redis-based queue logic.
3. Verify task enqueueing and processing.
