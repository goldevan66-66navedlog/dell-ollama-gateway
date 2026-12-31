## Component Resonsibilites: 
Why seperate the gateway (routing, limits, telemetry) from Ollama (weight execution)

## Request Lifecycle:
Validation (Pydantic) --> routing rule --> concurrency gate --> (asyncio.Semaphore) --> Ollama call --> timing extraction

## Routing Policy:
Short-prompt vs. long-prompt threshold, explicit model override, and when that heuristic breaks

## Concurrency & Backpressure: 
Why MAX_CONCURRENCY and timeouts exist (avoiding RAM/swap thrashing and hung sockets)

## Failure Modes and Recovery:
Ollama unreachable (503/timeout), model eviction/reload spikes (load_duration), partial/bad responses

## Planned Extentions (Optional): 
Local embeddings + chunk retrieval (Days 5-6) and context length vs. latency trade-offs