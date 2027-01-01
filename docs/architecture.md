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

## Environment and Troubleshooting:
Powershell needed a full system reboot to update the docker.exe environment variable as was not exposed before the reboot. Docker commands work in powershell on vscode and therfore Docker Daemon is up and running

I will be using port 11434 as it is verified to be unused. Using loopback 127.0.0.1 binding when wiring remote access