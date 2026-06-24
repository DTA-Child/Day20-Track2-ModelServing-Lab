# Reflection — Lab 20 (Personal Report)

> **Đây là báo cáo cá nhân.** Mỗi học viên chạy lab trên laptop của mình, với spec của mình. Số liệu của bạn không so sánh được với bạn cùng lớp — chỉ so sánh **before vs after trên chính máy bạn**. Grade rubric tính theo độ rõ ràng của setup + tuning của bạn, không phải tốc độ tuyệt đối.

---

**Họ Tên:** Trần Tiến Đạt  
**Cohort:** A20-K2  
**Ngày submit:** 2026-06-24

---

## 1. Hardware spec (từ `00-setup/detect-hardware.py`)

- **OS:** Ubuntu 24.04 (WSL2 trên Windows)
- **CPU:** Intel(R) Core(TM) i7-10750H @ 2.60GHz
- **Cores:** 6 physical / 12 logical
- **CPU extensions:** AVX2
- **RAM:** 15.8 GB
- **Accelerator:** NVIDIA GeForce GTX 1650, 4096 MiB
- **llama.cpp backend đã chọn:** CUDA
- **Recommended model tier:** TinyLlama-1.1B (Q4_K_M)

**Setup story** (≤ 80 chữ): Chạy trên WSL2 nên phải cài CUDA Toolkit 12.8 để `nvcc` khả dụng. Gặp lỗi CRLF ở các file `.sh` do repo nằm trên ổ D: (Windows), đã fix bằng `sed -i 's/\r$//'`. Build `llama-cpp-python` với `LLAMA_CUDA=1` thành công; model TinyLlama-1.1B Q4_K_M được chọn do VRAM 4 GB hạn chế.

---

## 2. Track 01 — Quickstart numbers (từ `benchmarks/01-quickstart-results.md`)

Settings: `n_threads=6`, `n_ctx=2048`, `n_batch=512`, `n_gpu_layers=99`.

| Model | Load (ms) | TTFT P50/P95 (ms) | TPOT P50/P95 (ms) | E2E P50/P95/P99 (ms) | Decode rate (tok/s) |
|---|---|---:|---:|---:|---:|---:|
| tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf | 37560 | 155 / 392 | 26.8 / 29.6 | 1822 / 2056 / 2124 | 37.4 |
| tinyllama-1.1b-chat-v1.0.Q2_K.gguf | 23454 | 175 / 244 | 23.4 / 24.5 | 1621 / 1718 / 1735 | 42.8 |

**Một quan sát** (≤ 50 chữ): Q2_K decode nhanh hơn Q4_K_M khoảng 14% (42.8 vs 37.4 tok/s) và load nhanh hơn đáng kể, nhưng với model 1.1B thì chênh lệch chất lượng giữa hai quant ít rõ rệt. Tôi giữ Q4_K_M làm default vì nó cân bằng tốt hơn.

---

## 3. Track 02 — llama-server load test

| Concurrency | Total RPS | TTFB P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|--:|--:|--:|--:|--:|--:|
| 10 | 0.34 | 23000 | 31000 | 31000 | 0 (0.00%) |
| 50 | 0.39 | 20000 | 41000 | 43000 | 0 (0.00%) |

**Một quan sát** (≤ 50 chữ): Khi tăng concurrency từ 10 lên 50, RPS chỉ tăng nhẹ (0.34 → 0.39) trong khi E2E P95 tăng từ 31s lên 41s. Server đã bão hòa vì mỗi request sinh ~200 tokens với model local, nhiều request phải xếp hàng chờ decode slot.

**Batching observation** (từ native `/metrics`): Tôi dùng `make serve` (Python server) để phục vụ locust; server này không expose `/metrics` (ảnh `03-server-running_metrics.png` cho thấy `GET /metrics` trả về `Not Found`). Do đó không ghi nhận được `llamacpp:n_busy_slots_per_decode`. Để có metrics cần chạy `make serve-native` sau khi build `llama-server` từ source.

---

## 4. Track 03 — Milestone integration

- **N16 (Cloud/IaC):** stub: localhost / WSL2 (không triển khai cloud)
- **N17 (Data pipeline):** stub: in-memory `TOY_DOCS` trong `pipeline.py`
- **N18 (Lakehouse):** stub: không có — dữ liệu là static list
- **N19 (Vector + Feature Store):** stub: toy keyword-overlap retrieval

**Nơi tốn nhiều ms nhất** trong pipeline (đo bằng `time.perf_counter` trong `pipeline.py`):

- embed: 0 ms (không dùng embedder, chỉ keyword matching)
- retrieve: 0.0 ms (toy keyword overlap, gần như tức thì)
- llama-server: ~3.0 s trung bình (4633 / 1680 / 2744 ms trên 3 query)

**Reflection** (≤ 60 chữ): Bottleneck nằm ở gọi `/v1/chat/completions` đến llama-server, chiếm gần 100% tổng latency. Phù hợp kỳ vọng: với model chạy local trên laptop, inference latency vượt trội so với retrieval khi retrieval chỉ là toy stub.

---

## 5. Bonus — The single change that mattered most

> **Most important section.** Pick **một** thay đổi từ bonus track đã tạo ra speedup lớn nhất trên máy bạn.

**Change:** Rebuild llama.cpp từ source với `-DGGML_CUDA=ON -DGGML_NATIVE=ON` và sweep `-ngl` (GPU layer offload) bằng `gpu-offload-sweep.py`.

**Before vs after** (số liệu từ `benchmarks/bonus-gpu-offload-sweep.json`):

```
baseline CPU-only:  -ngl 0  → 42.0 tok/s
best partial GPU:  -ngl 24 → 43.2 tok/s
naive full GPU:    -ngl 99 → 41.4 tok/s
speedup vs CPU:    ~1.03×
speedup vs -ngl 8: ~1.29×  (33.6 → 43.2 tok/s)
```

**Tại sao nó work** (1–2 đoạn ngắn — đây là phần grader đọc kỹ nhất):

Với TinyLlama 1.1B trên GTX 1650 4 GB, GPU không nhanh hơn CPU nhiều như lý thuyết dự đoán. Model quá nhỏ nên chi phí copy weights/KV qua PCIe và overhead kernel launch của GPU ăn mất phần lợi thế tính toán. Kết quả `-ngl 24` (partial offload) nhanh nhất vì nó offload vừa đủ layer lên GPU để tận dụng tensor cores mà không kéo toàn bộ pipeline qua PCIe; CPU vẫn xử lý phần còn lại trên RAM cục bộ. `-ngl 8` rất chậm vì một nửa pipeline bị chia nhỏ giữa CPU và GPU, tạo ra nhiều lần chuyển đổi context. Điều này minh họa rõ trade-off "what runs on accelerator vs CPU" từ deck §3: không phải lúc nào full GPU offload cũng tối ưu, đặc biệt với model nhỏ và entry-level GPU.

---

## 6. (Optional) Điều ngạc nhiên nhất

_(1–2 câu — không bắt buộc, nhưng grader vẫn đọc)_

Điều ngạc nhiên nhất là partial GPU offload (`-ngl 24`) lại nhanh hơn cả full offload (`-ngl 99`) và CPU-only (`-ngl 0`) trên TinyLlama 1.1B. Điều này phá vỡ giả định "GPU càng nhiều layer càng tốt" và cho thấy với model nhỏ + entry-level GPU, overhead PCIe/kernel launch ăn mất lợi thế tính toán.

---

## 7. Self-graded checklist

- [x] `hardware.json` đã commit
- [x] `models/active.json` đã commit
- [x] `benchmarks/01-quickstart-results.md` đã commit
- [x] `benchmarks/02-server-results.md` (hoặc CSV từ `record-metrics.py`) đã commit
- [x] `benchmarks/bonus-*.md` đã commit (ít nhất 1 sweep)
- [x] Ít nhất 6 screenshots trong `submission/screenshots/` (xem `submission/screenshots/README.md`)
- [ ] `make verify` exit 0 (chạy ngay trước khi push)
- [ ] Repo trên GitHub ở chế độ **public**
- [ ] Đã paste public repo URL vào VinUni LMS

---

**Quan trọng:** repo phải **public** đến khi điểm được công bố. Nếu private, grader không xem được → 0 điểm.
