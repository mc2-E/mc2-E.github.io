---
layout: page
permalink: /about/
nav: true
title: Research
nav_order: 1
---

<style>
.lab-research { --research-accent:#500000; --research-wash:#faf6f5; --research-line:#e6d9d8; }
html[data-theme="dark"] .lab-research { --research-accent:#efb6c0; --research-wash:#242021; --research-line:#5b4045; }
.lab-research .research-intro { margin:0 0 .7rem; font-size:1.15rem; line-height:1.45; }
.lab-research .research-actions { display:flex; flex-wrap:wrap; align-items:center; gap:.4rem 1rem; margin:0 0 1.45rem; }
.lab-research .research-action { display:inline-block; border:1px solid var(--research-line); border-radius:.35rem; padding:.3rem .65rem; background:var(--research-wash); }
.lab-research a { color:var(--research-accent); text-underline-offset:.16em; }
.lab-research a:focus-visible { outline:2px solid var(--research-accent); outline-offset:.2em; }
.lab-research .research-block { scroll-margin-top:5rem; margin:0 0 1.65rem; }
.lab-research .research-block h2 { margin:0 0 .55rem; font-size:1.35rem; line-height:1.2; }
.lab-research .research-grid { list-style:none; margin:0 0 .6rem; padding:0; display:grid; gap:.65rem; grid-template-columns:repeat(2,minmax(0,1fr)); }
.lab-research .research-card { min-width:0; background:var(--research-wash); border:1px solid var(--research-line); border-top:2px solid var(--research-accent); border-radius:.45rem; padding:.65rem .8rem; }
.lab-research .research-card h3,.lab-research .research-methods h3 { margin:0 0 .26rem; font-size:1.02rem; line-height:1.3; font-weight:700; }
.lab-research .research-card p { margin:0; line-height:1.45; }
.lab-research .research-all { margin:0; }
.lab-research .research-methods { padding-top:1rem; border-top:1px solid var(--research-line); }
.lab-research .research-triso { grid-column:1/-1; display:grid; grid-template-columns:minmax(0,1.7fr) minmax(0,1fr); gap:1rem; align-items:center; padding:.75rem .8rem; background:var(--research-wash); border:1px solid var(--research-line); border-radius:.45rem; }
.lab-research .research-triso p { margin:0 0 .45rem; }
.lab-research .research-triso p:last-child { margin-bottom:0; }
.lab-research .research-triso figure { margin:0; min-width:0; }
.lab-research .research-triso img { display:block; width:100%; max-width:15rem; height:auto; margin:0 auto; border-radius:.3rem; }
.lab-research .research-triso figcaption { margin:.25rem 0 0; text-align:center; font-size:.76rem; }
.lab-research .research-methods > p { margin:0 0 .8rem; }
@media (max-width:640px) {
  .lab-research .research-grid, .lab-research .research-triso { grid-template-columns:minmax(0,1fr); }
  .lab-research .research-intro { font-size:1.04rem; }
  .lab-research .research-actions { margin-bottom:1.1rem; }
}
</style>

<div class="lab-research">
  <p class="research-intro">We study how heat, stress, chemistry, and irradiation change energy materials from the microstructure to the component.</p>
  <div class="research-actions">
    <a class="research-action" href="#projects">Explore projects ↓</a>
    <a href="{{ '/publications/' | relative_url }}">View publications →</a>
  </div>

  <section class="research-block" id="projects" aria-labelledby="research-projects-heading">
    <h2 id="research-projects-heading">Research projects</h2>
    <ul class="research-grid">
      <li class="research-card" id="fuel-performance-of-high-burnup-uo">
        <h3><a href="{{ '/research/projects/#uo2-fuel-performance' | relative_url }}">High-burnup UO₂ fuel performance</a></h3>
        <p>How do irradiation defects and microstructure influence creep, fission gas release, and fracture in fuel pellets?</p>
      </li>
      <li class="research-card" id="uo2-multiscale-fracture">
        <h3><a href="{{ '/research/projects/#uo2-multiscale-fracture' | relative_url }}">Multiscale fracture of porous UO₂</a></h3>
        <p>How do pores affect where cracks form and how much stress the fuel can withstand? We use atomistic simulations to inform a phase-field fracture model at the microstructure scale.</p>
      </li>
      <li class="research-card" id="molten-salt-corrosion">
        <h3><a href="{{ '/research/projects/molten-salt-corrosion/' | relative_url }}">Molten-salt corrosion</a></h3>
        <p>How do stress, alloy transport, and salt chemistry affect corrosion in structural alloys?</p>
      </li>
      <li class="research-card" id="irradiation-induced-segregation-in-alloys">
        <h3><a href="{{ '/research/projects/irradiation-induced-segregation/' | relative_url }}">Irradiation-induced segregation</a></h3>
        <p>When does irradiation enrich or deplete chromium at grain boundaries in Fe–Cr and Ni–Cr alloys?</p>
      </li>
      <li class="research-card" id="uzr-metallic-fuel">
        <h3><a href="{{ '/research/projects/#uzr-processing' | relative_url }}">U–Zr metallic fuels</a></h3>
        <p>How do casting, extrusion, and heat treatment change the phases and microstructure of U–10Zr?</p>
      </li>
    <li class="research-card research-triso" id="triso-fuel-performance">
      <div>
        <h3><a href="{{ '/research/projects/#triso-fuel-performance' | relative_url }}">TRISO fuel performance modeling</a></h3>
        <p>How do porosity and pore shape of the carbon buffer affect the mechanical integrity of a coated fuel particle? We use MOOSE to link particle-scale thermomechanics with mesoscale phase-field fracture and estimate buffer stiffness and strength.</p>
        <p><a href="https://doi.org/10.3390/en19010056">Read Merve Gencturk and Karim Ahmed’s paper in <em>Energies</em> →</a></p>
      </div>
      <figure>
        <img src="{{ '/assets/img/triso-particle-gencturk-ahmed.jpg' | relative_url }}" loading="lazy" width="550" height="201" alt="TRISO particle cross-section showing the fuel kernel, porous carbon buffer, inner pyrolytic carbon, silicon carbide, and outer pyrolytic carbon.">
        <figcaption>TRISO particle layers. <a href="https://doi.org/10.3390/en19010056">Gencturk and Ahmed, Fig. 1</a> (<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>).</figcaption>
      </figure>
    </li>
    </ul>
    <p class="research-all"><a href="{{ '/research/projects/' | relative_url }}">All project resources →</a></p>
  </section>

  <section class="research-block research-methods" id="how-we-work" aria-labelledby="research-methods-heading">
    <h2 id="research-methods-heading">How we work</h2>
    <p>We connect atomistic, phase-field, and finite-element models across scales. We compare model predictions with experimental evidence and develop reduced-order and machine-learning models for faster predictions, with attention to uncertainty.</p>
    <p>We also apply these methods to fusion and battery materials.</p>
    <p><a href="{{ '/assets/img/group_focus.jpg' | relative_url }}">View the detailed research framework →</a></p>
  </section>
</div>
