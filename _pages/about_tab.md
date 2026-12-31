---
layout: single
permalink: /
title: ""
author_profile: true
classes: wide
custom_css: about_tab.css
---

<style>
body, body h1, body h2, body h3, body p, body li, body a, body span:not([class*="fa"]) {
  font-family: Optima, Candara, "Segoe UI", sans-serif !important;
}
ul.tech-text li span.view-projects { display: block !important; width: fit-content; margin: 0 0 10px !important; }
ul.tech-text li br { display: none; }
ul.tech-text li { margin: 0 0 10px !important; }

/* Intro box: same look as .view-projects */
.tech-wrapper .tech-hero {
  padding: 28px 32px;
  border-radius: 12px;
  background: rgba(0, 120, 255, 0.35);
  border: 1px solid #4da6ff66;
  -webkit-backdrop-filter: blur(10px);
  backdrop-filter: blur(10px);
  box-shadow: inset 0 0 14px #009dff55, 0 0 12px #007bff55;
}
.tech-wrapper .tech-hero h1, .tech-wrapper .tech-hero p { color: #222; text-shadow: none; }
.tech-wrapper .tech-hero h1 { margin-top: 0; }
@media (prefers-color-scheme: dark) {
  .tech-wrapper .tech-hero h1, .tech-wrapper .tech-hero p { color: #e6e6e6; }
}

/* Teaching Assistantships list */
ul.ta-list { list-style: square; padding-left: 1.2em; }
ul.ta-list li { margin-bottom: 14px; }
ul.ta-list p { margin: 4px 0 0; text-align: justify; }
</style>

<div class="tech-bg"></div>
<div class="circuit-lines"></div>

<div class="tech-wrapper">

<div class="tech-hero">
  <h1 class="tech-title">Hi, I'm <strong>Amol</strong></h1>

  <p>
    I’m currently a final-year Dual Degree student (B.Tech + M.Tech, 2022–2027) in Electrical Engineering at <strong>IIT Bombay</strong>, where I’m designing a RISC-V SoC for tapeout in TSMC 65nm. After graduating, I’ll be joining <strong>Qualcomm</strong> as a Hardware Engineer.
  </p>

  <p>
    I have a background in computer architecture, VLSI design, and embedded systems, with work spanning FPGA-based ADAS acceleration, out-of-order superscalar processors, GPU architecture, and quantum computing, including an award in the IBM Quantum Challenge. My Dual Degree Project is with <strong>Prof. Laxmeesha Somappa</strong>, and I’ve been a Teaching Assistant for EE 709 (Testing and Verification of VLSI Circuits).
  </p>

  <p>
    Away from chips, I like building things with my hands, from RC planes to XLR8, a robot made to get through complex paths in minimum time. I also enjoy following finance, quantitative analysis, and financial markets.
  </p>
</div>

<h2 class="tech-heading">🧠 What I Work On</h2>
<ul class="tech-text">
  <li><span class="view-projects">ASIC Design</span><br>RISC-V SoC design and tapeout in TSMC 65nm</li>
  <li><span class="view-projects">Computer Architecture</span><br>Out-of-order superscalar processors, GPU architecture</li>
  <li><span class="view-projects">FPGA Acceleration</span><br>Hardware for ADAS workloads</li>
  <li><span class="view-projects">Quantum Computing</span><br>Quantum algorithms, award in the IBM Quantum Challenge</li>
</ul>

<section class="tech-section">
  <h2 class="tech-heading">🔬 Current Focus</h2>
  <p class="tech-text">
    For my Dual Degree Project under <strong>Prof. Laxmeesha Somappa</strong>, I’m designing and implementing a RISC-V SoC, culminating in a <strong>1mm × 2mm ASIC tapeout in TSMC 65nm</strong> technology.
  </p>
</section>

<section class="tech-section">
  <h2 class="tech-heading">Teaching Assistantships</h2>
  <ul class="ta-list">
    <li><strong>EE 789: Algorithmic Design for Digital System</strong>
      <p>Spring 2027, <a href="https://www.ee.iitb.ac.in/people/faculty/madhav-p-desai/">Prof. Madhav Desai</a></p></li>
    <li><strong>SOM 405: Public Speaking and Storytelling for Executives</strong>
      <p>Spring 2027, Prof. M. R. Das</p></li>
    <li><strong>EE 709: Testing and Verification of VLSI Circuits</strong>
      <p>Autumn 2026, <a href="https://www.ee.iitb.ac.in/people/faculty/madhav-p-desai/">Prof. Madhav Desai</a></p>
      <p>Collaborated with the professor in creating installation guides and evaluating the answer sheets of 200+ students.</p></li>
  </ul>
</section>

</div>