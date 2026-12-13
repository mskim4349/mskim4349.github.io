---
layout: page
permalink: /ko/research/ai/
title: 정확하고 빠른 예측을 위한 AI
description:
nav: false
lang: ko
translation: /research/ai/
seo_title: "그래프 신경망(GNN) 열해석 대리모델, 신경망 구성모델, 압입 물성 평가 | 김명성 (UNIST)"
seo_description: "이동 열원 과도 열전달과 강 부재 열변형에 대한 label-free 그래프 신경망(GNN) 대리모델, Haigh-Westergaard 좌표 기반 신경망 구성모델, 압입 시험으로 재료 물성과 잔류응력을 동시에 구하는 방법을 연구한다."
keywords: 그래프 신경망, GNN, 대리모델, 열해석, 과도 열전달, 이동 열원, 선상가열, 용접, 열변형, label-free 학습, 물리 기반 기계학습, 신경망 구성모델, 압입 시험, 잔류응력, 김명성, UNIST
og_image: /assets/img/og/label-free-gnn-surrogate-thermal-analysis-moving-heat-source.png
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
.rf-vid{max-width:100%;width:820px;border-radius:6px;display:block;margin:0 auto}
.rf-rel{font-size:.9rem;color:var(--global-text-color-light);margin:.3rem 0 0}
.rf-lang{float:right;font-size:.95rem}
</style>

<a class="rf-lang" href="/research/ai/" hreflang="en" lang="en">English</a>
<a class="rf-back" href="/ko/research/">&larr; 연구 분야</a>

<p class="rf-lead">재료 물성을 식별하고, 유한요소 해석 안에서 구성 거동을 표현하며, 과도 온도장을 유한요소 해석에 비해 매우 짧은 시간에 예측하는 기계학습 방법을 연구한다.</p>

<div class="rf-sub">
  <h2>한 번의 압입으로 재료 물성과 잔류응력 평가</h2>
  <ul>
    <li>신경망의 입력은 구형 압입 1회의 하중-깊이 곡선과 직교하는 두 방향의 잔류 압흔 형상이다.</li>
    <li>출력은 탄성계수, Voce 경화 매개변수, 면내 잔류응력 두 성분이며 동시에 구한다.</li>
    <li>하중-깊이 곡선만으로는 잔류응력과 경화를 구분할 수 없다. 압흔 형상을 추가하면 이 모호성이 해소된다.</li>
  </ul>
  <figure class="rf-fig2"><video class="rf-vid" src="/assets/video/ai_indentation.mp4" poster="/assets/video/ai_indentation_poster.jpg" autoplay muted loop playsinline preload="auto" aria-label="구형 압입, 압흔 형상, 신경망의 물성과 잔류응력 예측"></video></figure>
  <figure class="rf-fig2"><img src="/assets/img/research/v2/ai_indentation.svg" alt="압입 시험 기반 재료 물성과 잔류응력 평가">
    <figcaption>(a) 작업 흐름(곡선 형상은 개략도). (b) 두 가지 입력 구성에 대한 시험 데이터의 예측값과 참값. Kim et al., IJPVP 2026, Fig. 11을 옮겨 실었다.</figcaption></figure>
  <p class="rf-rel">관련 논문. International Journal of Pressure Vessels and Piping (2026), Journal of Applied Mechanics (2026).</p>
</div>

<div class="rf-sub">
  <h2>Haigh-Westergaard 좌표 기반 신경망 구성모델</h2>
  <ul>
    <li>feed-forward 신경망은 유한요소 사용자 재료 서브루틴 안에서 탄성 시험 응력(trial stress)과 등가 소성 변형률을 입력받아 갱신된 응력, 소성 승수, 시험 항복함수를 출력한다.</li>
    <li>응력을 Haigh-Westergaard 좌표로 표현하면 대칭성에 의해 학습 데이터가 편차 평면 전체를 고르게 포함한다. 그 결과 주응력 입력에 비해 학습 범위 밖에서의 정확도가 향상된다.</li>
  </ul>
  <figure class="rf-fig2"><img src="/assets/img/research/v2/ai_constitutive.svg" alt="Haigh-Westergaard 좌표 기반 신경망 구성모델">
    <figcaption>(a) 유한요소 솔버의 응력 갱신에서 신경망의 위치. (b) 편차 평면의 Haigh-Westergaard 좌표. 대칭성에 의해 Lode 각은 한 구간으로 제한된다.</figcaption></figure>
  <p class="rf-rel">관련 논문. Engineering Science and Technology, an International Journal (2025).</p>
</div>

<div class="rf-sub">
  <h2>이동 열원에 대한 label-free 그래프 신경망 대리모델</h2>
  <ul>
    <li>유한요소 해 없이 그래프 신경망(graph neural network, GNN) 대리모델을 학습한다. 손실은 모델 자신의 다단계 rollout에서 계산한 열전도 방정식의 weak-form 잔차이다.</li>
    <li>학습 문제에는 무작위 열원 경로와 무작위 초기 온도장을 적용하므로, 모델은 특정 사례가 아니라 열전도 자체를 학습한다.</li>
    <li>학습 영역보다 10배 큰 영역에서 최대 약 11,000 시간 단계의 rollout 동안 상대 오차가 약 1 % 수준으로 유지된다.</li>
  </ul>
  <figure class="rf-fig2"><video class="rf-vid" src="/assets/video/ai_gnn_rollout.mp4" poster="/assets/video/ai_gnn_rollout_poster.jpg" autoplay muted loop playsinline preload="auto" aria-label="3차원 보강판의 rollout. 유한요소 기준해, 데이터 손실 모델, label-free 모델"></video></figure>
  <figure class="rf-fig2"><img src="/assets/img/research/v2/ai_gnn.svg" alt="이동 열원 과도 열해석용 label-free 그래프 신경망(GNN) 대리모델. autoregressive rollout, weak-form 잔차 손실, rollout 오차, 유한요소 기준해와 비교한 온도장">
    <figcaption>(a) rollout과 label-free 학습. (b) 학습 영역의 10배 크기인 네 영역에서 rollout 동안의 상대 오차(선은 중앙값, 띠는 범위)와 두 가지 offline 학습 방식의 비교. (c) 1,809 단계 rollout 종료 시점의 온도. 유한요소 기준해와 대리모델.</figcaption></figure>
  <p class="rf-rel">관련 논문. Applied Thermal Engineering(심사 중), preprint <a href="https://doi.org/10.2139/ssrn.7511745">SSRN</a>. 코드 <a href="https://github.com/mskim4349/online-gnn-thermal-surrogate">online-gnn-thermal-surrogate</a>. 유한요소 데이터셋 생성기는 <a href="/ko/research/computational/">전산역학</a> 페이지에 있다.</p>
</div>

<div class="rf-sub">
  <h2>강 부재 열변형에 대한 그래프 신경망 대리모델</h2>
  <ul>
    <li>부재 형상, 구속된 변, 토치 경로만으로 토치가 이동하는 동안 강 부재의 가열, 항복, 변형을 가열과 냉각 전 과정에 걸쳐 시간 단계별로 예측한다.</li>
    <li>mesh의 각 edge가 자신의 국부 좌표계에서 신장, 전단, 회전을 예측하고, node가 이를 합산하여 변위를 구한다. 전역 x&ndash;y 좌표축에 의존하는 항이 없으므로 부재를 회전시켜도 결과가 유지된다.</li>
    <li>해석 결과를 label로 사용하지 않고 물리 법칙만으로 학습한다. 학습에 포함되지 않은 부재 형상에서 오차는 기존 그래프 신경망보다 수 배 낮다.</li>
  </ul>
  <figure class="rf-fig2"><img src="/assets/img/research/v2/ai_thermomech_ga.svg" alt="이동 토치로 가열되는 강 부재의 열변형에 대한 그래프 신경망(GNN) 대리모델. 입력, edge별 예측, 학습에 없던 형상에서의 오차">
    <figcaption>(a) 구속된 강 부재를 이동 토치로 가열한다. (b) 각 edge가 자신의 좌표계에서 신장, 전단, 회전을 예측한다. (c) 학습에 사용하지 않은 부재 형상에서 가열과 냉각 종료 시점의 상대 오차, 사례 평균.</figcaption></figure>
  <figure class="rf-fig2"><video class="rf-vid" src="/assets/video/ai_thermomech_3col.mp4" poster="/assets/video/ai_thermomech_3col_poster.jpg" autoplay muted loop playsinline preload="auto" aria-label="토치 가열 중 L형 부재의 변위. 유한요소 해석, 제안 신경망, 기존 신경망"></video>
    <figcaption>가열과 냉각 이력 동안 L형 부재의 변위. 유한요소 기준해, 제안 신경망, 기존 그래프 신경망을 비교하였고 각 신경망의 최대 오차를 표시하였다.</figcaption></figure>
  <p class="rf-rel">관련 발표. 대한기계학회 학술대회 (2026), 구두 발표.</p>
</div>

<script id="rf-vid-fallback">
document.querySelectorAll("video.rf-vid").forEach(function (v) {
  v.muted = true; v.setAttribute("muted", "");
  var p = v.play(); if (p && p.catch) p.catch(function () {});
  setTimeout(function () { if (v.paused) v.controls = true; }, 2500);
});
</script>
