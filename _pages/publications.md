---
layout: page
permalink: /publications/
title: Publications
description: 
nav: true
nav_order: 2
seo_title: "Publications | Myungsung Kim (김명성), UNIST"
seo_description: "Journal articles and preprints by Myungsung Kim (김명성) on cryogenic and hydrogen fracture testing, damage and fracture mechanics, and machine learning for solid mechanics and thermal analysis."
last_modified_at: 2026-12-13
---

<h2 class="pub-section">Journal Articles (SCIE)</h2>
<div class="publications">

{% bibliography --query @*[korean=false] %}

</div>

<h2 class="pub-section">Korean Journal Articles</h2>
<div class="publications">

{% bibliography --query @*[korean=true] %}

</div>

<h2 class="pub-section">Under Review &amp; In Preparation</h2>
<div class="publications publications-unnumbered">

{% bibliography --query @*[preprint=true] %}

</div>
