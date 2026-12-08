---
layout: page
title: Research
kicker: Research programme
intro: I use neutral atomic hydrogen, molecular gas, and multiwavelength observations to understand how galaxies exchange matter with their surroundings.
body_class: research-page
permalink: /research/
description: Research by Qingzheng Yu on neutral hydrogen, galaxy interactions, the circumgalactic medium, and AGN.
---

<div class="research-intro">
  <p class="research-question">How does cold gas travel through the environments that shape galaxy evolution?</p>
  <p>My work approaches this question across an unusually broad range of physical scales. I map faint H&nbsp;I around nearby galaxies and groups, resolve cold clouds in the Milky Way halo, and connect those reservoirs to star formation and black-hole activity with CO, optical spectroscopy, and ultraviolet absorption.</p>
</div>

<section class="research-block research-block-featured">
  <div class="research-block-heading">
    <span>01</span>
    <div>
      <p class="eyebrow">Galaxy environments &amp; the CGM</p>
      <h2>Diffuse neutral gas beyond galaxies</h2>
    </div>
  </div>

  <div class="research-sequence" aria-label="HCG 100 from optical light to the published H I map">
    <nav class="research-sequence-steps" aria-label="HCG 100 image sequence">
      <a href="#hcg100-optical"><span>01</span> Optical RGB</a>
      <i aria-hidden="true">→</i>
      <a href="#hcg100-false-colour"><span>02</span> Add faint H&nbsp;I</a>
      <i aria-hidden="true">→</i>
      <a href="#hcg100-published"><span>03</span> Published map</a>
    </nav>

    <div class="research-sequence-track" tabindex="0" aria-label="Swipe or scroll horizontally to compare three views of HCG 100">
      <figure class="research-sequence-frame" id="hcg100-optical">
        <img src="{{ '/images/hcg100-optical.webp' | relative_url }}" alt="DECaLS g, r, and z composite image of HCG 100 and its surrounding galaxies">
        <figcaption>
          <span><strong>Optical RGB</strong>DECaLS <em>g/r/z</em> view of the 42-arcmin field.</span>
          <a href="#hcg100-false-colour" aria-label="Show the H I false-colour view">Add H&nbsp;I <b aria-hidden="true">→</b></a>
        </figcaption>
      </figure>

      <figure class="research-sequence-frame" id="hcg100-false-colour">
        <img src="{{ '/images/hcg100-false-colour.webp' | relative_url }}" alt="False-colour image of diffuse FAST H I emission over the optical field around HCG 100" loading="lazy">
        <figcaption>
          <a class="sequence-back" href="#hcg100-optical" aria-label="Return to the optical RGB view"><b aria-hidden="true">←</b> Optical</a>
          <span><strong>H&nbsp;I false colour</strong>Diffuse FAST emission reveals the extended neutral-gas envelope.</span>
          <a href="#hcg100-published" aria-label="Show the published HCG 100 map">Fig.&nbsp;1 <b aria-hidden="true">→</b></a>
        </figcaption>
      </figure>

      <figure class="research-sequence-frame" id="hcg100-published">
        <img src="{{ '/images/hcg100-figure1.webp' | relative_url }}" alt="Published HCG 100 map with FAST H I contours, VLA contours, observing footprints, source labels, and velocity-gradient arrows" loading="lazy">
        <figcaption>
          <a class="sequence-back" href="#hcg100-false-colour" aria-label="Return to the H I false-colour view"><b aria-hidden="true">←</b> H&nbsp;I</a>
          <span><strong>Published map</strong>FAST and VLA contours, survey footprints, sources, and coherent velocity gradients.</span>
        </figcaption>
      </figure>
    </div>
    <p class="research-sequence-hint">Swipe, scroll, or use the arrows to move through the comparison.</p>
  </div>

  <div class="research-feature-grid">
    <div>
      <p>Neutral hydrogen becomes exceptionally difficult to detect once it spreads beyond galactic disks. I use ultra-deep FAST mapping to reach this low-column-density regime and reveal gas that conventional surveys miss.</p>
      <p>In HCG&nbsp;100, our observations uncover a coherent H&nbsp;I envelope extending over roughly one megaparsec. The structure connects the compact group to neighboring galaxies and contains about 1.4&nbsp;×&nbsp;10<sup>10</sup>&nbsp;M<sub>☉</sub> of diffuse neutral gas. Its origin—long-lived tidal debris, accretion from the cosmic web, or a combination—offers a direct test of baryon cycling in dense environments.</p>
      <div class="inline-links">
        <a href="https://doi.org/10.3847/2041-8213/ae8f37">Yu et al. 2026, ApJL <span aria-hidden="true">↗</span></a>
        <a href="https://arxiv.org/abs/2607.21717">arXiv</a>
      </div>
      <p class="fast-coverage-entry"><a class="button button-primary" href="{{ '/research/fast-coverage/' | relative_url }}">Explore FAST coverage &amp; sensitivity</a></p>
    </div>

    <dl class="result-list">
      <div>
        <dt>~1 Mpc</dt>
        <dd>diffuse H&nbsp;I envelope</dd>
      </div>
      <div>
        <dt>~0.6 Mpc</dt>
        <dd>coherent velocity gradient</dd>
      </div>
      <div>
        <dt>40–50%</dt>
        <dd>of H&nbsp;I outside galaxies</dd>
      </div>
    </dl>
  </div>
</section>

<section class="research-block research-study-section">
  <div class="research-block-heading">
    <span>02</span>
    <div>
      <p class="eyebrow">Interacting galaxies</p>
      <h2>Cold gas through the merger sequence</h2>
    </div>
  </div>

  <div class="research-study">
    <p class="study-intro">Galaxy encounters rearrange angular momentum and compress gas, but the response of the atomic and molecular reservoirs changes from first approach to coalescence. I introduced kinematic asymmetry as an empirical merger-stage indicator and compared paired galaxies with carefully matched isolated controls.</p>
    <figure class="research-figure">
      <a href="{{ '/images/merger-ism-cgm.jpg' | relative_url }}" aria-label="View full-size merger diagram">
        <img src="{{ '/images/merger-ism-cgm.jpg' | relative_url }}" width="1280" height="720" alt="A merger-driven gas-cycle diagram connecting ionized circumgalactic gas, atomic hydrogen, molecular hydrogen, star formation, and AGN activity" loading="lazy">
      </a>
      <figcaption>Cold-gas cycling through galaxy interactions: H&nbsp;I, H<sub>2</sub>, star formation, AGN activity, and the ionized CGM.</figcaption>
    </figure>
    <div class="research-copy">
      <p>Combining MaNGA integral-field spectroscopy with FAST H&nbsp;I and IRAM&nbsp;30-m CO observations, I find that close passages can enhance star formation efficiency even when the total atomic reservoir changes only modestly. The current programme extends this picture from galaxy pairs to compact groups, where repeated interactions act over longer timescales.</p>
      <div class="inline-links">
        <a href="https://ui.adsabs.harvard.edu/abs/2022ApJ...934..114Y/abstract">H&nbsp;I study · ApJ 2022 <span aria-hidden="true">↗</span></a>
        <a href="https://ui.adsabs.harvard.edu/abs/2024ApJS..273....2Y/abstract">CO study · ApJS 2024 <span aria-hidden="true">↗</span></a>
      </div>
    </div>
  </div>
</section>

<section class="research-block research-study-section">
  <div class="research-block-heading">
    <span>03</span>
    <div>
      <p class="eyebrow">Black-hole ecosystems</p>
      <h2>H&nbsp;I absorption, AGN feeding &amp; feedback</h2>
    </div>
  </div>

  <div class="research-study">
    <p class="study-intro">Absorption against compact radio continuum sources can detect cold atomic gas independently of distance. My FAST programme extends this technique to 159 low-power radio sources; across the pilot and completed survey, we identify 15 absorbers and an overall detection rate of about 10%.</p>
    <figure class="research-figure">
      <a href="{{ '/images/hi-absorption-2023-fig4.webp' | relative_url }}" aria-label="View full-size absorption spectra">
        <img src="{{ '/images/hi-absorption-2023-fig4.webp' | relative_url }}" width="1410" height="748" alt="SDSS images and FAST H I absorption spectra with Gaussian decompositions for J1332+2634, J1512+3050, and J1628+2529" loading="lazy">
      </a>
      <figcaption>Host galaxies and decomposed FAST H&nbsp;I absorption profiles from the pilot survey (Yu et al. 2023, Fig.&nbsp;4).</figcaption>
    </figure>
    <div class="research-copy">
      <p>The resolved line profiles distinguish regular rotating structures from disturbed, redshifted or blueshifted gas. Most low-power systems are narrow and close to systemic velocity, while comparison with higher-power samples shows an increasing fraction of blueshifted absorbers—evidence that stronger radio activity more effectively drives atomic outflows.</p>
      <div class="inline-links">
        <a href="https://ui.adsabs.harvard.edu/abs/2023ApJ...952..144Y/abstract">Pilot survey · ApJ 2023 <span aria-hidden="true">↗</span></a>
        <a href="https://ui.adsabs.harvard.edu/abs/2026ApJ..1000..108S/abstract">Full survey · Su et al. 2026 <span aria-hidden="true">↗</span></a>
      </div>
      <p class="authorship-note">Corresponding author and FAST PI for the full survey.</p>
    </div>
  </div>
</section>

<section class="research-block research-block-milkyway">
  <div class="research-block-heading">
    <span>04</span>
    <div>
      <p class="eyebrow">The Milky Way laboratory</p>
      <h2>High-velocity clouds in a multiphase halo</h2>
    </div>
  </div>

  <div class="research-feature-grid">
    <div>
      <p>Our location inside the Milky Way offers a close-up view of processes that are unresolved in external galaxies. I use sensitive FAST and GBT H&nbsp;I mapping to find and characterize faint high-velocity clouds, then compare them with ultraviolet metal-line absorption and hydrodynamical predictions.</p>
      <p>Two connected directions anchor this work: tracing how the Magellanic Stream mixes with the Galactic circumgalactic medium, and identifying cool clouds embedded in the Milky Way's nuclear outflow. Together they reveal how cold material survives, fragments, and exchanges mass with a hot wind.</p>
    </div>
    <ul class="method-list">
      <li><span>Emission</span>Deep H&nbsp;I mapping and cloud finding</li>
      <li><span>Absorption</span>UV ions along background sightlines</li>
      <li><span>Modelling</span>PPV structure and cloud evolution</li>
    </ul>
  </div>
</section>

<section class="publications-section">
  <div class="section-heading compact-heading">
    <div>
      <p class="eyebrow">Selected work</p>
      <h2>Publications</h2>
    </div>
    <a class="section-link" href="{{ site.ads_url }}">Complete list on ADS <span aria-hidden="true">↗</span></a>
  </div>

  <ol class="publication-list">
    <li>
      <span>2026</span>
      <p><strong>Megaparsec-Scale Neutral Hydrogen Flows in the Neighborhood of Hickson Compact Group 100</strong><br>Yu et al. · <em>The Astrophysical Journal Letters</em></p>
      <a href="https://doi.org/10.3847/2041-8213/ae8f37" aria-label="Open Megaparsec-Scale Neutral Hydrogen Flows paper">↗</a>
    </li>
    <li>
      <span>2026</span>
      <p><strong>A FAST Survey of H&nbsp;I Absorption in Low-power Radio Sources</strong><br>Su, Yu<sup>†</sup> et al. · <em>The Astrophysical Journal</em> · <span class="publication-role"><sup>†</sup>Corresponding author</span></p>
      <a href="https://ui.adsabs.harvard.edu/abs/2026ApJ..1000..108S/abstract" aria-label="Open A FAST Survey of H I Absorption in Low-power Radio Sources">↗</a>
    </li>
    <li>
      <span>2024</span>
      <p><strong>CO Observations of Early–mid Stage Major Mergers in the MaNGA Survey</strong><br>Yu et al. · <em>The Astrophysical Journal Supplement Series</em></p>
      <a href="https://ui.adsabs.harvard.edu/abs/2024ApJS..273....2Y/abstract" aria-label="Open CO Observations of Major Mergers paper">↗</a>
    </li>
    <li>
      <span>2023</span>
      <p><strong>H&nbsp;I Absorption in Low-power Radio AGNs Detected by FAST</strong><br>Yu et al. · <em>The Astrophysical Journal</em></p>
      <a href="https://ui.adsabs.harvard.edu/abs/2023ApJ...952..144Y/abstract" aria-label="Open H I Absorption paper">↗</a>
    </li>
    <li>
      <span>2022</span>
      <p><strong>On the H&nbsp;I Content of MaNGA Major Merger Pairs</strong><br>Yu et al. · <em>The Astrophysical Journal</em></p>
      <a href="https://ui.adsabs.harvard.edu/abs/2022ApJ...934..114Y/abstract" aria-label="Open H I Content of Major Merger Pairs paper">↗</a>
    </li>
  </ol>
</section>

