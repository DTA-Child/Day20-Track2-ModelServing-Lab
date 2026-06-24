# 02 — llama-server Load Test Results

Server: `make serve` (Python `llama_cpp.server`) on `http://localhost:8080`.
Model: `tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf`.
Load tool: Locust headless (`locust -f 02-llama-cpp-server/load-test.py --headless`).

## Concurrency summary

| Concurrency | Total RPS | Median (ms) | P95 (ms) | P99 (ms) | Failures |
|--:|--:|--:|--:|--:|--:|
| 10 | 0.34 | 23000 | 31000 | 31000 | 0 (0.00%) |
| 50 | 0.39 | 20000 | 41000 | 43000 | 0 (0.00%) |

## Observations

- RPS does not scale much when concurrency rises from 10 to 50 (0.34 → 0.39) because the local model is decode-bound.
- P95 latency grows from 31 s to 41 s under heavier contention, showing queueing delay as requests wait for decode slots.
- No failures, but the latency increase demonstrates saturation on a single laptop GPU.

## Metrics note

The Python server used here does not expose `/metrics`. Native `llama-server` metrics (`llamacpp:n_busy_slots_per_decode`, `requests_processing`) would require building and running `make serve-native`.
