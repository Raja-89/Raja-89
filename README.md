<p align="center">
  <img src="assets/raja.svg" width="100%" alt="Raja Rathour — ML systems, GPU inference and open source">
</p>

<p align="center">
  <a href="https://raja-portfolio-ebon.vercel.app/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/raja-rathour/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:imraja729@gmail.com">Email</a>
</p>

I’m a **Mathematics and Computing** student at **Delhi Technological University** (B.Tech, 2024–2028). I work on video inference and database internals. Two questions keep drawing me back to systems programming.

### Can a video frame stay on the GPU all the way to inference?

**[FFmpeg · Google Summer of Code 2026](https://github.com/Raja-89/gsoc-2026-ffmpeg)** &nbsp; `C++` `CUDA` `LibTorch`

I worked on FFmpeg’s LibTorch backend to let a model read CUDA frames directly from GPU memory. I also added frame batching, including the easy-to-miss case where a video ends before the last batch fills up.

[CUDA mapping patch](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls/23848) · [Batching patch](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls/23693) · [Project report](https://github.com/Raja-89/gsoc-2026-ffmpeg#readme)

### Which writes survive a crash?

**[FluxDB](https://github.com/Raja-89/FluxDB)** &nbsp; `C++20` `Linux` `epoll`

I built FluxDB to see exactly when a database can safely reply `OK`. Its default policy can lose recent writes on power failure. In separate process-restart tests, I verified **one million keys** after replaying the write-ahead log and again after loading a snapshot.

[Open the terminal](https://raja-fluxdb.duckdns.org/#play) · [Explore the benchmarks](https://raja-fluxdb.duckdns.org/#benchmarks) · [Read about a recovery bug](https://github.com/Raja-89/FluxDB/blob/main/ENGINEERING_CASE_STUDIES.md#7-when-a-length-field-lost-acknowledged-writes)

## Applied machine learning

**[Interceptor](https://github.com/Raja-89/interceptor-4x4)** &nbsp; / &nbsp; Computer vision<br>
A video analysis pipeline that routes clips to specialist deepfake detectors and uses Grad-CAM to show which regions influenced a prediction. **Winner, Brainwave 2.0 MLH.** [Try the demo ↗](https://interceptor-4x4.vercel.app/)

**[TaxaFormer](https://github.com/Raja-89/OceanEYE-s-TaxaFormer)** &nbsp; / &nbsp; Marine biodiversity<br>
A search tool for marine environmental DNA. It uses transformer embeddings and FAISS to find similar sequences and flag uncertain matches for review. **Top 1%, Smart India Hackathon 2025.** [Try the demo ↗](https://oceaneye-taxaformer.vercel.app/)

<details>
<summary><strong>Tools I use</strong></summary>

- **Systems** · C, C++, CUDA, Linux, Docker, Git
- **Machine learning** · Python, PyTorch, LibTorch, OpenCV, FAISS, scikit-learn
- **Applications** · TypeScript, JavaScript, SQL, LangGraph

</details>

<details>
<summary><strong>My GitHub activity in 3D</strong></summary>

![Three-dimensional view of Raja-89’s GitHub contributions](profile-3d-contrib/profile-night-view.svg)

</details>

---

**Open to remote roles, internships and open-source collaborations** in ML infrastructure, computer vision and applied AI. [Get in touch →](mailto:imraja729@gmail.com)
