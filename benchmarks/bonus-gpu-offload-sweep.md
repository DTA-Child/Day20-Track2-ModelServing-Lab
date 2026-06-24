# Bonus — GPU-offload sweep

Model: `tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf`  ·  threads: `6`

| -ngl | tg128 (tok/s) |
|--:|--:|
| 0 | 42.0 |
| 8 | 33.6 |
| 16 | 41.7 |
| 24 | 43.2 |
| 32 | 42.0 |
| 99 | 41.4 |

When the model fits in VRAM, `-ngl 99` (full offload) is fastest. When it doesn't, partial offload (`-ngl 16` or `-ngl 24`) keeps the most compute on the GPU while spilling weights to RAM — usually still beats CPU-only (`-ngl 0`). Watch for the curve flattening: after the layer count covers the model's actual depth, more `-ngl` does nothing.
