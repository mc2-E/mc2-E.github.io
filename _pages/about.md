---
layout: page
permalink: /about/
nav: true
title: Research
nav_order: 1
---

<style>
.lab-research{--accent:#651b2a;--wash:#f5f0eb;--border:#d9ccc4}
[data-theme="dark"] .lab-research{--accent:#f0a9b9;--wash:#272125;--border:#57424a}
.lab-research .research-lede{font-size:1.1rem;max-width:46rem;margin:0 0 1.55rem}
.lab-research h2{font-family:Georgia,serif;font-weight:500;margin:0 0 .85rem}
.lab-research .project-list{list-style:none;margin:0;padding:0;border-top:1px solid var(--border)}
.lab-research .project-list li{border-bottom:1px solid var(--border);scroll-margin-top:6rem}
.lab-research .project-link{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.55fr) 1.3rem;align-items:center;gap:1.25rem;min-height:4.6rem;padding:.72rem .55rem;text-decoration:none;color:var(--global-text-color)}
.lab-research .project-link:hover{background:var(--wash);text-decoration:none}
.lab-research .project-link:hover h3{text-decoration:underline}
.lab-research .project-link h3{color:var(--accent);font-size:1.06rem;font-weight:700;margin:0}
.lab-research .project-link p{margin:0;font-size:.95rem;line-height:1.45}
.lab-research .project-link span{color:var(--accent);justify-self:end}
.lab-research .project-footer{display:flex;flex-wrap:wrap;gap:.55rem 1.4rem;margin:1rem 0 2rem}
.lab-research a:not(.project-link){color:var(--accent);text-decoration:underline;text-underline-offset:.2em}
.lab-research a:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
.lab-research .methods{padding:1.5rem;background:var(--wash);border:1px solid var(--border)}
.lab-research .method-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:1.2rem;margin:1rem 0}
.lab-research .method-grid section{border-left:2px solid var(--border);padding-left:.75rem}
.lab-research .method-grid h3{font-size:1rem;font-weight:700;margin:0 0 .27rem}
.lab-research .method-grid p{font-size:.9rem;margin:0}
@media(max-width:640px){.lab-research .project-link{grid-template-columns:minmax(0,1fr) 1rem;gap:.35rem .8rem}.lab-research .project-link p{grid-column:1;grid-row:2}.lab-research .project-link span{grid-column:2;grid-row:1 / span 2}.lab-research .method-grid{grid-template-columns:1fr}}
</style>

<div class="lab-research">
<p class="research-lede">We study how heat, stress, chemistry, and irradiation change materials, from defects and grain boundaries to fuel pellets and structural alloys.</p>
<section class="projects" id="projects" aria-labelledby="projects-title">
<h2 id="projects-title">Research projects</h2><ul class="project-list"><li id="fuel-performance-of-high-burnup-uo"><a class="project-link" href="{{ '/research/projects/#uo2-fuel-performance' | relative_url }}" aria-labelledby="fuel-performance-of-high-burnup-uo-name"><h3 id="fuel-performance-of-high-burnup-uo-name">High-burnup UO₂ fuel performance</h3><p>How do irradiation defects, fission gas, and porosity affect creep, gas release, and pellet fracture?</p><span aria-hidden="true">→</span></a></li>
<li id="triso-fuel-performance"><a class="project-link" href="{{ '/research/projects/#triso-fuel-performance' | relative_url }}" aria-labelledby="triso-fuel-performance-name"><h3 id="triso-fuel-performance-name">TRISO fuel performance</h3><p>How do pore shape and porosity in the carbon buffer affect a coated fuel particle’s mechanical integrity?</p><span aria-hidden="true">→</span></a></li>
<li id="uzr-metallic-fuel"><a class="project-link" href="{{ '/research/projects/#uzr-processing' | relative_url }}" aria-labelledby="uzr-metallic-fuel-name"><h3 id="uzr-metallic-fuel-name">U–Zr metallic fuels</h3><p>How do processing and heat treatment change the microstructure of U–10Zr, and how does microstructure affect thermal conductivity?</p><span aria-hidden="true">→</span></a></li>
<li id="molten-salt-corrosion"><a class="project-link" href="{{ '/research/projects/molten-salt-corrosion/' | relative_url }}" aria-labelledby="molten-salt-corrosion-name"><h3 id="molten-salt-corrosion-name">Molten-salt corrosion</h3><p>How do salt chemistry, alloy microstructure, stress, and irradiation influence selective dissolution?</p><span aria-hidden="true">→</span></a></li>
<li id="irradiation-induced-segregation-in-alloys"><a class="project-link" href="{{ '/research/projects/irradiation-induced-segregation/' | relative_url }}" aria-labelledby="irradiation-induced-segregation-in-alloys-name"><h3 id="irradiation-induced-segregation-in-alloys-name">Irradiation-induced segregation</h3><p>When does irradiation enrich or deplete chromium at grain boundaries in Fe–Cr and Ni–Cr alloys?</p><span aria-hidden="true">→</span></a></li></ul>
<div class="project-footer"><a href="{{ '/research/projects/' | relative_url }}">All project resources</a><a href="{{ '/publications/' | relative_url }}">View publications</a></div>
</section>
<section class="methods" id="how-we-work" aria-labelledby="methods-title">
<h2 id="methods-title">How we work across scales</h2>
<p>The methods depend on the question. Where experiments are available, we compare predictions with measurements and make clear which conditions were tested. These methods also support our work on fusion and battery materials.</p>
<div class="method-grid">
<section><h3>Defects and transport</h3><p>Atomistic simulations and defect kinetics reveal how irradiation affects diffusion and solute redistribution.</p></section>
<section><h3>Microstructure and properties</h3><p>Phase-field models connect evolving grains, pores, and interfaces to properties such as strength and thermal conductivity.</p></section>
<section><h3>Component response</h3><p>Finite-element models predict effects such as fuel deformation and cracking. Reduced-order and machine-learning models help assess more conditions at lower cost.</p></section>
</div>
<a class="method-link" href="{{ '/assets/img/group_focus.jpg' | relative_url }}">View the detailed research framework</a>
</section>
</div>
