---
layout: about
title: Home
permalink: /
---

<style>
.post .post-header { margin-bottom:1.15rem; }
.post article .lab-home-intro { margin-bottom:.55rem; }
.lab-home-links { display:flex; flex-wrap:wrap; gap:0 .85rem; margin:.15rem 0 .65rem; }
.lab-home-links a { display:inline-flex; align-items:center; min-height:44px; font-weight:600; }
.lab-home-links a, .lab-home-section a { text-decoration:underline; text-underline-offset:.16em; }
.lab-home-links a:focus-visible, .lab-home-section a:focus-visible { outline:2px solid currentColor; outline-offset:.18rem; }
.lab-home-section { --home-accent:#500000; --home-call:#faf6f5; }
html[data-theme="dark"] .lab-home-section { --home-accent:#efb6c0; --home-call:#292123; }
.lab-home-section a { color:var(--home-accent); }
.lab-home-news-item { padding:.65rem 0; border-bottom:1px solid var(--global-divider-color); }
.lab-home-news-item time, .lab-home-news-item .lab-home-kicker { font-size:.9rem; }
.lab-home-section .lab-home-news-item h3 { margin:.14rem 0 .22rem; font-size:1.08rem; }
.lab-home-section .lab-home-news-item p { margin:0 0 .3rem; }
.lab-home-section .lab-home-news-item ul { margin:.2rem 0 .2rem; }
.lab-home-call { border-left:3px solid var(--home-accent); padding:.65rem .8rem; margin:.45rem 0; background:var(--home-call); }
.lab-home-section .lab-home-papers { margin:0; padding-left:1.25em; }
.lab-home-papers li { margin:.36rem 0; }
.lab-home-papers li[id], .lab-home-news-item [id] { scroll-margin-top:5rem; }
</style>

<p class="lab-home-intro">MC²=E is a computational materials research group led by <strong>Karim Ahmed</strong> in Texas A&amp;M’s Department of Nuclear Engineering. We connect microstructure to material performance with multiscale models, test predictions against experiments, and use machine learning and reduced-order models to make them faster.</p>

<nav class="lab-home-links" aria-label="Lab quick links">
  <a href="{{ '/about/' | relative_url }}">Research</a>
  <a href="{{ '/publications/' | relative_url }}">Publications</a>
  <a href="mailto:{{ site.data.socials.email | encode_email }}">Contact</a>
</nav>

<figure class="lab-figure" style="width: 75%; margin-left: auto; margin-right: auto;">
  <a href="{{ '/assets/img/research_workflow_2026.png' | relative_url }}" target="_blank" rel="noopener" aria-label="Open the research workflow image at full size in a new tab">
    <img src="{{ '/assets/img/research_workflow_2026.png' | relative_url }}" alt="Three connected stages: multiscale physics, experimentally informed and validated models, and AI/ML reduced-order models. A fuel rod and turbine blade illustrate component applications; active learning feeds predictions back into models and experiments." width="1672" height="941" style="display: block; width: 100%; height: auto; border-radius: 9px;" fetchpriority="high">
  </a>
  <figcaption>Our research approach. <a href="{{ '/assets/img/research_workflow_2026.png' | relative_url }}" target="_blank" rel="noopener">View the full-size image (opens a new tab)</a>.</figcaption>
</figure>

<section class="lab-home-section" aria-labelledby="updates-heading">
  <h2 id="updates-heading">Lab news</h2>

  <article class="lab-home-news-item">
    <time datetime="2026-11-18">November 18, 2026</time>
    <h3 id="ans-winter-2026">MC²=E at ANS Winter 2026</h3>
    <p>We presented two talks at the ANS Winter Conference &amp; Expo in Phoenix:</p>
    <ul>
      <li><a href="https://www.ans.org/meetings/wc2026/session/view-4069/">Phase-Field Modeling of Molten Salt Corrosion and Void Formation in 316 Stainless Steel</a>. <a href="{{ '/research/projects/molten-salt-corrosion/' | relative_url }}">Related corrosion research</a></li>
      <li><a href="https://www.ans.org/meetings/wc2026/session/view-4053/">Multiscale Modeling of High Burnup UO₂</a>. <a href="{{ '/research/projects/#uo2-fuel-performance' | relative_url }}">Related fuel-performance research</a></li>
    </ul>
    <p><a href="https://www.ans.org/pubs/transactions/volume-135/">Published conference summaries in <em>ANS Transactions</em>, vol. 135</a>: molten-salt corrosion (pp. 458–461) and high-burnup UO₂ modeling (p. 465).</p>
  </article>

  <article class="lab-home-news-item lab-home-call">
    <p class="lab-home-kicker"><strong>Call for papers</strong> · Deadline <time datetime="2027-01-31">January 31, 2027</time></p>
    <h3>Predictive Theory and Multiscale Modeling for Advanced Nuclear Fuels</h3>
    <p>Karim Ahmed is co-editing this collection in <em>Journal of Materials Science: Materials Theory</em> with Mohammed Abdoelatef, Sudipta Biswas and Wen Jiang. <a href="https://link.springer.com/collections/jidbjaaddc">Collection and submission instructions</a></p>
  </article>

  <article class="lab-home-news-item">
    <p class="lab-home-kicker"><strong>New funding</strong> · <time datetime="2026-10-30">October 30, 2026</time></p>
    <h3 id="hornig-tb2-msr">MC²=E joins ARPA-E HORNIG project on molten-salt fuels</h3>
    <p>MC²=E is collaborating with Lin Shao’s team on the Thorium-Based Transuranic Burner Molten Salt Fuel Systems (TB²-MSR) project. ARPA-E announced $5.4 million in funding to the Texas A&amp;M Engineering Experiment Station (TEES) for the project, which also includes Savannah River National Laboratory and Natura Resources.</p>
    <p>Our lab will develop and verify CALPHAD thermodynamic models for fluoride salts and develop predictive corrosion models that account for salt chemistry, material microstructure, stress, irradiation, and interfacial electrochemistry.</p>
    <p><a href="https://stories.tamu.edu/news/2026/10/30/texas-am-awarded-5-4-million-to-explore-turning-nuclear-waste-into-fuel/">Texas A&amp;M announcement</a> · <a href="https://arpa-e.energy.gov/sites/default/files/2026-10/HORNIG_Project_Descriptions_FINAL.pdf">ARPA-E project descriptions (PDF)</a></p>
  </article>

  <article class="lab-home-news-item">
    <p class="lab-home-kicker"><strong>Funding</strong> · <time datetime="2026-04-10">April 10, 2026</time></p>
    <h3 id="neup-phase-ii">DOE NEUP Phase II: High-burnup fuel performance</h3>
    <p>The U.S. Department of Energy awarded Texas A&amp;M University $523,793 for a Nuclear Energy University Program Phase II continuation led by Karim Ahmed. We will combine experiments and multiscale modeling to study how chromium-doped UO₂ fuel behaves at high burnup during normal operation and transients, with a focus on creep, fission gas release, heat conduction, and fracture.</p>
    <p><a href="{{ '/research/projects/#uo2-fuel-performance' | relative_url }}">Explore the high-burnup UO₂ project</a> · <a href="https://neup.inl.gov/rd/continuation/projects/">DOE NEUP award listing</a></p>
  </article>
</section>

<section class="lab-home-section" aria-labelledby="home-publications-heading">
  <h2 id="home-publications-heading">Publication highlights</h2>
  <ul class="lab-home-papers">
    <li id="316h-bending-corrosion"><a href="{{ '/publications/#stress-corrosion-316h' | relative_url }}">How tensile stress affects corrosion in 316H stainless steel</a></li>
    <li id="uo2-diffusion-and-creep"><a href="{{ '/publications/#uo2-defect-survival' | relative_url }}">How radiation damage affects diffusion and creep in UO₂</a> · <a href="{{ '/research/projects/#uo2-fuel-performance' | relative_url }}">Related UO₂ project</a></li>
    <li id="multiscale-uo2-fracture"><a href="https://doi.org/10.1016/j.anucene.2026.112646">How pores affect fracture in UO₂</a> · <a href="{{ '/research/projects/#uo2-fuel-performance' | relative_url }}">Related UO₂ project</a></li>
    <li id="fe-cr-segregation"><a href="{{ '/publications/#fe-cr-segregation' | relative_url }}">Why chromium enriches or depletes at grain boundaries</a> · <a href="{{ '/research/projects/irradiation-induced-segregation/' | relative_url }}">Related segregation project</a></li>
    <li><a href="{{ '/publications/#uzr-processing' | relative_url }}">How processing shapes U–Zr fuel microstructure</a></li>
    <li><a href="{{ '/publications/#thermal-conductivity-models' | relative_url }}">From experiments to fast thermal-conductivity models</a></li>
  </ul>
</section>

<section class="lab-home-section" aria-labelledby="home-teaching-heading">
  <h2 id="home-teaching-heading">Teaching</h2>
  <p><a href="{{ '/teaching/nuen465/' | relative_url }}">NUEN 465: Nuclear Materials Engineering and Module 1</a></p>
</section>

<section class="lab-support" aria-labelledby="support-heading">
  <h2 id="support-heading">Research support</h2>
<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 20px; margin: 2rem 0;">
  <img src="{{ '/assets/img/nrc-logo.png' | relative_url }}" alt="U.S. Nuclear Regulatory Commission" style="max-height: 150px; max-width: 100%; width: auto; height: auto;">
  <img src="{{ '/assets/img/NEUP.jpg' | relative_url }}" alt="Nuclear Energy University Program" style="max-height: 150px; max-width: 100%; width: auto; height: auto;">
</div>
<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 20px; margin: 0 0 2rem;">
  <a href="https://www.energy.gov/" aria-label="U.S. Department of Energy" style="display: inline-flex; align-items: center; justify-content: center; box-sizing: border-box; width: 310px; max-width: 100%; padding: 18px; background: #fff; border-radius: 4px;">
    <img src="{{ '/assets/img/doe-logo.png' | relative_url }}" alt="U.S. Department of Energy" width="1350" height="387" style="display: block; width: 100%; height: auto;" loading="lazy">
  </a>
  <a href="https://arpa-e.energy.gov/" style="display: inline-flex; align-items: center; justify-content: center; box-sizing: border-box; width: 240px; max-width: 100%; padding: 18px; background: #fff; border-radius: 4px;">
    <img src="{{ '/assets/img/arpa-e-logo.svg' | relative_url }}" alt="Advanced Research Projects Agency–Energy (ARPA-E)" width="282" height="58" style="display: block; width: 100%; height: auto;" loading="lazy">
  </a>
  <a href="https://nsuf.inl.gov/" aria-label="Nuclear Science User Facilities" style="display: inline-flex; align-items: center; justify-content: center; box-sizing: border-box; width: 230px; max-width: 100%; padding: 15px; background: #fff; border-radius: 4px;">
    <img src="{{ '/assets/img/nsuf-logo.png' | relative_url }}" alt="NSUF — Nuclear Science User Facilities" width="1235" height="617" style="display: block; width: 100%; height: auto;" loading="lazy">
  </a>
</div>
</section>
