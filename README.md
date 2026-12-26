<h1 align="center">Raja Rathour <img src="assets/pixel/keyboard-cat.gif" width="48" alt=""></h1>

<p align="center">
  <strong>ML systems · CUDA · Databases</strong><br>
  Mathematics and Computing · DTU ’28
</p>

<p align="center">
  <img src="assets/pixel/night-shift.gif" width="560" alt="A pixel art workstation glowing blue and pink at night">
</p>

<p align="center">
  <a href="https://raja-portfolio-ebon.vercel.app/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/raja-rathour/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:imraja729@gmail.com">Email</a>
</p>

## <img src="assets/pixel/code.gif" width="30" alt=""> Under the hood

### [FFmpeg](https://github.com/Raja-89/gsoc-2026-ffmpeg) · Google Summer of Code 2026

Why copy a video frame back to the CPU when the model runs on the GPU? I worked on letting FFmpeg’s LibTorch backend read CUDA frames directly. I also added batching so the last few frames still get processed when a video ends mid-batch.

[CUDA patch](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls/23848) · [Batching patch](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls/23693) · [Project report](https://github.com/Raja-89/gsoc-2026-ffmpeg#readme)

### [FluxDB](https://github.com/Raja-89/FluxDB) · A database in C++20

I built FluxDB to find out when a database can safely reply `OK`. I verified **one million keys** after a process restart using two recovery paths, log replay and snapshot restore. A power failure can still lose recent writes under the default policy.

[Try the terminal](https://raja-fluxdb.duckdns.org/#play) · [Benchmarks](https://raja-fluxdb.duckdns.org/#benchmarks) · [A recovery bug I tracked down](https://github.com/Raja-89/FluxDB/blob/main/ENGINEERING_CASE_STUDIES.md#7-when-a-length-field-lost-acknowledged-writes)

## <img src="assets/pixel/runner.gif" width="40" alt=""> Side quests

**[Interceptor](https://github.com/Raja-89/interceptor-4x4)** · Winner, Brainwave 2.0 MLH<br>
Routes videos to specialist deepfake detectors and highlights the regions that influenced each prediction. [Try it ↗](https://interceptor-4x4.vercel.app/)

**[TaxaFormer](https://github.com/Raja-89/OceanEYE-s-TaxaFormer)** · Top 1%, Smart India Hackathon 2025<br>
Searches marine DNA sequences using transformer embeddings and FAISS, then flags uncertain matches for review. [Try it ↗](https://oceaneye-taxaformer.vercel.app/)

<details>
<summary><strong>My toolkit</strong></summary>

- **Systems** · C, C++, CUDA, Linux, Docker, Git
- **Machine learning** · Python, PyTorch, LibTorch, OpenCV, FAISS, scikit-learn
- **Applications** · TypeScript, JavaScript, SQL, LangGraph

</details>

<details>
<summary><strong>Explore my contribution graph in 3D</strong></summary>

![Three-dimensional view of Raja-89’s GitHub contributions](profile-3d-contrib/profile-night-view.svg)

</details>

---

<p align="center">
  Open to remote roles, internships and open-source collaborations.<br>
  <a href="mailto:imraja729@gmail.com"><strong>Get in touch ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Raja-89/Cool-GIFs-For-GitHub">GIF collection</a>
</p>
