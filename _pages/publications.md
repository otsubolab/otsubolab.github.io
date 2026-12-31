---
layout: page
permalink: /publications/
title: publications
description:
nav: true
nav_order: 2
---

<h2 class="pub-type">refereed</h2>

<div class="publications">

{% bibliography --query @*[refereed=yes]* %}

</div>

<h2 class="pub-type">non-refereed</h2>

<div class="publications">

{% bibliography --query @*[refereed=no]* %}

</div>

<style>
.pub-type { font-size: 1.6rem; margin: 1rem 0 1.5rem; }
.publications + .pub-type { margin-top: 4rem; }
@media (max-width: 575px) { .publications .abbr figure { max-width: 130px; } }
</style>
