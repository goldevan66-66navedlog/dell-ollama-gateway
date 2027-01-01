# Dell Remote Server for Hosting open weight LLM via Ollama
Self hosted LLM gateway on a repurposed Dell XPS 13 (6 years old, i7 intel processer, 512bg memory, and 16 gb of RAM) for remote queries from a Mac (or on my iphone 18 pro)

## Status Note:
Benchmarks and final numbers are pending day 3 of work

## System Diagram:
Mac/Phone --> (SSH tunnel / Tailscale) --> FastAPI Gateway (:8000) --> Ollama(:11434, Docker) --> Persistent Model Volume

## Security & Networking:
Ollama has no built-in authentication method therefore will be using loopback binding (127.0.0.1) + private transport.

Checked if ports 11434 and 8000 were occupied and neither were occupied at the moment so are valid host ports

## Hardware & Model Plan (Table):
OS, CPU, RAM, GPU/VRAM, planned  FAST_MODEL, planned LARGE_MODEL, quantization

## Build Roadmap:
### Core Sprint (Days 1-4):
- Day 1:
- Day 2:
- Day 3:
- Day 4:
### Optional Days (days 5-6):
- Day 5:
- Day 6:


## How to Run (Planned Commands):
Placeholder uv and curl commands for /health and /generate

## Limitations & Caveats: 
LLM's can slip on exact arthmetic/calculus without a symbolic/Python check

## License:
TBD
