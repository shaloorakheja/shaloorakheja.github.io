---
layout: page
title: Teaching
permalink: /teaching/
---

<style>
.post-content h3 {
  color: #E84A27;
}

.lab-course-feature {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 300px);
  align-items: start;
  gap: 28px;
  margin: 0 0 2rem;
}

.post-content .lab-course-figure {
  width: 100%;
  max-width: 300px;
  margin: 0;
  justify-self: end;
}

.post-content .lab-course-figure img {
  display: block;
  width: 100%;
  max-width: 300px;
  height: auto;
  margin: 0;
}

.post-content .lab-course-figure figcaption {
  color: #536478;
  font-size: 0.8rem;
  line-height: 1.4;
  margin: 8px 0 0;
  text-align: left;
}

@media screen and (max-width: 700px) {
  .lab-course-feature {
    grid-template-columns: minmax(0, 1fr);
    gap: 16px;
  }

  .post-content .lab-course-figure {
    justify-self: start;
  }
}
</style>

## Teaching Philosophy

I believe that engineering education should cultivate
intellectual curiosity, physical intuition, independent
judgment, and the confidence to solve unfamiliar problems.

My teaching connects rigorous mathematical and physical
foundations to practical engineering challenges. I emphasize
not only how models are constructed and used, but also why
they work, what assumptions they embody, and where their
limitations lie.

Through analytical derivations, computational exercises,
interactive discussions, and open-ended projects, I encourage
students to become independent thinkers who can move
comfortably between fundamental science and engineering
practice. I view modern computational and AI tools as
complements to, rather than substitutes for, deep conceptual
understanding.

## Courses at the University of Illinois Urbana-Champaign

### ECE 441 — Physics and Modeling of Semiconductor Devices

<div class="lab-course-feature">
  <div class="lab-course-copy">
    <p><em>Advanced undergraduate course · Course director</em></p>
    <p>Connects semiconductor physics to the operating principles and mathematical models of electronic devices, with an emphasis on physical intuition and predictive modeling.</p>
    <p>Topics include carrier statistics and transport, semiconductor junctions, MOS electrostatics, transistor operation, high-injection effects, short-channel behavior, and quasi-ballistic transport.</p>
    <p>Analytical modeling is complemented by computational problem-solving using MATLAB and Python.</p>
    <p><a href="https://courses.illinois.edu/schedule/terms/ECE/441/">Course information</a></p>
  </div>
  <figure class="lab-course-figure">
    <a href="{{ '/assets/teaching-figures/ece441.webp' | relative_url }}" target="_blank" rel="noopener">
      <img src="{{ '/assets/teaching-figures/ece441.webp' | relative_url }}" alt="ECE 441: p–n junction, bipolar transistor, MOSFET, and voltage-controlled carrier injection over a barrier." width="300" height="300" loading="lazy" decoding="async">
    </a>
    <figcaption>For ideal thermally activated transport near 300 K, a 60 mV decrease in barrier potential increases current by approximately a factor of ten.</figcaption>
  </figure>
</div>

### ECE 535 — Theory of Semiconductors and Semiconductor Devices

<div class="lab-course-feature">
  <div class="lab-course-copy">
    <p><em>Graduate course · Course director</em></p>
    <p>Develops the theoretical foundations of electronic transport and semiconductor device physics, connecting quantum mechanics and condensed matter physics to nanoscale electronic phenomena.</p>
    <p>Topics include electronic structure, carrier statistics, scattering theory, Fermi's golden rule, Boltzmann and Landauer transport, phonon and heat transport, and ballistic device operation.</p>
    <p>Computational assignments translate fundamental physical principles into quantitative transport models.</p>
    <p><a href="https://ece.illinois.edu/academics/courses/ECE535">Course information</a></p>
  </div>
  <figure class="lab-course-figure">
    <a href="{{ '/assets/teaching-figures/ece535.webp' | relative_url }}" target="_blank" rel="noopener">
      <img src="{{ '/assets/teaching-figures/ece535.webp' | relative_url }}" alt="ECE 535: phonon emission and absorption, the Boltzmann transport equation, high-field GaAs transport, and ballistic transport." width="300" height="300" loading="lazy" decoding="async">
    </a>
    <figcaption>Conceptual illustrations of carrier scattering, GaAs high-field transport, and the ballistic limit. The velocity–field curve is schematic.</figcaption>
  </figure>
</div>

### ECE 498 — Modeling and Simulation of RF Devices

<div class="lab-course-feature">
  <div class="lab-course-copy">
    <p><em>Project-based course · First offered in Spring 2026</em></p>
    <p>Bridges semiconductor device physics, physics-based compact modeling, and radio-frequency circuit design through integrated simulation projects.</p>
    <p>Students investigate high-electron-mobility transistors (HEMTs) using device-level TCAD, Verilog-A compact modeling, DC and RF characterization, electrothermal analysis, and circuit-level simulations.</p>
    <p>The course introduces industry-standard tools including Synopsys Sentaurus TCAD and Keysight ADS, while emphasizing model calibration, technical communication, and independent troubleshooting.</p>
    <p><a href="https://courses.illinois.edu/schedule/2026/spring/ECE/498">Course information — Spring 2026</a></p>
  </div>
  <figure class="lab-course-figure">
    <a href="{{ '/assets/teaching-figures/ece498.webp' | relative_url }}" target="_blank" rel="noopener">
      <img src="{{ '/assets/teaching-figures/ece498.webp' | relative_url }}" alt="ECE 498: AlGaN/GaN HEMT, a compact-model code excerpt, transistor symbol, and illustrative RF Smith chart." width="300" height="300" loading="lazy" decoding="async">
    </a>
    <figcaption>Device-to-circuit modeling workflow. The code excerpt and RF response are illustrative.</figcaption>
  </figure>
</div>

### Other Courses

- **[ECE 340 — Semiconductor Devices](https://courses.illinois.edu/schedule/terms/ECE/340/):**
  Fundamentals of semiconductor materials, carrier transport,
  junctions, and transistors.

- **[ECE 298 — The Semiconductor Chips Revolution](https://courses.illinois.edu/schedule/2023/fall/ECE/298):**
  An introduction to semiconductor chip technologies and
  their role in modern society.

---

## Computational Education and Open Resources

Computational modeling is central to my approach to
engineering education. I encourage students to implement
physical models, visualize their predictions, examine
limiting cases, and critically assess the relationship
between model assumptions and physical behavior.

The computational approaches used across my courses include:

- Scientific programming in MATLAB and Python
- Numerical modeling of semiconductor transport and devices
- Physics-based compact modeling
- Device-level and circuit-level simulation

### Open Simulation Resources

Selected publicly available simulation tools developed
with collaborators and hosted on nanoHUB:

- [MVS Nanotransistor Model](https://doi.org/10.4231/D3416T10C)
- [MVS III-V HEMT Model](https://doi.org/10.4231/D37S7HT39)
- [MVS Nanotransistor Model — Silicon](https://doi.org/10.4231/D3QZ22J40)

---

## Research Mentorship

I view research mentorship as an extension of classroom
education. Through open-ended research projects,
undergraduate and graduate students develop the ability
to formulate scientific questions, construct physical
models, interpret results, and communicate their findings.

Our research environment emphasizes intellectual
independence, mathematical rigor, collaboration, and
iterative feedback. Graduate students also have
opportunities to develop their skills as research mentors.

[Learn more about our group and research opportunities]({{ '/people/' | relative_url }})

---

## Previous Teaching at New York University

- **EL-GY 6523 — Nanoelectronic Devices:**
  Graduate-level study of quantum mechanics, nanoscale
  electronic phenomena, and computational device modeling.

- **EE-UY 4423 — Nanoelectronic Devices and Circuits:**
  Undergraduate exploration of nanoscale electronics,
  physical limits of computing, and emerging device concepts.

- **EL-GY 6473 — Introduction to VLSI:**
  Graduate-level study of integrated circuit design,
  performance, power, and design trade-offs.

---

[University Faculty Profile](https://ece.illinois.edu/about/directory/faculty/rakheja) |
[Contact Prof. Rakheja](mailto:rakheja@illinois.edu)
