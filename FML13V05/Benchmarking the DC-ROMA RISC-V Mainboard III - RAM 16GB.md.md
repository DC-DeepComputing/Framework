# DC-ROMA RISC-V Mainboard III Benchmark -32G （EN）

The DC-ROMA RISC-V Mainboard III is DeepComputing's third-generation RISC-V mainboard for the Framework Laptop 13. It is the first laptop mainboard built on the SpacemiT K3, an RVA23-compliant SoC.

This document covers tests on the Ubuntu image, including CPU, memory, storage, GPU, Wi-Fi, native compilation, local LLM inference, and temperatures under sustained load.

## Test platform

| Item | Configuration |
| --- | --- |
| Mainboard | DC-ROMA RISC-V Mainboard III (device model FML13V05) |
| SoC | SpacemiT K3: 8 × X100 general-purpose cores (RVA23) + 8 × A100 AI cores |
| CPU clock | X100: 2.0 GHz, A100: 1.8 GHz |
| Memory | 32 GB LPDDR5 |
| Storage | Samsung SSD 970 EVO Plus 1TB (NVMe) |
| GPU | Imagination PowerVR B-Series BXM-4-64, OpenGL ES 3.2 build 24.2@6603887 |
| Wi-Fi | Intel Wi-Fi 6E AX210 |
| Display | Framework 13, 2256×1504 |
| OS | Ubuntu 26.04, GNOME on Wayland |
| Kernel | 6.18.3-fml13v05 |
| Compiler | GCC 15.2.0 (Bianbu); The default `-march` already includes the V extension |
| Power | USB-C PD 20 V charger, battery full |

- The K3 has 16 cores, but the system schedules ordinary processes only on the 8 X100 general-purpose cores (CPUs 0–7). The A100 AI cores do not run regular tasks. Every "all threads" result below therefore uses 8 threads. The LLM section tests the A100 cores separately, and STREAM and 7-Zip also include a few A100 comparisons.

## Test results at a glance

| Test | Result |
| --- | --- |
| Geekbench 7 single / multi-core | 330 / 1822 |
| 7-Zip 1 thread / 8 threads | 2,530 / 18,426 MIPS |
| STREAM Triad (8 threads) | 18.1 GB/s |
| NVMe sequential read/write | 3,294 / 2,980 MB/s |
| NVMe 4K random read/write (QD32) | 295k / 149k IOPS |
| glmark2 (800×600 window) | 1720 |
| Native build of Linux 6.12 defconfig | 18 min 16 s |
| Qwen2.5-1.5B Q4_0 on X100 cores | prompt 62 t/s, generation 15.6 t/s |
| Qwen2.5-1.5B Q4_0 on A100 AI cores | prompt 203 t/s, generation 18.9 t/s |
| Qwen3-30B-A3B Q4_0 on A100 AI cores | prompt 110 t/s, generation 10.0 t/s |
| 8-core full load for 10 minutes (cold start) | CPU peaks at 57 °C, clock steady at 2.0 GHz |

## CPU

### Geekbench 7

| Test | Score |
| --- | --- |
| Single-core | **330** |
| Multi-core | **1822** |

- Version: Geekbench 7.1.2 Preview for Linux RISC-V
- Result: https://browser.geekbench.com/v7/cpu/1107345

The multi-core score is about 5.5× the single-core score. Note that Geekbench for RISC-V is still in preview, so cross-architecture comparisons should be made with caution.

### 7-Zip

7-Zip 26.00's built-in benchmark (`7z b`) is the most common cross-platform reference for integer performance.

| Threads | Overall rating | Compression | Decompression |
| --- | --- | --- | --- |
| 1 thread | **2,530 MIPS** | 2,316 MIPS | 2,745 MIPS |
| 8 threads | **18,426 MIPS** | 15,921 MIPS | 20,930 MIPS |

Eight threads deliver 7.3× the single-thread result at 747% CPU usage, so multi-core scaling is close to linear. 7-Zip measures about 1.98 GHz with one thread and about 1.95 GHz with eight.

### OpenSSL (single thread)

`openssl speed -evp`, 16 KB blocks:

| Algorithm | Throughput |
| --- | --- |
| AES-256-GCM | 1.74 GB/s |
| SHA-256 | 1.41 GB/s |

AES-256-GCM reaches 1.7 GB/s on a single thread, and SHA-256 reaches 1.4 GB/s. The image ships OpenSSL 3.5.3 built by Bianbu. The X100 supports the RISC-V vector crypto extensions (Zvkned, Zvkg, Zvknh and others), and at this speed OpenSSL is clearly using them.

## Memory

### STREAM (multi-threaded bandwidth)

STREAM is the standard benchmark for sustained memory bandwidth. Each array has 80 million elements (about 1.9 GB across the 3 arrays), far larger than the caches, so the results reflect the memory bandwidth available to the X100 cores. The same test on the 8 A100 cores gives a Triad of 20.8 GB/s.

| Kernel | 1 thread | 8 threads |
| --- | --- | --- |
| Copy | 12.9 GB/s | **18.8 GB/s** |
| Scale | 10.6 GB/s | 18.8 GB/s |
| Add | 9.5 GB/s | 18.1 GB/s |
| Triad | 9.5 GB/s | **18.1 GB/s** |

A single thread already uses half to two-thirds of the available bandwidth, and eight threads settle at about 18 GB/s.

We also built a second copy with `-march=rv64gcv`. The results are almost identical (8-thread Triad 17.9 GB/s), for two reasons: the system GCC already enables the V extension by default, and STREAM is limited by memory, not compute.

### tinymembench (single-thread bandwidth and latency)

- Single-thread bandwidth:

| Test | Bandwidth |
| --- | --- |
| C copy | 5,785 MB/s |
| standard memcpy | 5,952 MB/s |
| C fill | 15,419 MB/s |
| standard memset | 16,266 MB/s |

- Random-access latency (single random read, on top of L1 latency):

| Buffer size | Normal pages | Huge pages |
| --- | --- | --- |
| 64 KiB | 0.0 ns | 0.0 ns |
| 128 KiB | 4.3 ns | 4.0 ns |
| 512 KiB | 10.3 ns | 7.4 ns |
| 2 MiB | 12.1 ns | 8.5 ns |
| 4 MiB | 30.0 ns | 10.5 ns |
| 8 MiB | 91.4 ns | 79.2 ns |
| 16 MiB | 131.5 ns | 112.8 ns |
| 64 MiB | 167.1 ns | 138.0 ns |

The latency curve shows the cache hierarchy:

- Up to 64 KiB, there is almost no added latency.
- From 128 KiB to 2 MiB, latency rises by 4–12 ns, which is the L2 cache (lscpu reports 10 MiB of L2 in 4 instances).
- Latency starts climbing at 4 MiB, and from 8 MiB on, accesses are effectively going to DRAM.
- With huge pages, latency at 4 MiB drops from 30.0 ns to 10.5 ns, so most of the cost in that range is TLB misses.

tinymembench's memcpy (5.95 GB/s) looks like less than half of STREAM Copy (12.9 GB/s) because the two count differently. tinymembench counts only the bytes copied, while STREAM counts both the bytes read and the bytes written. Converted to the same basis, they are fairly close (5.95 × 2 = 11.9 GB/s).

## Storage: fio

- fio with libaio and direct I/O, a 4 GiB test file on the ext4 root partition, 30 seconds per test.

| Test | Result |
| --- | --- |
| Sequential read, 1 MiB, QD32 | **3,294 MB/s** |
| Sequential write, 1 MiB, QD32 | **2,980 MB/s** |
| 4 KiB random read, QD32 × 4 jobs | **295k IOPS (1.2 GB/s)** |
| 4 KiB random write, QD32 × 4 jobs | **149k IOPS (609 MB/s)** |
| 4 KiB random read, QD1 | 15.3k IOPS |
| 4 KiB random write, QD1 | 25.6k IOPS |

Sequential reads and writes are both around 3 GB/s, close to what this 970 EVO Plus can do over PCIe 3.0 x4 (rated at 3,500 MB/s read). The K3's PCIe controller is not holding the drive back. Random 4K reads approach 300k IOPS, which is plenty for everyday use and compiling.

## GPU: glmark2

- Command: `glmark2-es2-wayland` (glmark2 2023.01). Each mode runs 3 times, and the median is reported.

| Scene | 800×600 window (FPS) | Fullscreen 3384×2256 (FPS) |
| --- | --- | --- |
| build (use-vbo=true) | 2516 | 282 |
| texture (linear) | 2602 | 278 |
| shading (phong) | 1783 | 203 |
| bump (high-poly) | 891 | 222 |
| effect2d (5×5 convolution) | 571 | 40 |
| desktop (blur, 4 windows) | 466 | 49 |
| buffer (map, interleave=false) | 221 | 217 |
| ideas | 1203 | 263 |
| jellyfish | 806 | 133 |
| shadow | 933 | 80 |
| refract | 116 | 13 |
| terrain | 54 | 9 |
| **glmark2 score** | **1720** | **198** |

The driver provides full **OpenGL ES 3.2** and works properly on the Wayland desktop. In windowed mode, the light scenes all run above 1000 FPS. The heaviest ones, terrain (54 FPS) and refract (116 FPS), are a better indication of what this GPU does under complex shading.

The fullscreen run rendered at 3384×2256, exactly 1.5× the panel's 2256×1504. This comes from the image's default 150% scaling, and it means 2.25× as many pixels as the native panel. The fullscreen score of 198 is therefore conservative; a fullscreen run at native resolution would score higher.

## Wi-Fi: iperf3

- The card is an Intel Wi-Fi 6E AX210.
- Method: `iperf3 -s` on the board, with a Windows PC on the same LAN as the client (iperf3 3.20), with a single stream and with 4 parallel streams, 30 seconds per test.
- Test conditions:

| Item | Value |
| --- | --- |
| Standard | Wi-Fi 6 (802.11ax), 5 GHz |
| Channel | 149, 80 MHz |
| Spatial streams | 2 |
| Negotiated rate | 1201 Mbit/s receive, 1081–1134 Mbit/s transmit (HE-MCS 10–11) |
| Signal | −28 dBm (laptop next to the router) |
| Peer | Gigabit Ethernet, same subnet |

- Results:

| Direction | Single stream | 4 parallel streams |
| --- | --- | --- |
| PC → board (board receiving) | **789 Mbit/s** | **860 Mbit/s** |
| Board → PC (board sending) | **567 Mbit/s** | **681 Mbit/s** |
| Both at once (single stream) | 709 Mbit/s received, 136 Mbit/s sent by the board | — |

- Download peaks at 860 Mbit/s. That is close to the limit of the peer's gigabit Ethernet port and about 70% of the negotiated rate, which is a very good result for a two-stream Wi-Fi 6 link on an 80 MHz channel.
- Upload is somewhat lower, at 681 Mbit/s with 4 streams.
- When both directions run at once, the receive direction takes most of the bandwidth.

This shows that the AX210 driver works properly on the K3 platform, with two streams and Wi-Fi 6's high-order modulation both in use. The card also supports 160 MHz channels and the 6 GHz band, which the router in this test did not use.

## Native compilation: the Linux kernel

- A native build of the Linux 6.12 RISC-V defconfig on the board (`make defconfig && make -j8`, kernel plus all modules):

| Item | Result |
| --- | --- |
| Time | **1,096 s (18 min 16 s)** |

Building a full defconfig kernel in about 18 minutes makes native RISC-V development on the laptop practical, without relying on cross-compilation.

## Local LLM: llama.cpp

- The K3 has two sets of cores that can run LLMs: the 8 X100 general-purpose cores, and the 8 A100 AI cores, which add SpacemiT's matrix extension (IME2). We tested both with the same parameters: `llama-bench -p 512 -n 128`, with 5 repetitions each for the 0.5B and 1.5B models and 3 for the others.

### X100 general-purpose cores (upstream llama.cpp)

Upstream llama.cpp (commit 459ab1c, CPU backend, which enables RVV vector instructions automatically at build time):

| Model | Quantization | Threads | Prompt processing | Generation |
| --- | --- | --- | --- | --- |
| Qwen2.5-0.5B-Instruct | Q4_0 | 4 | 99.0 t/s | 34.4 t/s |
| Qwen2.5-0.5B-Instruct | Q4_0 | 8 | 185.7 t/s | 43.8 t/s |
| Qwen2.5-1.5B-Instruct | Q4_0 | 4 | 31.8 t/s | 11.8 t/s |
| Qwen2.5-1.5B-Instruct | Q4_0 | 8 | 62.5 t/s | 15.6 t/s |
| Qwen2.5-7B-Instruct | Q4_0 | 4 | 6.8 t/s | 3.1 t/s |
| Qwen2.5-7B-Instruct | Q4_0 | 8 | 13.5 t/s | 3.9 t/s |
| Qwen3-30B-A3B | Q4_0 | 4 | 10.9 t/s | 5.8 t/s |
| Qwen3-30B-A3B | Q4_0 | 8 | 21.0 t/s | 7.8 t/s |
| Qwen3.6-35B-A3B | Q4_0 | 4 | 9.8 t/s | 4.1 t/s |
| Qwen3.6-35B-A3B | Q4_0 | 8 | 18.8 t/s | 5.5 t/s |

All of the models above use Q4_0 quantization, and the A100 results below use the same model files.

### A100 AI cores (SpacemiT llama.cpp)

SpacemiT's llama.cpp 0.2.6 (the prebuilt release on GitHub) uses the IME2 instructions on the A100 cores. It moves its inference threads to the A100 cores (CPUs 8–15) by itself, so no manual pinning is needed.

```
GGML_SPACEMIT_BACKEND=1 llama-bench -m qwen2.5-1.5b-instruct-q4_0.gguf -dev SPACEMIT0 -t 8 -p 512 -n 128 -fa 1 -lm none
```

The same Q4_0 models, compared with the X100 results:

| Model | Threads | Prompt processing: X100 → A100 | Speedup | Generation: X100 → A100 | Speedup |
| --- | --- | --- | --- | --- | --- |
| Qwen2.5-0.5B Q4_0 | 4 | 99.0 → 560.3 t/s | 5.7× | 34.4 → 45.6 t/s | 1.3× |
| Qwen2.5-0.5B Q4_0 | 8 | 185.7 → 793.3 t/s | 4.3× | 43.8 → 50.9 t/s | 1.2× |
| Qwen2.5-1.5B Q4_0 | 4 | 31.8 → 127.7 t/s | 4.0× | 11.8 → 18.3 t/s | 1.6× |
| Qwen2.5-1.5B Q4_0 | 8 | 62.5 → 203.2 t/s | 3.3× | 15.6 → 18.9 t/s | 1.2× |
| Qwen2.5-7B Q4_0 | 4 | 6.8 → 17.4 t/s | 2.6× | 3.1 → 4.1 t/s | 1.3× |
| Qwen2.5-7B Q4_0 | 8 | 13.5 → 38.4 t/s | 2.8× | 3.9 → 4.6 t/s | 1.2× |
| Qwen3-30B-A3B Q4_0 | 4 | 10.9 → 64.2 t/s | 5.9× | 5.8 → 9.5 t/s | 1.6× |
| Qwen3-30B-A3B Q4_0 | 8 | 21.0 → 110.1 t/s | 5.2× | 7.8 → 10.0 t/s | 1.3× |
| Qwen3.6-35B-A3B Q4_0 | 4 | 9.8 → 59.3 t/s | 6.0× | 4.1 → 7.2 t/s | 1.8× |
| Qwen3.6-35B-A3B Q4_0 | 8 | 18.8 → 88.5 t/s | 4.7× | 5.5 → 8.0 t/s | 1.4× |

A few observations:

- **Prompt processing gains the most**: 2.6–6.0× over the X100 cores. This step is mostly large matrix multiplication, which is what IME2 is built for. The difference matters most when reading long documents or long chat histories.
- **Generation is 1.2–1.8× faster**. On the A100 cores, going from 4 to 8 threads barely improves generation (18.3 to 18.9 t/s on the 1.5B model), so it's already limited by memory bandwidth.
- **Prompt speed varies between runs**. On the A100 cores, the prompt speed of the small models can differ by up to about 20% each time the program is restarted, and one 4-thread run of the 0.5B model reached only half its usual speed. The A100 prompt speeds shown for the 0.5B, 1.5B, 7B, and 30B models are therefore medians over several starts.
- **The A100 cores are only for AI workloads**. They are slower than the X100 cores for ordinary programs: single-thread 7-Zip scores 1,490 MIPS against 2,549 MIPS on an X100 core, about 58%. That is why the system does not schedule ordinary processes on them by default.

## Temperatures under sustained load

`stress-ng --cpu 8` ran all cores at full load for 10 minutes, logging every thermal zone every 5 seconds. Before the test, the board was powered off and left to cool, then cold-booted and left idle for about a minute before the load started.

| Zone | Start | After 10 min | Peak |
| --- | --- | --- | --- |
| CPU cluster0 | 45 °C | 57 °C | 57 °C |
| CPU cluster1 | 41 °C | 53 °C | 53 °C |
| CPU cluster2 | 43 °C | 54 °C | 54 °C |
| CPU cluster3 | 40 °C | 50 °C | 51 °C |
| GPU | 42 °C | 54 °C | 54 °C |
| Battery | 30.7 °C | 32.5 °C | 32.5 °C |

- After about 1 minute of load, cluster0 reached 54 °C, then climbed slowly to 57 °C, far below the 95 °C passive-cooling trip and the 115 °C critical trip on clusters 1 and 2.
- All 8 threads ran at full load the whole time (99.4% CPU), and the test passed with no errors.
- The actual clock stays at about 2.0 GHz throughout (measured with perf), with no throttling.
- When cluster0 reaches 55 °C, the fan speeds up from about 1,300 RPM to about 3,400 RPM. It drops back to about 1,400 RPM within half a minute after the load stops.
- Battery temperature rises by less than 2 °C.
- When the same load runs right after kernel builds and LLM tests, cluster0 peaks at 63 °C with no loss of performance.

The temperature trips on cluster0 control the fan speed, not CPU throttling.

## Power

| Scenario | System power |
| --- | --- |
| Idle (desktop, screen on) | 15.7 W |
| Standby (screen off, idle) | 12.4 W |
| stress-ng, 8 cores at full load | 22.3 W |
| Kernel build (8 threads) | 23.5 W |
| glmark2 fullscreen | 19.4 W |

## Summary

- **CPU**: 8 X100 cores at about 2 GHz score 18,426 MIPS in 7-Zip with 8 threads, with near-linear multi-core scaling. A full native Linux kernel build takes about 18 minutes.
- **Memory**: about 18 GB/s of STREAM bandwidth with 8 threads, and 9–13 GB/s from a single thread.
- **Storage**: PCIe NVMe delivers about 3 GB/s sequential read and write, and approaches 300k random 4K read IOPS, so it is not a bottleneck.
- **GPU**: the OpenGL ES 3.2 driver works under Wayland, and everyday desktop use, browsing, and light graphics are fine.
- **AI**: on the same 1.5B model, the A100 AI cores process prompts 3.3× faster than the X100 cores (203 vs 62 tokens/s) and generate 1.2× faster (18.9 vs 15.6 tokens/s). With 32 GB of memory the board also fits the 30B Qwen3-30B-A3B, which generates 10.0 tokens/s on the A100 cores.
- **Thermals**: a 10-minute full load from a cold start peaks at 57 °C, and at 63 °C after long continuous load, with no throttling in either case.
- **Vector and crypto extensions**: the system compiler emits V-extension code by default, and single-thread AES-GCM reaches 1.7 GB/s and SHA-256 reaches 1.4 GB/s.

For a RISC-V laptop, the DC-ROMA Mainboard III is ready for everyday desktop use and native development.
