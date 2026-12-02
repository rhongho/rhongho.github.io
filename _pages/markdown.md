---
permalink: /team/
title: ""
author_profile: true
redirect_from:
  - /md/
  - /markdown.html
---

<style>

/* ── General ─────────────────────────────────────── */
.nids-section { margin: 14px 0; }
.nids-section-title {
  font-size: 1.05em;
  font-weight: 700;
  color: #1a1a1a;
  border-left: 4px solid #2a7ae2;
  padding-left: 10px;
  margin-bottom: 12px;
}

/* ── Funding ──────────────────────────────────────── */
.funding-grid { display: grid; grid-template-columns: 1fr; gap: 16px; }
.funding-card {
  background: #fff;
  border: 1px solid #e0e0e0;
  border-radius: 10px;
  padding: 18px 20px;
  transition: box-shadow 0.2s, transform 0.2s;
}
.funding-card:hover {
  box-shadow: 0 6px 22px rgba(0,0,0,0.11);
  transform: translateY(-3px);
}
.funding-title {
  font-size: 1em; font-weight: 700;
  color: #1a1a1a; margin-bottom: 8px;
  display: flex; align-items: center; gap: 8px;
}
.funding-desc {
  font-size: 0.84em; color: #555;
  line-height: 1.55; margin-bottom: 12px;
}
.funding-meta { display: flex; flex-wrap: wrap; gap: 6px; }
.funding-tag {
  display: inline-block;
  padding: 2px 10px;
  border-radius: 10px;
  font-size: 0.72em;
  font-weight: 700;
  color: #0f6b63;
  background: #fff;
  border: 1px solid #cdeae2;
}
.funding-tag a { color: inherit; text-decoration: none; }

/* ── Vision banner ───────────────────────────────── */
.vision-box {
  background: transparent;
  border-bottom: 2px solid #e0ece9;
  color: #1a1a1a;
  padding: 4px 0 6px;
  margin-bottom: 2px;
  position: relative;
}
.vision-box h2 {
  color: #093f39;
  margin: 0;
  font-size: 2.4em;
  font-weight: 900;
  letter-spacing: -0.02em;
  line-height: 1.15;
  border: none;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
}
.vision-logo {
  width: 0.95em;
  height: 0.95em;
  margin-right: 0.18em;
}
.vision-box .vision-subtitle {
  flex-basis: 100%;
  font-size: 0.42em;
  color: #4a6b66;
  font-weight: 500;
  letter-spacing: 0.02em;
  margin-top: 4px;
}

/* ── Member cards ────────────────────────────────── */
.member-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(190px, 1fr));
  gap: 16px;
  margin-bottom: 16px;
}
.member-card {
  background: #fff;
  border: 1px solid #e0e0e0;
  border-radius: 10px;
  padding: 22px 16px 16px;
  text-align: center;
  transition: box-shadow 0.2s, transform 0.2s;
}
.member-card:hover {
  box-shadow: 0 4px 18px rgba(0,0,0,0.10);
  transform: translateY(-3px);
}
.member-avatar {
  width: 100px; height: 130px;
  border-radius: 14px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.6em; font-weight: 700; color: #fff;
  margin: 0 auto 12px;
  letter-spacing: 0.5px;
  overflow: hidden;
}
.member-avatar img { width: 100%; height: 100%; object-fit: cover; }
.member-name { font-weight: 700; font-size: 0.88em; line-height: 1.25; color: #1a1a1a; margin-bottom: 6px; }
.member-name a { color: inherit; text-decoration: none; }
.member-name a:hover { color: #093f39; text-decoration: underline; }
.member-role { font-size: 0.78em; color: #555; margin-bottom: 3px; }
.member-year { font-size: 0.74em; color: #999; }

/* ── Alumni list ─────────────────────────────────── */
.alumni-list { list-style: none; padding: 0; margin: 0; }
.alumni-list li {
  padding: 8px 0;
  border-bottom: 1px solid #f0f0f0;
  font-size: 0.92em;
  color: #444;
}
.alumni-list li:last-child { border-bottom: none; }
.alumni-arrow { color: #2a7ae2; font-weight: 600; }

/* ── Research area cards ─────────────────────────── */
.research-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 22px;
}
.research-card {
  background: #fff;
  border: 1px solid #e0e0e0;
  border-radius: 10px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: box-shadow 0.2s, transform 0.2s;
}
@media (min-width: 600px) {
  .research-card { flex-direction: row; }
}
.research-card:hover {
  box-shadow: 0 6px 22px rgba(0,0,0,0.11);
  transform: translateY(-3px);
}
.research-figure {
  width: 100%;
  min-width: unset;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #fff;
  overflow: hidden;
}
@media (min-width: 600px) {
  .research-figure {
    width: 280px;
    min-width: 280px;
  }
}
.research-figure img {
  width: 100%;
  height: auto;
  object-fit: contain;
  object-position: center;
  display: block;
}
@media (min-width: 600px) {
  .research-figure img {
    width: 280px;
    height: 100%;
  }
}
.research-figure svg { width: 100%; height: 100%; }
.research-body { padding: 16px; flex: 1; }
.research-title {
  font-size: 1em; font-weight: 700;
  color: #1a1a1a; margin-bottom: 8px;
}
.research-desc {
  font-size: 0.84em; color: #555;
  line-height: 1.55; margin-bottom: 12px;
}
.research-pubs { display: flex; flex-wrap: wrap; gap: 6px; }
.pub-tag {
  display: inline-block;
  padding: 2px 9px;
  border-radius: 10px;
  font-size: 0.72em;
  font-weight: 700;
  color: #1a1a1a;
  background: #fff;
  border: 1px solid #1565c0;
  text-decoration: none;
}
.pub-tag:hover { opacity: 0.75; text-decoration: none; color: #1a1a1a; }

/* ── Sponsor bar ─────────────────────────────────── */
.sponsor-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 20px;
  margin-bottom: 28px;
  padding: 14px 20px;
  background: #fff;
  border: 1px solid #e8e8e8;
  border-radius: 6px;
  box-shadow: 0 1px 4px rgba(0,0,0,0.05);
}
.sponsor-bar .sponsor-label {
  font-size: 0.68em;
  color: #666;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  white-space: nowrap;
}
.sponsor-bar a {
  opacity: 0.85;
  transition: opacity 0.2s;
  text-decoration: none;
}
.sponsor-bar a:hover { opacity: 1; }
.sponsor-bar img {
  height: 60px;
  object-fit: contain;
  display: block;
}
.sponsor-item {
  display: flex;
  align-items: center;
  gap: 10px;
}
.sponsor-name {
  display: none;
  font-size: 1.05em;
  color: #111;
  font-weight: 700;
  line-height: 1.2;
  white-space: nowrap;
}
@media (max-width: 599px) {
  .sponsor-bar {
    flex-direction: column;
    align-items: flex-start;
    text-align: left;
    gap: 14px;
    padding: 16px;
  }
  .sponsor-bar img {
    height: 50px;
    max-width: 100%;
  }
  .sponsor-item {
    flex-direction: row;
    align-items: center;
    gap: 12px;
  }
  .sponsor-name {
    display: block;
    text-align: left;
  }
  .sponsor-item:last-child {
    padding-left: 10px;
  }
}

/* ── Student pub highlight ───────────────────────── */
.spotlight-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 16px;
}
.spotlight-card {
  background: #fff;
  border-left: 4px solid #2a7ae2;
  border-radius: 0 8px 8px 0;
  border-top: 1px solid #e0e0e0;
  border-right: 1px solid #e0e0e0;
  border-bottom: 1px solid #e0e0e0;
  padding: 14px 16px;
  transition: box-shadow 0.2s;
}
.spotlight-card:hover { box-shadow: 0 3px 14px rgba(0,0,0,0.09); }
.spotlight-venue {
  font-size: 0.73em; font-weight: 700;
  text-transform: uppercase; letter-spacing: 0.05em;
  color: #2a7ae2; margin-bottom: 5px;
}
.spotlight-title {
  font-size: 0.88em; font-weight: 700;
  color: #1a1a1a; margin-bottom: 5px;
  line-height: 1.4;
}
.spotlight-title a { color: inherit; text-decoration: none; }
.spotlight-title a:hover { color: #2a7ae2; }
.spotlight-authors { font-size: 0.78em; color: #777; }
</style>

<!-- ── Vision ─────────────────────────────── -->
<div class="vision-box">
  <h2><img src="/images/nids-lab-logo.svg" alt="NIDS Lab logo" class="vision-logo">NIDS Lab<span class="vision-subtitle">Networked Intelligence and Distributed Security</span></h2>
</div>

<!-- ── Current Members ────────────────────── -->
<div class="nids-section">
<div class="nids-section-title">Current Members</div>
<div class="member-grid">

  <div class="member-card">
    <div class="member-avatar"><img src="/images/mehdi.jpeg" alt="Seyed Mohammad Mehdi Mirnajafizadeh"></div>
    <div class="member-name"><a href="https://mehdiazf.github.io/" target="_blank">Seyed Mohammad Mehdi Mirnajafizadeh</a></div>
    <div class="member-role">Ph.D. Candidate</div>
    <div class="member-year">2022 – 2027 (Jan)</div>
    <div class="member-year">Will Join <span style="color:#4285F4">G</span><span style="color:#EA4335">o</span><span style="color:#FBBC05">o</span><span style="color:#4285F4">g</span><span style="color:#34A853">l</span><span style="color:#EA4335">e</span></div>
  </div>

  <div class="member-card">
    <div class="member-avatar"><img src="/images/fatima.jpeg" alt="Fatima Kamal Khaja"></div>
    <div class="member-name">Fatima Kamal Khaja</div>
    <div class="member-role">Ph.D. Candidate</div>
    <div class="member-year">Joined 2024</div>
  </div>

</div>
</div>

<!-- ── Funding ─────────────────────────────── -->
<div class="nids-section">
<div class="nids-section-title">Funding</div>
<div class="funding-grid">

  <div class="funding-card">
    <div class="funding-title">
      <img src="/files/NSF_Official_logo_High_Res_1200ppi.png" alt="NSF" style="height:18px;width:18px;">
      CAREER: In-network GPU Integration for Vision-inspired Generative Inference
    </div>
    <div class="funding-meta">
      <span class="funding-tag role">PI</span>
      <span class="funding-tag amount">$599,998</span>
      <span class="funding-tag">2026 – 2031</span>
      <span class="funding-tag"><a href="https://www.nsf.gov/awardsearch/show-award?AWD_ID=2542128" target="_blank">Award #2542128</a></span>
    </div>
  </div>

  <div class="funding-card">
    <div class="funding-title">
      <img src="/files/NSF_Official_logo_High_Res_1200ppi.png" alt="NSF" style="height:18px;width:18px;">
      Collaborative Research: HCC: Online-to-Offline Sexual Violence
    </div>
    <div class="funding-meta">
      <span class="funding-tag role">Co-PI</span>
      <span class="funding-tag amount">$196,892</span>
      <span class="funding-tag">2022 – 2026</span>
      <span class="funding-tag"><a href="https://www.nsf.gov/awardsearch/show-award?AWD_ID=2211897" target="_blank">Award #2211897</a></span>
    </div>
  </div>

  <div class="funding-card">
    <div class="funding-title">
      <img src="/files/NSF_Official_logo_High_Res_1200ppi.png" alt="NSF" style="height:18px;width:18px;">
      Travel: NSF Student Travel Grant for IEEE CNS 2023
    </div>
    <div class="funding-meta">
      <span class="funding-tag role">PI</span>
      <span class="funding-tag amount">$18,000</span>
      <span class="funding-tag">2023 – 2024</span>
      <span class="funding-tag"><a href="https://www.nsf.gov/awardsearch/show-award?AWD_ID=2331646" target="_blank">Award #2331646</a></span>
    </div>
  </div>

</div>
</div>

<!-- ── Research Areas ─────────────────────── -->
<div class="nids-section">
<div class="nids-section-title">Research Areas</div>
<div class="research-grid">

  <!-- SketchVision: Diffusion-Based Generative Inference -->
  <div class="research-card rc-sketch">
    <div class="research-figure" style="flex-direction: column; height: auto;">
      <img src="/images/sketchvision-1.png" alt="SketchVision per-flow painting and sketch universe" style="width:100% !important; height:auto !important;">
      <img src="/images/sketchvision-2.png" alt="SketchVision diffusion denoising pipeline" style="width:100% !important; height:auto !important;">
    </div>
    <div class="research-body">
      <div class="research-title">Diffusion-Based Generative Inference</div>
      <div class="research-desc">
        As attackers weaponize generative AI to craft slow-and-low threats that exploit trusted protocols and evade threshold-based defenses at the network edge, this project develops SketchVision, a vision-inspired framework that fights generative AI with generative AI. It encodes packet-level temporal patterns of all flows into a compact sketch image and trains a diffusion model tailored for sketch denoising, enabling a generative inference pipeline that forecasts each flow's mature state from early, partial observations for timely, resource-efficient detection at scale across large, high-speed production networks.
      </div>
      <div class="research-pubs">
        <a class="pub-tag tag-usenix" href="https://www.usenix.org/conference/nsdi26/presentation/mirnajafizadeh" target="_blank">NSDI 2026</a>
      </div>
    </div>
  </div>

  <!-- Probabilistic Sketch Algorithms -->
  <div class="research-card rc-sketch">
    <div class="research-figure">
      <img src="/files/Area 1.png" alt="Probabilistic Sketch Algorithms" style="">
    </div>
    <div class="research-body">
      <div class="research-title">Probabilistic (Sketch) Algorithms</div>
      <div class="research-desc">
        We push probabilistic sketches, including counting sketches and HyperLogLog, beyond their traditional low-dimensional counters toward higher-dimensional representations that retain much richer per-flow information. This removes the data-availability bottleneck that keeps AI-driven defenses from reasoning directly over live traffic, enabling stream-based, real-time mitigation. Our work also covers noise minimization in spread estimation and per-flow systematic sampling via sketch saturation events.
      </div>
      <div class="research-pubs">
        <a class="pub-tag tag-ndss" href="https://www.ndss-symposium.org/ndss-paper/sketchfeature-high-quality-per-flow-feature-extractor-towards-security-aware-data-plane/" target="_blank">NDSS 2025</a>
        <a class="pub-tag tag-dsn" href="https://ieeexplore.ieee.org/document/9833762/" target="_blank">DSN 2022</a>
        <a class="pub-tag tag-infocom" href="https://ieeexplore.ieee.org/document/9155252/" target="_blank">INFOCOM 2020</a>
      </div>
    </div>
  </div>

  <!-- Emerging Infrastructure -->
  <div class="research-card rc-inc">
    <div class="research-figure">
      <img src="/files/Area 2.png" alt="Emerging Infrastructure" style="">
    </div>
    <div class="research-body">
      <div class="research-title">Protocol Design for Programmable Network</div>
      <div class="research-desc">
        We offload security functions directly onto programmable network hardware using P4. Our systems include a high-quality per-flow feature extractor for security-aware data planes, a distributed in-network data collection system for enhanced attack detection, a robust counting sketch for data-plane intrusion detection, and a scalable dynamic ACL enforcement mechanism.
      </div>
      <div class="research-pubs">
        <a class="pub-tag tag-usenix" href="https://www.usenix.org/conference/usenixsecurity24/presentation/mirnajafizadeh" target="_blank">Security 2024</a>
        <a class="pub-tag tag-ndss" href="https://www.ndss-symposium.org/ndss-paper/a-robust-counting-sketch-for-data-plane-intrusion-detection/" target="_blank">NDSS 2023</a>
        <a class="pub-tag tag-ccs" href="https://dl.acm.org/doi/10.1145/3548606.3560606" target="_blank">CCS 2022</a>
      </div>
    </div>
  </div>

  <!-- Malware Analysis -->
  <div class="research-card rc-malware">
    <div class="research-figure">
      <img src="/files/Research 3.png" alt="Malware Analysis" style="">
    </div>
    <div class="research-body">
      <div class="research-title">Malware Analysis</div>
      <div class="research-desc">
        We study the robustness and limitations of ML-based malware detectors. Our work covers adversarial example detection in CFG-based classifiers, fine-grained hierarchical malware classification with deep learning, systematic robustness evaluation of IoT malware detectors, and exposing failures under concept drift.
      </div>
      <div class="research-pubs">
        <a class="pub-tag tag-wise"  href="https://link.springer.com/chapter/10.1007/978-981-96-0567-5_20" target="_blank">WISE 2024</a>
        <a class="pub-tag tag-raid"  href="https://dl.acm.org/doi/10.1145/3545948.3545960" target="_blank">RAID 2022</a>
        <a class="pub-tag tag-ieee"  href="https://ieeexplore.ieee.org/document/9484718/" target="_blank">TDSC 2022</a>
        <a class="pub-tag tag-ieee"  href="https://ieeexplore.ieee.org/document/9355825/" target="_blank">ICDCS 2020</a>
      </div>
    </div>
  </div>


</div>
</div>

<!-- ── Student Spotlight Publications ────────── -->
<div class="nids-section">
<div class="nids-section-title">Selected Publications</div>
<div class="spotlight-grid">

  <div class="spotlight-card">
    <div class="spotlight-venue">USENIX NSDI 2026</div>
    <div class="spotlight-title"><a href="https://www.usenix.org/conference/nsdi26/presentation/mirnajafizadeh" target="_blank">Defeating Slow-and-Low Threats via Diffusion Model-Based Generative Inference</a></div>
    <div class="spotlight-authors">Seyed Mohammad Mehdi Mirnajafizadeh, Prashant Khanduri, DaeHun Nyang, Rhongho Jang</div>
  </div>

  <div class="spotlight-card">
    <div class="spotlight-venue">ISOC NDSS 2025</div>
    <div class="spotlight-title"><a href="https://www.ndss-symposium.org/ndss-paper/sketchfeature-high-quality-per-flow-feature-extractor-towards-security-aware-data-plane/" target="_blank">SketchFeature: High-Quality Per-Flow Feature Extractor Towards Security-Aware Data Plane</a></div>
    <div class="spotlight-authors">Sian Kim, Seyed Mohammad Mehdi Mirnajafizadeh, Bara Kim, Rhongho Jang, DaeHun Nyang</div>
  </div>

  <div class="spotlight-card">
    <div class="spotlight-venue">USENIX Security 2024</div>
    <div class="spotlight-title"><a href="https://www.usenix.org/conference/usenixsecurity24/presentation/mirnajafizadeh" target="_blank">Enhancing Network Attack Detection with Distributed and In-Network Data Collection System</a></div>
    <div class="spotlight-authors">Seyed Mohammad Mehdi Mirnajafizadeh, Ashwin Raam Sethuram, David Mohaisen, DaeHun Nyang, Rhongho Jang</div>
  </div>

  <div class="spotlight-card">
    <div class="spotlight-venue">ISOC NDSS 2023</div>
    <div class="spotlight-title"><a href="https://www.ndss-symposium.org/ndss-paper/a-robust-counting-sketch-for-data-plane-intrusion-detection/" target="_blank">A Robust Counting Sketch for Data Plane Intrusion Detection</a></div>
    <div class="spotlight-authors">Sian Kim, Changhun Jung, RhongHo Jang, David Mohaisen, DaeHun Nyang</div>
  </div>

  <div class="spotlight-card">
    <div class="spotlight-venue">ACM CCS 2022</div>
    <div class="spotlight-title"><a href="https://dl.acm.org/doi/10.1145/3548606.3560606" target="_blank">A Scalable and Dynamic ACL System for In-Network Defense</a></div>
    <div class="spotlight-authors">Changhun Jung, Sian Kim, Rhongho Jang, David Mohaisen, DaeHun Nyang</div>
  </div>

</div>
</div>

<!-- ── Alumni ─────────────────────────────── -->
<div class="nids-section">
<div class="nids-section-title">Alumni</div>
<ul class="alumni-list">
  <li>Ashwin Raam Sethuram (2024) &nbsp;<span class="alumni-arrow">→</span>&nbsp; WSU, Industrial Engineering, Ph.D. Program</li>
</ul>
</div>

