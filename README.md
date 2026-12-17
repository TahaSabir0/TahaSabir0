<h1>Hi, I'm Taha Sabir 👋</h1>

<p>
  I'm a Computer Science undergrad (Math minor) at <b>Gettysburg College</b> and a research assistant in the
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
  📝 <a href="https://arxiv.org/abs/2610.19901">Paper (arXiv)</a> &nbsp;·&nbsp;
  🤗 <a href="https://huggingface.co/TahaSabir0">Hugging Face</a>
</p>

<h3>News</h3>
<ul>
  <li><b>Dec 2026</b>: Released <a href="https://github.com/TahaSabir0/decision-vlm-medical">Decision Readouts for Medical VLMs</a>, a seven-arm study of how medical VLMs should answer fixed-choice clinical questions.</li>
  <li><b>Oct 2026</b>: Our FLARE paper, <i>Multimodal Medical Image Parsing with Task-Specific Low-Rank Adapters</i>, is on <a href="https://arxiv.org/abs/2610.19901">arXiv</a> (first author).</li>
  <li><b>MICCAI 2026</b>: 🥇 Our team won <b>first place and the Outstanding Winner Award</b> in FLARE 2026 Task 3 (2D track). I led the entry and was invited to coauthor the challenge summary paper.</li>
  <li><b>Jun 2026</b>: 🏆 <b>Best Project</b> at MBZUAI's Undergraduate Research Internship Program (UGRIP). While there, I found and reported FLARE benchmark flaws: 229 validation images duplicated in training, 73 bad labels and a mismatched report metric.</li>
  <li><b>In preparation</b>: <i>Sharing or Specializing? A Systematic Study of Parameter-Efficient Vision–Language Model Adaptation for Heterogeneous Medical Image Analysis</i>, with the BioMedIA Lab.</li>
</ul>

<h3>Research interests</h3>
<p>
  Vision-language models · multi-task and multi-domain learning · parameter-efficient fine-tuning · calibrated prediction · efficient training systems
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
      <td>🥇 First place and Outstanding Winner Award, MICCAI FLARE 2026 Task 3 (2D track), first-author paper. Official code for <i>Multimodal Medical Image Parsing with Task-Specific Low-Rank Adapters</i>: one frozen 4-bit Qwen3.5-9B with question-routed QLoRA adapters for diagnosis, detection, counting, regression and report generation.</td>
      <td>PyTorch • QLoRA • Qwen3.5 • Docker</td>
    </tr>
    <tr>
      <td><a href="https://github.com/TahaSabir0/decision-vlm-medical"><b>Decision Readouts for Medical VLMs</b></a></td>
      <td>Should a VLM write its answer or read out a probability for each option? Seven fine-tuned setups on 10 medical imaging datasets, three seeds each. A 4B decision readout matches a 9B generative model on accuracy at less than half the size and scores every option in one forward pass; the head start from decision pre-training is a zero-shot effect that fine-tuning closes.</td>
      <td>PyTorch • LoRA • Qwen3.5 • Bootstrap stats</td>
    </tr>
    <tr>
      <td><a href="https://github.com/TahaSabir0/fault-tolerant-distributed-training"><b>Fault-Tolerant Multi-Site Training</b></a></td>
      <td>Built with Anwar Reghai. Six MedMNIST modalities act as hospitals that never share an image; I built the ML side: DiLoCo syncing, update screening and a failure simulator. Syncing every 10 steps beats syncing every step (77.3% vs 74.5%), and update screening holds accuracy at the clean level when sites send corrupted updates (73.8% vs 21.6% without it).</td>
      <td>PyTorch • DiLoCo • Federated learning • GCP</td>
    </tr>
    <tr>
      <td><a href="https://github.com/TahaSabir0/Automatic-Guitar-Tuning-Stand"><b>Auto-Tuning Guitar Robot</b></a></td>
      <td>Standalone Arduino stand that tunes a guitar by itself (Gettysburg Digital Technology Summer Fellowship 2025, demo video in the repo). Real-time FFT pitch detection reads several strings from one strum, and PID-controlled motors turn the pegs; I traced battery-mode failures to a 2.5% clock drift and corrected for it at runtime.</td>
      <td>C++ • Arduino • FFT • PID • Embedded</td>
    </tr>
    <tr>
      <td><a href="https://cs.gettysburg.edu/~tneller/archive/cs371/picarx/25sp/1/"><b>AI Line-Tracking Robot</b></a></td>
      <td>Five-student course project (Spring 2025) that calibrated a SunFounder PiCar-X for camera-based navigation. It covered line-sensor steering calibration, camera pan/tilt/roll calibration with OpenCV chessboard and Hough-line horizon detection, and Lucas–Kanade optical flow for staying on course. I worked on the optical-flow code and the pan/tilt calibration.</td>
      <td>Python • OpenCV • Raspberry Pi</td>
    </tr>
  </tbody>
</table>

<p>
  Also: <a href="https://github.com/TahaSabir0/Best-ClaudeCode-statusline">Best-ClaudeCode-statusline</a>, an open-source status line for Claude Code (19★, 14 forks, published on npm).
  Industry: Machine Learning Engineering Intern at <b>Odysser</b> (Apr–Jun 2026), where I built a streaming video frame decoder and a pipeline that scores monocular depth models on accuracy, temporal stability and latency for 3D video effects.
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

<h3>Where to find me</h3>
<p>
  <a href="https://tahasabir0.github.io" target="_blank">
    <img alt="Website" src="https://img.shields.io/badge/website-1f6feb?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
  <a href="https://huggingface.co/TahaSabir0" target="_blank">
    <img alt="Hugging Face" src="https://img.shields.io/badge/hugging%20face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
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
