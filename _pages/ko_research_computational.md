---
layout: page
permalink: /ko/research/computational/
title: 전산역학
description:
nav: false
lang: ko
translation: /research/computational/
seo_title: "연성 파괴와 손상 모델, 수소 확산 해석, FEniCSx 열전달 솔버 | 김명성 (UNIST)"
seo_description: "304L 스테인리스강의 응력 상태 의존 손상과 연성 파괴 해석, compact tension 시편의 수소 확산 유한요소 해석, 이동 열원 과도 열전달용 오픈소스 FEniCSx 솔버를 연구한다."
keywords: 연성 파괴, 손상역학, modified Mohr-Coulomb, 응력 삼축비, Lode 각, UMAT, 수소 확산 해석, compact tension 시편, FEniCSx, 과도 열전달, 선상가열, 용접, 유한요소 해석, 김명성, UNIST
og_image: /assets/img/og/ductile-fracture-damage-model-304l-finite-element.png
last_modified_at: 2026-12-13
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

<a class="rf-lang" href="/research/computational/" hreflang="en" lang="en">English</a>
<a class="rf-back" href="/ko/research/">&larr; 연구 분야</a>

<p class="rf-lead">극저온과 수소 환경에서 사용되는 금속의 연성 손상, 파괴, 수소 흡수를 유한요소 해석으로 예측한다.</p>

<div class="rf-sub">
  <h2>응력 상태 의존 손상과 연성 파괴</h2>
  <ul>
    <li>304L 판재의 노치 시편과 구멍 시편은 응력 상태가 달라 서로 다른 변형률에서 파단된다. 이 시험들로 보정한 fracture locus는 응력 삼축비와 Lode 각의 함수이며, 각 시편의 파단 위치와 시점을 예측한다.</li>
    <li>손상 연계 구성모델은 노치 시편의 네킹과 하중 감소를 재현한다. 손상은 제하-재부하 시험에서 탄성 강성의 감소로 측정하였다.</li>
  </ul>
  <figure class="rf-fig2">
    <img src="/assets/img/research/v2/comp_damage_fracture.svg" alt="304L 시편, 예측 파단과 실제 파단, 하중-변위 곡선, 손상 분포">
    <figcaption>(a) 304L 평활 시편, 노치 시편(NT05, NT10, NT15), 중앙 구멍 시편(CH03). (b) modified Mohr&ndash;Coulomb 기준으로 예측한 파단(등가 소성 변형률 분포, 파단 요소 제거)과 파단된 시편. (c) 노치 시편의 하중-변위 곡선. 표식은 제하-재부하 시험의 부하 포락선이고 선은 손상 연계 유한요소 모델이다. (d) 파단 직전, 비연계 모델의 등가 소성 변형률과 연계 모델의 손상 변수.</figcaption>
  </figure>
  <p class="rf-rel">관련 논문. Metals (2022), International Journal of Solids and Structures (2025).</p>
</div>

<div class="rf-sub">
  <h2>파괴 시편의 수소 흡수</h2>
  <ul>
    <li>side groove와 열린 예비균열을 포함한 compact tension 시편의 3차원 과도 확산 해석으로 파괴인성 시험 전에 필요한 수소 장입 시간을 구한다.</li>
    <li>가장 늦게 포화되는 영역은 균열 선단 바로 앞의 두께 중앙이며, 이 위치는 균열이 진전하는 위치와 같다.</li>
  </ul>
  <figure class="rf-fig2">
    <img src="/assets/img/research/v2/comp_hydrogen_ct.svg" alt="가스 수소 장입 중 compact tension 시편의 수소 농도 분포">
    <figcaption>(a) side groove가 있는 두께 6.35 mm compact tension 시편(STS316L). 300 &deg;C 수소 가스에서 균열면을 포함한 모든 면으로 장입한다. (b) 1일, 3일, 7일 후 균열 선단 앞 균열면(B&ndash;W)과 균열 선단을 지나는 단면(B&ndash;H)의 정규화 농도. 회색은 side groove이다. (c) 장입 시간에 따른 체적 평균 농도와 최소 농도, 그리고 표면 농도의 90 %에 도달하는 시간.</figcaption>
  </figure>
</div>

<div class="rf-sub">
  <h2>과도 열전달 해석용 오픈소스 유한요소 솔버</h2>
  <ul>
    <li>이동 Gaussian 열원을 받는 비선형 과도 열전도 문제를 적응 시간 증분으로 계산하는 FEniCSx 솔버이다. 강판의 선상가열과 용접이 이 문제에 해당한다.</li>
    <li>2차원과 3차원 평판, 종방향과 횡방향 보강재가 있는 3차원 보강판을 계산하며, 모든 시간 단계의 온도장을 HDF5로 저장한다.</li>
    <li><a href="/ko/research/ai/">AI 페이지</a>의 그래프 신경망 대리모델에 필요한 학습 데이터셋과 학습 범위 밖(out-of-distribution) 시험 데이터셋을 생성한다.</li>
  </ul>
  <figure class="rf-fig2"><img src="/assets/img/research/v2/comp_fenics.svg" alt="FEniCSx 과도 열전달 솔버의 mesh와 온도장">
    <figcaption>(a) 같은 축척으로 그린 평판과 보강판의 mesh. (b) 선상가열 중 보강판의 가열면과 보강재면의 유한요소 해석 온도.</figcaption></figure>
  <a class="rf-card" href="https://github.com/mskim4349/transient-heat-transfer-fem"><i class="fa-brands fa-github"></i> <b>transient-heat-transfer-fem</b> &nbsp;FEniCSx, 오픈소스</a>
</div>
