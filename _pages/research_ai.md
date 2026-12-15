---
layout: page
permalink: /research/ai/
title: AI for Accurate and Rapid Prediction
description:
nav: false
seo_title: "Graph Neural Network Surrogates for Thermal Analysis and Neural Constitutive Models | Myungsung Kim"
seo_description: "Label-free graph neural network (GNN) surrogates for transient heat transfer with a moving heat source and for thermal distortion of steel members, a neural network constitutive model in Haigh-Westergaard coordinates, and indentation-based identification of material properties and residual stress."
keywords: graph neural network, GNN surrogate, thermal analysis, transient heat transfer, moving heat source, welding, line heating, thermal distortion, label-free training, physics-informed machine learning, neural network constitutive model, indentation, residual stress, 그래프 신경망, 열해석, 대리모델
og_image: /assets/img/og/label-free-gnn-surrogate-thermal-analysis-moving-heat-source.png
last_modified_at: 2026-12-15
translation: /ko/research/ai/
---


<style>
.rf-back{display:inline-block;margin-bottom:1rem;font-size:.95rem}
.rf-lead{font-size:1.05rem;margin:0 0 1.8rem}
.rf-sub{margin:1.6rem 0 2.4rem}
.rf-sub h2{font-size:1.25rem;margin:0 0 .5rem;border:0;padding:0}
.rf-sub ul{margin:0 0 .9rem;padding-left:1.15rem}
.rf-sub li{margin:.18rem 0;line-height:1.5}
.rf-fig2{text-align:center;margin:.6rem 0}
.rf-fig2 img{max-width:100%;width:820px;background:#fff;padding:6px;border-radius:6px}
.rf-fig2 figcaption{font-size:.9rem;color:var(--global-text-color-light);margin-top:.4rem;text-align:left}
.rf-vid{max-width:100%;width:820px;border-radius:6px;display:block;margin:0 auto}
.rf-rel{font-size:.9rem;color:var(--global-text-color-light);margin:.3rem 0 0}
.rf-lang{float:right;font-size:.95rem}
</style>

<a class="rf-lang" href="/ko/research/ai/" hreflang="ko" lang="ko">한국어</a>

<a class="rf-back" href="/research/">&larr; Research Field</a>

<p class="rf-lead">Machine learning methods for identifying material properties, representing constitutive behaviour inside finite element analysis, and predicting transient thermal fields much faster than finite elements.</p>

<div class="rf-sub">
  <h2>Material Properties and Residual Stress from a Single Indentation</h2>
  <ul>
    <li>A neural network reads the load-depth curve of one spherical indentation together with the residual imprint profiles in two orthogonal directions.</li>
    <li>It returns the elastic modulus, the Voce hardening parameters, and both in-plane residual stress components at the same time.</li>
    <li>The load-depth curve alone cannot separate residual stress from hardening. Adding the imprint profiles removes this ambiguity.</li>
  </ul>
  <figure class="rf-fig2"><video class="rf-vid" src="/assets/video/ai_indentation.mp4" poster="/assets/video/ai_indentation_poster.jpg" autoplay muted loop playsinline preload="auto" aria-label="Spherical indentation, imprint profiles, and network prediction of properties and residual stress"></video></figure>
  <figure class="rf-fig2"><img src="/assets/img/research/v2/ai_indentation.svg" alt="Indentation-based identification of properties and residual stress">
    <figcaption>(a) Workflow (curve shapes are schematic). (b) Predicted versus true values on the test set for the two input choices, reproduced from Kim et al., IJPVP 2026, Fig. 11.</figcaption></figure>
  <p class="rf-rel">Related: International Journal of Pressure Vessels and Piping (2026), Journal of Applied Mechanics (2026).</p>
</div>

<div class="rf-sub">
  <h2>Neural Network Constitutive Model in Haigh-Westergaard Coordinates</h2>
  <ul>
    <li>A feed-forward network takes the elastic trial stress and the equivalent plastic strain and returns the updated stress, the plastic multiplier, and the trial yield function inside a finite element user material subroutine.</li>
    <li>Writing the stress in Haigh-Westergaard coordinates lets the training data cover the whole deviatoric plane evenly by symmetry, which improves accuracy outside the training range compared with principal stress inputs.</li>
  </ul>
  <figure class="rf-fig2"><img src="/assets/img/research/v2/ai_constitutive.svg" alt="Neural network constitutive model in Haigh-Westergaard coordinates">
    <figcaption>(a) Place of the network in the stress update of the finite element solver. (b) Haigh-Westergaard coordinates on the deviatoric plane, where symmetry limits the Lode angle to one sector.</figcaption></figure>
  <p class="rf-rel">Related: Engineering Science and Technology, an International Journal (2025).</p>
</div>

<div class="rf-sub">
  <h2>Label-Free Graph Neural Network Surrogate for Moving Heat Sources</h2>
  <ul>
    <li>The surrogate is trained without finite element solutions. The loss is the weak-form residual of the heat equation evaluated on the model's own multi-step rollout.</li>
    <li>Training problems use random heat source paths and random initial temperature fields, so the model learns heat conduction rather than particular cases.</li>
    <li>On domains ten times larger than those seen in training, the relative error stays near one percent over rollouts of up to about 11,000 time steps.</li>
  </ul>
  <figure class="rf-fig2"><video class="rf-vid" src="/assets/video/ai_gnn_rollout.mp4" poster="/assets/video/ai_gnn_rollout_poster.jpg" autoplay muted loop playsinline preload="auto" aria-label="Rollout on a 3D stiffened panel: finite element reference, data-loss model, and label-free model"></video></figure>
  <figure class="rf-fig2"><img src="/assets/img/research/v2/ai_gnn.svg" alt="Label-free graph neural network (GNN) surrogate for transient thermal analysis with a moving heat source: autoregressive rollout, weak-form residual loss, rollout error, and temperature field against the finite element reference">
    <figcaption>(a) Rollout and label-free training. (b) Relative error over the rollout on four domains ten times the training size (line: median, band: range), compared with two offline training schemes. (c) Temperature at the end of a 1,809-step rollout, finite element reference and surrogate.</figcaption></figure>
  <p class="rf-rel">Related: Applied Thermal Engineering (accepted for publication), preprint <a href="https://doi.org/10.2139/ssrn.7511745">SSRN</a>. Code: <a href="https://github.com/mskim4349/online-gnn-thermal-surrogate">online-gnn-thermal-surrogate</a>; finite element dataset generator: <a href="/research/computational/">Computational Mechanics</a>.</p>
</div>

<div class="rf-sub">
  <h2>Graph Neural Network Surrogate for Thermal Distortion of Steel Members</h2>
  <ul>
    <li>Predicts how a steel member heats, yields, and distorts while a torch moves across it, step by step through heating and cooling, from only the member shape, the clamped edges, and the torch path.</li>
    <li>Each mesh edge predicts its own stretch, shear, and rotation in a local frame, and the nodes add these up into displacement. Nothing depends on a global x&ndash;y axis, so the answer stays correct when the part is turned.</li>
    <li>Trained on physics alone, without simulation results as labels. On member shapes it never saw, errors stay several times lower than a conventional graph network.</li>
  </ul>
  <figure class="rf-fig2"><img src="/assets/img/research/v2/ai_thermomech_ga.svg" alt="Graph neural network (GNN) surrogate for thermal distortion of steel members under a moving torch: input, edge-by-edge prediction, and error on unseen shapes">
    <figcaption>(a) A clamped steel member heated by a moving torch. (b) Each edge predicts its stretch, shear, and rotation in its own frame. (c) Relative error at the end of heating and cooling on member shapes not used for training, averaged over cases.</figcaption></figure>
  <figure class="rf-fig2"><video class="rf-vid" src="/assets/video/ai_thermomech_3col.mp4" poster="/assets/video/ai_thermomech_3col_poster.jpg" autoplay muted loop playsinline preload="auto" aria-label="Displacement of an L-shaped member during torch heating: finite element, our network, and a conventional network"></video>
    <figcaption>Displacement of an L-shaped member over the heating and cooling history: finite element reference, our network, and a conventional graph network, with the maximum error of each network.</figcaption></figure>
  <p class="rf-rel">Related: KSME Annual Meeting (2026), oral presentation.</p>
</div>

<script id="rf-vid-fallback">
document.querySelectorAll("video.rf-vid").forEach(function (v) {
  v.muted = true; v.setAttribute("muted", "");
  var p = v.play(); if (p && p.catch) p.catch(function () {});
  setTimeout(function () { if (v.paused) v.controls = true; }, 2500);
});
</script>
