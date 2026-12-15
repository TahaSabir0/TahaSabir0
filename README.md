<h1><img src="https://emojis.slackmojis.com/emojis/images/1531849430/4246/blob-sunglasses.gif?1531849430" width="30"/> Hey! Nice to see you.</h1>

<p>
  I'm <b>Taha Sabir</b>, a Computer Science undergrad (Math minor) at <b>Gettysburg College</b> and a research assistant in the
  <b>BioMedIA Lab at MBZUAI</b>, working with Mohammad Yaqub and Tausifa Jan Saleem.
  I work on <b>vision-language models for medical imaging</b>: when does one model trained on very different modalities
  (X-ray, ultrasound, dental scans, microscopy) gain from sharing what it learns, and when is each domain better off specializing?
</p>

<p>
  🎓 <b>Looking for a Fall 2027 PhD position</b> in computer vision and multimodal learning, especially for medical imaging.
</p>

<p>
  🌐 <a href="https://tahasabir0.github.io">tahasabir0.github.io</a> &nbsp;·&nbsp;
  📄 <a href="https://tahasabir0.github.io/Taha-Sabir-CV.pdf?v=2026-12-15b">CV (PDF)</a> &nbsp;·&nbsp;
  📝 <a href="https://arxiv.org/abs/2610.19901">Paper (arXiv)</a>
</p>

<h3>Research interests</h3>
<p>
  Vision-language models · multi-task and multi-domain learning · parameter-efficient fine-tuning · calibrated prediction · efficient training systems
</p>

<h3>Things I work with</h3>
<p>
  <img alt="Python" src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="PyTorch" src="https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img alt="Hugging Face" src="https://img.shields.io/badge/-Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
  <img alt="LoRA / PEFT" src="https://img.shields.io/badge/-LoRA%20%2F%20PEFT-6B46C1?style=flat-square" />
  <img alt="OpenCV" src="https://img.shields.io/badge/-OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img alt="NumPy" src="https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
  <img alt="Pandas" src="https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/-Docker-46a2f1?style=flat-square&logo=docker&logoColor=white" />
  <img alt="LaTeX" src="https://img.shields.io/badge/-LaTeX-008080?style=flat-square&logo=latex&logoColor=white" />
  <img alt="C++" src="https://img.shields.io/badge/-C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white" />
  <img alt="Java" src="https://img.shields.io/badge/-Java-007396?style=flat-square&logo=java&logoColor=white" />
</p>

<h3>Featured work</h3>
<table>
  <thead align="center">
    <tr>
      <td><b>🚀 Project</b></td>
      <td><b>What it is</b></td>
      <td><b>Tech</b></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/TahaSabir0/FLARE26-Hexapus"><b>FLARE26-Hexapus</b></a></td>
      <td>🥇 First place, MICCAI FLARE 2026 Task 3 (2D track). Official code for <i>Multimodal Medical Image Parsing with Task-Specific Low-Rank Adapters</i>: one frozen 4-bit Qwen3.5-9B with question-routed QLoRA adapters for diagnosis, detection, counting, regression and report generation.</td>
      <td>PyTorch • QLoRA • Qwen3.5 • Docker</td>
    </tr>
    <tr>
      <td><a href="https://github.com/TahaSabir0/decision-vlm-medical"><b>Decision Readouts for Medical VLMs</b></a></td>
      <td>Should a VLM write its answer or read out a probability for each option? Seven fine-tuned setups on 10 medical imaging datasets: decision pre-training's zero-shot lead vanishes after fine-tuning, and a 4B decision readout matches a 9B generative model on accuracy while giving every option a probability in one pass. Multi-label results favor the readout, pending a matched-recipe control.</td>
      <td>PyTorch • LoRA • Qwen3.5 • Bootstrap stats</td>
    </tr>
    <tr>
      <td><a href="https://github.com/TahaSabir0/fault-tolerant-distributed-training"><b>Fault-Tolerant Multi-Site Training</b></a></td>
      <td>Built with Anwar Reghai. Six MedMNIST modalities act as hospitals that never share an image; I built the ML side: DiLoCo syncing, update screening and a failure simulator. Syncing every 10 steps beats syncing every step, screening is essential, and no site beats training alone.</td>
      <td>PyTorch • DiLoCo • Federated learning • GCP</td>
    </tr>
    <tr>
      <td><a href="https://github.com/TahaSabir0/Automatic-Guitar-Tuning-Stand"><b>Auto-Tuning Guitar Robot</b></a></td>
      <td>Standalone Arduino stand that tunes a guitar by itself (Gettysburg Digital Technology Summer Fellowship 2025, demo video in the repo). A contact microphone and op-amp circuit feed real-time FFT pitch detection: 1024 samples at 4 kHz, Hamming window, per-string frequency gates, quadratic sub-bin interpolation and SNR filtering, so several strings are read from one strum. A stepper-motor strummer plucks the strings and PID-controlled DC gearmotors turn the pegs, with error measured in cents. I traced battery-mode failures to a 2.5% clock drift and corrected for it at runtime.</td>
      <td>C++ • Arduino • FFT • PID • Embedded</td>
    </tr>
    <tr>
      <td><a href="https://cs.gettysburg.edu/~tneller/archive/cs371/picarx/25sp/1/"><b>AI Line-Tracking Robot</b></a></td>
      <td>Five-student course project (Spring 2025) that calibrated a SunFounder PiCar-X for camera-based navigation. It covered line-sensor steering calibration, camera pan/tilt/roll calibration with OpenCV chessboard and Hough-line horizon detection, and Lucas–Kanade optical flow for staying on course. I worked on the optical-flow code and the pan/tilt calibration.</td>
      <td>Python • OpenCV • Raspberry Pi</td>
    </tr>
  </tbody>
</table>

<h3>Where to find me</h3>
<p>
  <a href="https://tahasabir0.github.io" target="_blank">
    <img alt="Website" src="https://img.shields.io/badge/website-1f6feb?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/tahasabir/" target="_blank">
    <img alt="LinkedIn" src="https://img.shields.io/badge/linkedin-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://x.com/TahaSabir0" target="_blank">
    <img alt="X" src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" />
  </a>
  <a href="mailto:sabita01@gettysburg.edu" target="_blank">
    <img alt="Email" src="https://img.shields.io/badge/email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>
