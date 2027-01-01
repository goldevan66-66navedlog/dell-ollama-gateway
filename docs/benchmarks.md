## Test Setup:
Prompt set size (30-50 equation/reasoning prompts), warm vs. cold runs, concurrency levels, client sources (Mac/phone)

## Metric Definitions:
load_duration, prompt_eval_duration, eval_count, eval_duration, derived tokens_per_sec, and gateway queue_wait_ms

## Results Table (Template):
Columns for model, routing_mode, concurrency, cold_load_ms, prompt_eval_ms, tokens_per_sec, queue_wait_ms, notes

## Key Takeaways (Post Day 3):
Space to record model-swapping penalties

## Hardware Baseline:
- Dell OS: Windows 11, OS Build 26300.10251
- WSL2:
    - WSL version: 3.0.5.0
    - Kernel version: 6.18.58.1-1
    - WSLg version: 1.0.79
    - MSRDC version: 1.2.7391
    - Direct3D version: 1.611.1-81528511
    - DXCore version: 10.0.26100.1-240331-1435.ge-release
    - Windows version: 10.0.26300.10251
- Docker
    - Client & Server
        - Client: Docker Engine - Community
        - Version: 29.10.2
        - API version: 1.57
        - Go version: go1.27.5
        - Git commit: 57d3ebd
        - Built: ThU Dec 10 20:28:42 2026
        - OS/Arch: windows/amd64
        - Context: desktop-linux
    - Docker Compose
        - Docker Compose Version: v5.8.1


