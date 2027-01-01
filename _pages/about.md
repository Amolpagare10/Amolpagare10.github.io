---
layout: single
permalink: /about/
title: ""
author_profile: true
classes: wide
custom_css: about.css
---

<style>
body, body h1, body h2, body h3, body p, body li, body a, body span:not([class*="fa"]) {
  font-family: Optima, Candara, "Segoe UI", sans-serif !important;
}
ul.tech-text li span.view-projects { display: block !important; width: fit-content; margin: 0 0 10px !important; }
ul.tech-text li br { display: none; }
ul.tech-text li { margin: 0 0 10px !important; }

/* Intro: plain text, no box (overrides about_tab.css) */
.tech-wrapper .tech-hero {
  padding: 0;
  background: none;
  border: 0;
  box-shadow: none;
  -webkit-backdrop-filter: none;
  backdrop-filter: none;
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
    I’m a final-year Dual Degree student (B.Tech + M.Tech, 2022–2027) in Electrical Engineering at <strong>IIT Bombay</strong>. I’m passionate about computer architecture, VLSI design, and building systems at the intersection of hardware and software. I’ll be joining <strong>Qualcomm</strong> as a Hardware Engineer.
  </p>

  <p>
    I’m currently pursuing my Dual Degree Project under <strong>Prof. Laxmeesha Somappa</strong>, focusing on the design and implementation of a RISC-V SoC, and have taped out a 1mm × 2mm ASIC in TSMC 65nm technology. My work also spans FPGA-based acceleration, out-of-order superscalar processors, GPU architecture, and quantum computing, where I received an award in the <strong><a href="https://www.credly.com/badges/e92d2ee3-876c-4d97-8965-81d286229978/linked_in_profile">IBM Quantum Challenge 2024</a></strong>.
  </p>

  <p>
    Beyond computing, I enjoy following finance, quantitative analysis, and financial markets.
  </p>
</div>

<h2 class="tech-heading">What I Work On</h2>
<ul class="tech-text">
  <li><span class="view-projects">ASIC Design</span><br>RISC-V SoC design and tapeout in TSMC 65nm</li>
  <li><span class="view-projects">Computer Architecture</span><br>Out-of-order superscalar processors, GPU architecture</li>
  <li><span class="view-projects">FPGA Acceleration</span><br>Hardware for ADAS workloads</li>
  <li><span class="view-projects">Quantum Computing</span><br>Quantum algorithms, award in the IBM Quantum Challenge</li>
</ul>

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