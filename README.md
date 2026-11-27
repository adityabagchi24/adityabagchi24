<div align="center">

# Aditya Bagchi

**Computer Science Undergraduate | AI/ML | Software & Systems Engineering**

I build and experiment with software systems spanning deep learning, backend development, and hardware software co-design. I enjoy understanding unfamiliar codebases, solving practical engineering problems, and turning ideas into working implementations.

[![GitHub](https://img.shields.io/badge/GitHub-adityabagchi24-181717?style=for-the-badge&logo=github)](https://github.com/adityabagchi24)
[![Email](https://img.shields.io/badge/Email-Contact%20me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aditya.bagchi006@gmail.com)

**Open to internship opportunities in AI/ML, Software Engineering, and Systems Engineering.**

</div>

---

## About

<table>
  <tr>
    <td align="center" width="32">🎓</td>
    <td>B.Tech in Computer Science and Engineering, <strong>Manipal Institute of Technology</strong> (2025–2029).</td>
  </tr>
  <tr>
    <td align="center" width="32">🧩</td>
    <td>Interested in deep learning, efficient inference, digital design, and computer systems.</td>
  </tr>
  <tr>
    <td align="center" width="32">🌐</td>
    <td><strong>11 merged open-source pull requests</strong> across repositories maintained by Apple, Microsoft, and NVIDIA.</td>
  </tr>
  <tr>
    <td align="center" width="32">🛠️</td>
    <td>Experience building ML pipelines, developing Verilog modules, and contributing to established software projects.</td>
  </tr>
</table>

## Open-source contributions

One of the most valuable parts of my engineering experience has been contributing to real-world codebases: tracing existing behavior, understanding project conventions, making targeted changes, and working through maintainer feedback.

**11 merged pull requests** across Apple, Microsoft, and NVIDIA repositories.

<table>
  <thead>
    <tr>
      <th align="left" width="28%">Repository</th>
      <th align="left">Selected contributions</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top"><a href="https://github.com/apple/container"><strong>apple/container</strong></a></td>
      <td valign="top">
        <ul>
          <li><a href="https://github.com/apple/container/pull/2055">Guest-VM memory defaults</a></li>
          <li><a href="https://github.com/apple/container/pull/1889">Startup logging</a></li>
          <li><a href="https://github.com/apple/container/pull/1790">gRPC Swift transport</a></li>
          <li><a href="https://github.com/apple/container/pull/1741">Relative host-path resolution</a></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td valign="top"><a href="https://github.com/apple/containerization"><strong>apple/containerization</strong></a></td>
      <td valign="top">
        <ul>
          <li><a href="https://github.com/apple/containerization/pull/789">EXT4 unpacker parameter semantics</a></li>
          <li><a href="https://github.com/apple/containerization/pull/778">gRPC Swift transport in VM initialization</a></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td valign="top"><a href="https://github.com/microsoft/intelligent-terminal"><strong>Microsoft Intelligent Terminal</strong></a></td>
      <td valign="top">
        <ul>
          <li><a href="https://github.com/microsoft/intelligent-terminal/pull/503">Agent-pane close hint localization</a></li>
          <li><a href="https://github.com/microsoft/intelligent-terminal/pull/375">WSL agent prompt routing</a></li>
          <li><a href="https://github.com/microsoft/intelligent-terminal/pull/366">Shell profile preservation</a></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td valign="top"><a href="https://github.com/NVIDIA/cuda-quantum"><strong>NVIDIA CUDA-Q</strong></a></td>
      <td valign="top">
        <ul>
          <li><a href="https://github.com/NVIDIA/cuda-quantum/pull/4883">Defensive validation in quantum result decoding</a></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td valign="top"><a href="https://github.com/apple/pkl"><strong>Apple Pkl</strong></a></td>
      <td valign="top">
        <ul>
          <li><a href="https://github.com/apple/pkl/pull/1709">Generic type-argument substitution fix</a></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Featured projects

### 1. [Spiking Neural Network Hardware Accelerator](https://github.com/adityabagchi24/SNN-Hardware-Accelerator)

![Verilog](https://img.shields.io/badge/Verilog-1F6FEB?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![snnTorch](https://img.shields.io/badge/snnTorch-6A5ACD?style=flat-square)
![Icarus Verilog](https://img.shields.io/badge/Icarus%20Verilog-455A64?style=flat-square)
![GTKWave](https://img.shields.io/badge/GTKWave-37474F?style=flat-square)

A Verilog-based inference architecture for binary MNIST classification (0 vs. 1), combining a Python training workflow with a modular RTL implementation.

- Reported **99.48% classification accuracy** (2,104 correct predictions out of 2,115 evaluated images).
- Reduced 28×28 input images to 8×8 using cropping and 3×3 average pooling, producing 64 input features.
- Implemented deterministic spike encoding across 256 timesteps.
- Designed a two-neuron leaky integrate-and-fire inference datapath with signed, quantized 8-bit synaptic weights.
- Developed modular Verilog components for weight memory, synaptic current accumulation, and neuron dynamics.
- Verified RTL behavior using **Icarus Verilog** and **GTKWave**.

### 2. [Semiconductor Manufacturing Failure Prediction](https://github.com/adityabagchi24/SECOM-Dataset-Analysis)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=matplotlib&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

A machine learning pipeline for identifying potential semiconductor manufacturing failures using the highly imbalanced SECOM dataset.

- Achieved **77% failure-detection recall** on a dataset containing 1,567 samples and 104 failures.
- Trained a **5,000-tree class-weighted Random Forest** classifier.
- Applied missing-value filtering, mean imputation, feature scaling, stratified splitting, and F2-score-based threshold optimization.
- Identified Sensor 59 as the leading predictor, with a feature importance score of **0.0806**.
- Built an interactive sensor-drift simulator using `ipywidgets`.

## Technical skills

**Programming:**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-1F6FEB?style=for-the-badge)

**Machine Learning & Data:**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![snnTorch](https://img.shields.io/badge/snnTorch-6A5ACD?style=for-the-badge)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)

**Backend & Development:**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

**Hardware & Verification:**

![RTL design](https://img.shields.io/badge/RTL%20design-455A64?style=for-the-badge)
![Icarus Verilog](https://img.shields.io/badge/Icarus%20Verilog-1F6FEB?style=for-the-badge)
![GTKWave](https://img.shields.io/badge/GTKWave-37474F?style=for-the-badge)