---
layout: page
permalink: /publications/
title: Publications
description: Peer-reviewed publications listed in reverse chronological order.
nav: true
nav_order: 2
---

<style>
.publication-index { --pub-accent: #246b72; }
.publication-index .publication-toolbar {
  margin: 1.25rem 0 1.6rem;
  padding: .85rem 1rem;
  border: 1px solid var(--global-divider-color);
  border-inline-start: 3px solid var(--pub-accent);
  border-radius: .65rem;
  background: color-mix(in srgb, var(--pub-accent) 7%, var(--global-bg-color));
}
.publication-index .publication-toolbar [hidden] { display: none; }
.publication-index .publication-toolbar label { display: block; margin: 0 0 .35rem; font-weight: 650; }
.publication-index #bibsearch {
  box-sizing: border-box; width: 100%; margin: 0; padding: .55rem .7rem;
  color: var(--global-text-color); background: var(--global-bg-color);
  border: 1px solid var(--global-divider-color); border-radius: .4rem;
}
.publication-index #bibsearch:focus-visible { outline: 2px solid var(--pub-accent); outline-offset: 2px; }
.publication-index .publications h2.bibliography {
  width: fit-content; margin: 1.6rem 0 .35rem; padding: .23rem .65rem;
  border: 0; border-radius: 2rem;
  background: color-mix(in srgb, var(--pub-accent) 12%, var(--global-bg-color));
  color: var(--global-text-color); font-size: 1rem; font-weight: 750;
}
.publication-index .publications ol.bibliography > li {
  margin: 0; padding-block: 1rem;
  border-bottom: 1px solid var(--global-divider-color);
}
.publication-index .publications ol.bibliography > li:last-child { border-bottom: 0; }
.publication-index .publications .title { font-size: 1.02rem; line-height: 1.45; font-weight: 700; }
.publication-index .publications .author,
.publication-index .publications .periodical { font-size: .91rem; line-height: 1.5; }
.publication-index .publications .links { display: flex; flex-wrap: wrap; gap: .3rem; margin-top: .4rem; }
.publication-index .publications .links a.btn { margin: 0; border-radius: .4rem; }
html[data-theme="dark"] .publication-index { --pub-accent: #7bd0d3; }
</style>

<div class="publication-index">
{% if site.bib_search %}
<div class="publication-toolbar">
  <label for="bibsearch">Search publications</label>
  {% include bib_search.liquid %}
</div>
{% endif %}

<div class="publications">

{% bibliography %}

</div>
</div>
