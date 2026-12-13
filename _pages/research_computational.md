---
layout: page
permalink: /research/computational/
title: Computational Mechanics
description:
nav: false
seo_title: "Ductile Fracture and Damage Modeling, Hydrogen Diffusion, FEniCSx Heat Transfer | Myungsung Kim"
seo_description: "Stress-state-dependent damage and ductile fracture modeling of 304L stainless steel, finite element analysis of hydrogen uptake in a compact tension specimen, and an open-source FEniCSx solver for transient heat transfer with a moving heat source."
keywords: ductile fracture, damage mechanics, modified Mohr-Coulomb, Lemaitre damage, UMAT, hydrogen diffusion, compact tension specimen, FEniCSx, transient heat transfer, finite element method, 연성파괴, 손상역학, 수소확산, 유한요소해석
og_image: /assets/img/og/ductile-fracture-damage-model-304l-finite-element.png
last_modified_at: 2026-12-13
translation: /ko/research/computational/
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
.rf-card{display:block;border:1px solid #d9d9d9;border-radius:8px;padding:.8rem 1rem;margin:.7rem 0 0;text-decoration:none!important;color:inherit!important}
.rf-card:hover{border-color:var(--global-theme-color)}
.rf-card b{font-family:monospace}
.rf-rel{font-size:.9rem;color:var(--global-text-color-light);margin:.3rem 0 0}
.rf-lang{float:right;font-size:.95rem}
</style>

<a class="rf-lang" href="/ko/research/computational/" hreflang="ko" lang="ko">한국어</a>

<a class="rf-back" href="/research/">&larr; Research Field</a>

<p class="rf-lead">Finite-element prediction of ductile damage, fracture, and hydrogen uptake in metals for cryogenic and hydrogen service.</p>

<div class="rf-sub">
  <h2>Stress-State-Dependent Damage and Ductile Fracture</h2>
  <ul>
    <li>Notched and holed 304L sheet specimens fail at different strains because the stress state differs; a fracture locus over stress triaxiality and Lode angle, calibrated from these tests, predicts where and when each specimen breaks.</li>
    <li>A damage-coupled constitutive model, with damage measured from the loss of elastic stiffness in unloading&ndash;reloading tests, reproduces necking and the load drop of the notched specimens.</li>
  </ul>
  <figure class="rf-fig2">
    <img src="/assets/img/research/v2/comp_damage_fracture.svg" alt="304L specimens, predicted and observed fracture, force-displacement curves, and damage contours">
    <figcaption>(a) Smooth, notched (NT05, NT10, NT15) and centre-hole (CH03) 304L specimens. (b) Predicted fracture with the modified Mohr&ndash;Coulomb criterion (contours of equivalent plastic strain, failed elements removed) next to the fractured specimens. (c) Force&ndash;displacement of notched specimens: loading envelope of unloading&ndash;reloading tests (markers) and the damage-coupled finite-element model (lines). (d) Equivalent plastic strain of the uncoupled model and the damage variable of the coupled model just before fracture.</figcaption>
  </figure>
  <p class="rf-rel">Related: Metals (2022); International Journal of Solids and Structures (2025).</p>
</div>

<div class="rf-sub">
  <h2>Hydrogen Uptake in a Fracture Specimen</h2>
  <ul>
    <li>Three-dimensional transient diffusion in a compact tension specimen, including side grooves and the open pre-crack, gives the hydrogen charging time needed before fracture-toughness testing.</li>
    <li>The last region to saturate is the mid-thickness just ahead of the crack tip, which is exactly where the crack will grow.</li>
  </ul>
  <figure class="rf-fig2">
    <img src="/assets/img/research/v2/comp_hydrogen_ct.svg" alt="Hydrogen concentration in a compact tension specimen during gaseous charging">
    <figcaption>(a) 6.35 mm thick compact tension specimen (STS316L) with side grooves, charged in hydrogen gas at 300 &deg;C on every face, crack faces included. (b) Normalised concentration on the crack plane ahead of the tip (B&ndash;W) and on the section through the crack tip (B&ndash;H) after 1, 3, and 7 days; grey marks the side grooves. (c) Volume-average and minimum concentration against charging time, with the time to reach 90 percent of the surface value.</figcaption>
  </figure>
</div>

<div class="rf-sub">
  <h2>Open-Source Finite Element Solver for Transient Heat Transfer</h2>
  <ul>
    <li>A FEniCSx solver for nonlinear transient heat conduction under a moving Gaussian heat source, as in flame line heating and welding of steel plates, with adaptive time stepping.</li>
    <li>Handles 2D and 3D plates and 3D stiffened panels with longitudinal and transverse frames, and writes every solver frame of the temperature field to HDF5.</li>
    <li>Produces the training and out-of-distribution test datasets for the graph neural network surrogates on the <a href="/research/ai/">AI page</a>.</li>
  </ul>
  <figure class="rf-fig2"><img src="/assets/img/research/v2/comp_fenics.svg" alt="FEniCSx transient heat transfer solver: meshes and temperature field">
    <figcaption>(a) Flat plate and stiffened panel meshes drawn to the same scale. (b) Finite element temperature on the heated side and the stiffener side of the panel during line heating.</figcaption></figure>
  <a class="rf-card" href="https://github.com/mskim4349/transient-heat-transfer-fem"><i class="fa-brands fa-github"></i> <b>transient-heat-transfer-fem</b> &nbsp;FEniCSx, open source</a>
</div>
