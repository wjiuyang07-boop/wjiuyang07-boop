# Hi, I'm Jon 👋
### **C++ & Media Architect | Low-Latency Streaming & Edge AI**

14+ years of experience engineering high-throughput, low-latency media pipelines. I specialize in solving memory bottlenecks, pipeline state crashes, and hardware frame drops on NVIDIA Jetson and Edge GPUs.

---

## 🚀 High-Performance Native C++ Engine Benchmarks

Built a proprietary, native C++ RTSP processing architecture (*FFmpeg HW Decode + V4L2 DMA-BUF + TensorRT-Alpha*) running entirely on the GPU with unified memory.

| Hardware Target | Concurrent RTSP Streams | Total Benchmark FPS | Memory Strategy | CPU Overhead |
| :--- | :--- | :--- | :--- | :--- |
| **NVIDIA GTX 1650** | **9 Channels** (1080p) | **120 FPS** | Zero-Copy DMA-BUF | **< 3%** |
| **Jetson Xavier NX** | **6 Channels** (1080p) | **85 FPS** | Unified NvBufSurface | **< 5%** |

---

## 🛠️ Core Capabilities & Production Logic

* **Zero-Copy Memory Pipeline**: Seamless DMA-BUF / NVMM surface passing across NVDEC decoder and TensorRT inference kernels without CPU-GPU marshalling overhead.
* **Commercial Streaming Features**: Multi-threaded **Ring Buffer** for zero-packet-loss Pre-recording, dynamic event triggers, and lock-free fast snapshotting.
* **Custom Engine vs. Framework Overhead**: Bypasses heavy, fragile GStreamer wrappers to eliminate process-level `SIGSEGV` and VIC context crashes.

---

## 🧰 Tech Stack

* **Languages & APIs**: Modern C++ (C++17/20), CUDA, Boost.Asio, C API
* **Media & Streaming**: FFmpeg (Libav source level), RTSP, WebRTC, SRT, WHEP, V4L2 DMA-BUF
* **Edge AI & Acceleration**: NVIDIA Jetson, DeepStream, TensorRT (TensorRT-Alpha integration), EGLImage, NvBufSurface

---

## ✉️ Contact & Collaboration

Specialized in high-stakes C++ media engineering, low-latency edge pipeline architecture, and performance optimization for budget hardware.

* **Upwork**: Available for technical consulting and edge AI pipeline design.
* **Email**: `wjiuyang07@gmail.com`

* <img width="1849" height="973" alt="20260723141509_243_172" src="https://github.com/user-attachments/assets/e6690d14-2397-4e0c-8b03-6248e6018aa1" />
