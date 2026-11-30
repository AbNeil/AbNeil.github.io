---
layout: about
title: About
permalink: /
subtitle: <a class='about-affiliation setu-affiliation' href='https://www.setu.ie/'><img class='setu-brand-logo' src='/assets/img/setu-logo-white.png' alt='SETU logo'> <span>South East Technological University</span></a>

profile:
  align: right
  image: profile-ati-2026-clean.jpeg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p><strong>Email:</strong> <a href="mailto:abdul.wahid@setu.ie">abdul.wahid@setu.ie</a></p>
    <p><strong>Address:</strong> <em>Room No. 3, Portacabin, West Campus, Carriganore, County Waterford, X91 XD96, Ireland</em></p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

event_gallery:
  enabled: true
  title: Moments Caught in Time
  images:
    - path: /assets/img/ati-data-study-group-2026-group.jpg
      alt: Data Study Group participants at The Alan Turing Institute
      caption: Data Study Group participants at The Alan Turing Institute, September 2026.
    - path: /assets/img/ati-data-study-group-2026-abdul.jpeg
      alt: Abdul Wahid at The Alan Turing Institute
      caption: At The Alan Turing Institute during the September 2026 Data Study Group.

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<style>
.profile img {
  aspect-ratio: 1 / 1;
  border-radius: 50% !important;
  object-fit: cover;
  object-position: center;
}

.about-affiliation,
.about-social-link,
.profile .more-info a {
  color: #173f5f !important;
  font-weight: 700;
}

.about-affiliation:hover,
.about-social-link:hover,
.profile .more-info a:hover {
  color: #0b2942 !important;
}

.about-social-links {
  align-items: center;
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
  line-height: 1.5;
  margin-top: 1rem;
}

.about-social-link {
  align-items: center;
  border-bottom: 2px solid rgba(23, 63, 95, 0.25);
  display: inline-flex;
  gap: 0.35rem;
  line-height: 1.5;
  min-height: 1.5rem;
  padding: 0 0.2rem;
  text-decoration: none;
  vertical-align: middle;
}

.about-social-link i {
  display: inline-block;
  flex: 0 0 1rem;
  font-size: 0.95rem;
  line-height: 1;
  text-align: center;
  width: 1rem;
}

.about-social-link:hover {
  border-bottom-color: #173f5f;
  text-decoration: none;
}

.news .table {
  --bs-table-color: var(--global-text-color);
  color: var(--global-text-color);
}

.news .table > :not(caption) > * > * {
  color: var(--global-text-color);
}

.event-gallery {
  display: grid;
  grid-template-columns: minmax(0, 2fr) minmax(220px, 1fr);
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.event-gallery figure {
  margin: 0;
}

.event-gallery img {
  border-radius: 0.35rem;
  display: block;
  height: auto;
  width: 100%;
}

.event-gallery figcaption {
  color: var(--global-text-color-light);
  font-size: 0.85rem;
  line-height: 1.4;
  margin-top: 0.5rem;
}

@media (max-width: 767px) {
  .event-gallery {
    grid-template-columns: 1fr;
  }
}

.career-timeline { clear: both; padding-top: 1.5rem; margin-bottom: 2rem; }
#career-timeline-title { font-weight: 750; }
.career-timeline-note { color: var(--global-text-color-light); font-size: .84rem; margin: .25rem 0 1.3rem; }
.career-map { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); grid-template-rows: auto 54px auto; gap: 0 .8rem; position: relative; }
.career-map::before { content: ""; grid-column: 1 / -1; grid-row: 2; align-self: center; height: 5px; border-radius: 5px; background: linear-gradient(90deg,#725f8a,#3577a3,#557b4e,#234e75); margin: 0 8%; z-index: 0; }
.career-year-group { display: contents; }
.career-year { grid-column: var(--milestone-column); grid-row: 2; align-self: center; justify-self: center; background: var(--year-color); color: #fff; border: 3px solid var(--global-bg-color,#fff); font-size: .94rem; font-weight: 750; padding: .35rem .8rem; border-radius: 24px; z-index: 1; box-shadow: 0 0 0 1px var(--year-color); }
.career-side { grid-column: var(--milestone-column); display: flex; flex-direction: column; gap: .55rem; position: relative; min-width: 0; }
.career-above { grid-row: 1; align-self: end; padding-bottom: 14px; }
.career-below { grid-row: 3; align-self: start; padding-top: 14px; }
.career-side:not(:empty)::before { content: ""; position: absolute; left: 50%; border-left: 2px dotted var(--year-color); height: 20px; }
.career-above::before { bottom: -6px; }
.career-below::before { top: -6px; }
.career-node { display: flex; flex-direction: column; align-items: center; gap: .4rem; text-align: center; padding: .7rem .55rem; border: 1px solid var(--global-divider-color,#cbd5e1); border-top: 3px solid var(--career-accent); border-radius: 9px; background: var(--global-card-bg-color,#f5f6f7); background-image: linear-gradient(color-mix(in srgb,var(--career-accent) 8%,transparent),color-mix(in srgb,var(--career-accent) 8%,transparent)); min-width: 0; }
.career-node .career-mark { flex: 0 0 58px; width: 58px; height: 58px; aspect-ratio: 1; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 1px solid var(--career-accent); border-radius: 50%; background: var(--career-accent); color: #fff; font-size: .65rem; font-weight: 800; }
.career-node .career-logo { background: #fff; border: 1px solid rgba(100,116,139,.24); padding: 7px; overflow: hidden; }
.career-logo img { display: block; width: 100%; height: 100%; object-fit: contain; }
.career-node .career-logo-setu { background: #173f5f; border-color: #173f5f; }
.career-content { min-width: 0; width: 100%; }
.career-date { color: var(--global-text-color-light); font-size: .74rem; font-weight: 600; }
.career-role { font-size: .89rem; line-height: 1.35; font-weight: 700; color: var(--global-text-color); margin: .25rem 0; }
.career-org { font-size: .78rem; line-height: 1.4; overflow-wrap: anywhere; color: var(--global-text-color); }
.career-status { display: inline-block; font-size: .62rem; font-weight: 700; padding: .1rem .35rem; border-radius: 10px; background: #dce8e4; color: #245646; }
.career-details { text-align: left; font-size: .76rem; margin-top: .45rem; }
.career-details summary { cursor: pointer; color: var(--global-text-color-light); text-align: center; }
.career-details p { margin: .35rem 0 0; color: var(--global-text-color); }
@media(max-width: 767px) {
  .career-map { display: block; padding-left: 1.1rem; border-left: 3px solid #9cabb7; margin-left: .6rem; }
  .career-map::before { display: none; }
  .career-year-group { display: flex; flex-direction: column; gap: .65rem; margin-bottom: 1.15rem; }
  .career-year { align-self: flex-start; order: -1; margin-left: -1.85rem; }
  .career-side { padding: 0; }
  .career-side:empty, .career-side::before { display: none; }
  .career-node { flex-direction: row; align-items: flex-start; text-align: left; padding: .8rem; border-top: 1px solid var(--global-divider-color,#cbd5e1); border-left: 3px solid var(--career-accent); gap: .7rem; }
  .career-details summary { text-align: left; }
}


.news .table, .news .table > :not(caption) > * > * { color: var(--global-text-color); }
.news .table td { opacity: .88; }
.news .table th { font-size: .85rem; font-weight: 600; opacity: .85; }
.news-heading { font-weight: 700; color: var(--global-text-color); }

.setu-affiliation { display:inline-flex; align-items:center; flex-wrap:wrap; gap:.65rem; }
.setu-brand-logo { width:108px; height:auto; padding:6px 8px; border-radius:5px; background:#173f5f; box-sizing:content-box; }
@media(max-width:575px) { .setu-brand-logo { width:92px; } }

.about-research,.about-glance { clear:both; margin:1.3rem 0 1.5rem; }
.about-research h2,.about-glance h2 { font-weight:750; font-size:1.35rem; margin:0 0 .8rem; }
.research-tags { display:flex; flex-wrap:wrap; gap:.5rem; }
.research-tag { display:inline-flex; align-items:center; border:1px solid color-mix(in srgb,var(--interest) 50%,transparent); border-radius:20px; padding:.36rem .75rem; background:color-mix(in srgb,var(--interest) 13%,transparent); color:var(--global-text-color); font-weight:650; font-size:.82rem; transition:transform .18s,background .18s; }
.research-tag:hover { transform:translateY(-2px); background:color-mix(in srgb,var(--interest) 25%,transparent); color:var(--global-text-color); text-decoration:none; }
.glance-grid { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:.65rem; }
.glance-card { min-width:0; display:flex; flex-direction:column; justify-content:center; gap:.4rem; padding:.85rem .65rem; text-align:center; border:1px solid var(--global-divider-color,#cbd5e1); border-top:3px solid var(--glance); border-radius:8px; background:color-mix(in srgb,var(--glance) 10%,var(--global-bg-color)); color:var(--global-text-color); transition:transform .18s; }
.glance-card strong { font-size:1.7rem; line-height:1.2; font-weight:750; color:var(--global-text-color); }
.glance-card span { font-size:.76rem; font-weight:600; line-height:1.35; }
.glance-card:hover { transform:translateY(-3px); text-decoration:none; color:var(--global-text-color); }
.profile .more-info em { font-style:italic; }
@media(max-width:575px) { .glance-grid { grid-template-columns:repeat(2,minmax(0,1fr)); } }
@media(prefers-reduced-motion:reduce) { .research-tag,.glance-card { transition:none; } }
</style>

I am a Lecturer Above the Bar in Computer Science at South East Technological University (SETU), Ireland, and a Visiting Lecturer at Nanjing University of Information Science and Technology (NUIST), China.

My research focuses on trustworthy AI, exploring large language models, knowledge graphs, semantic ontologies, counterfactual reasoning and prediction markets, with an emphasis on factual accuracy and reliability.

Previously, I worked with the University of Galway's Institute for Data and AI Research (formerly the Data Science Institute), Fidelity Investments, Huawei Research Ireland, Zerve AI and Jeonbuk National University. I have also collaborated with The Alan Turing Institute on AI-enabled maritime safety research.

<p class="about-social-links"><span>You can find me on</span><a class="about-social-link" href="https://x.com/K_Neeil"><i class="fa-brands fa-x-twitter" aria-hidden="true"></i><span>X</span></a><span>and</span><a class="about-social-link" href="https://www.linkedin.com/in/abdul-wahid-a5a91368/"><i class="fa-brands fa-linkedin" aria-hidden="true"></i><span>LinkedIn</span></a><span>.</span></p>

<section class="about-research" aria-labelledby="research-interests-title">
<h2 id="research-interests-title">Research Interests</h2>
<div class="research-tags"><a href="/research-map/" style="--interest:#315d8c" class="research-tag">Large Language Models</a><a href="/research-map/" style="--interest:#337b76" class="research-tag">Knowledge Graphs</a><a href="/research-map/" style="--interest:#735b9b" class="research-tag">Semantic Ontologies</a><a href="/research-map/" style="--interest:#a34d55" class="research-tag">Trustworthy AI</a><a href="/research-map/" style="--interest:#967033" class="research-tag">Counterfactual Reasoning</a><a href="/research-map/" style="--interest:#557b4e" class="research-tag">Prediction Markets</a><a href="/research-map/" style="--interest:#725f8a" class="research-tag">Generalisable Machine Ethics</a></div>
</section>

<section class="career-timeline" aria-labelledby="career-timeline-title">
<h2 id="career-timeline-title">Career &amp; Research Timeline</h2>
<p class="career-timeline-note">Milestones grouped by starting year; individual dates show the duration of each appointment.</p>
<div class="career-map">
<div class="career-year-group" style="--milestone-column:1;--year-color:#725f8a"><div class="career-year">2017</div><div class="career-side career-above"><article class="career-node" style="--career-accent:#725f8a"><span class="career-mark career-logo" aria-hidden="true"><img src="/assets/img/education-jeonbuk.png" alt="" loading="lazy"></span><div class="career-content"><div class="career-date">Mar 2017 – Jun 2019</div><div class="career-role">Associate Researcher</div><div class="career-org"><a href="https://www.jbnu.ac.kr/en/">Jeonbuk National University · South Korea</a></div><details class="career-details"><summary>Research &amp; activities</summary><p>Computer vision research.</p></details></div></article></div><div class="career-side career-below"></div></div>
<div class="career-year-group" style="--milestone-column:2;--year-color:#3577a3"><div class="career-year">2022</div><div class="career-side career-above"><article class="career-node" style="--career-accent:#a34d55"><span class="career-mark career-logo" aria-hidden="true"><img src="/assets/img/career-huawei.svg" alt="" loading="lazy"></span><div class="career-content"><div class="career-date">Jan 2022 – Aug 2022</div><div class="career-role">Research Intern</div><div class="career-org">Huawei Research Ireland</div><details class="career-details"><summary>Research &amp; activities</summary><p>Digital twin research and cloud network simulation.</p></details></div></article></div><div class="career-side career-below"><article class="career-node" style="--career-accent:#3577a3"><span class="career-mark career-logo" aria-hidden="true"><img src="/assets/img/career-zerve.svg" alt="" loading="lazy"></span><div class="career-content"><div class="career-date">Sept 2022 – Jul 2023</div><div class="career-role">Data Scientist</div><div class="career-org">Zerve AI · Ireland</div><details class="career-details"><summary>Research &amp; activities</summary><p>Applied machine learning and predictive analytics.</p></details></div></article></div></div>
<div class="career-year-group" style="--milestone-column:3;--year-color:#557b4e"><div class="career-year">2024</div><div class="career-side career-above"><article class="career-node" style="--career-accent:#557b4e"><span class="career-mark career-logo" aria-hidden="true"><img src="/assets/img/education-galway-round.png" alt="" loading="lazy"></span><div class="career-content"><div class="career-date">Jan 2024 – Aug 2026</div><div class="career-role">Postdoctoral Researcher</div><div class="career-org"><a href="https://www.universityofgalway.ie/dsi/">Institute for Data and AI Research (formerly DSI), University of Galway · Ireland</a></div><details class="career-details"><summary>Research &amp; activities</summary><p>AI, knowledge graphs and e-governance research.</p></details></div></article></div><div class="career-side career-below"><article class="career-node" style="--career-accent:#967033"><span class="career-mark career-logo" aria-hidden="true"><img src="/assets/img/career-fidelity.png" alt="" loading="lazy"></span><div class="career-content"><div class="career-date">Jan 2024 – Nov 2026</div><div class="career-role">Research Ireland Industry Fellow</div><div class="career-org">Fidelity Investments · Ireland</div><details class="career-details"><summary>Research &amp; activities</summary><p>Factual precision in language models using counterfactual reasoning and knowledge graphs.</p></details></div></article></div></div>
<div class="career-year-group" style="--milestone-column:4;--year-color:#234e75"><div class="career-year">2026</div><div class="career-side career-above"><article class="career-node" style="--career-accent:#234e75"><span class="career-mark career-logo career-logo-setu" aria-hidden="true"><img src="/assets/img/setu-logo-white.png" alt="" loading="lazy"></span><div class="career-content"><div class="career-date">Sept 2026 – Present <span class="career-status">Current</span></div><div class="career-role">Lecturer Above the Bar</div><div class="career-org"><a href="https://www.setu.ie/">South East Technological University · Ireland</a></div><details class="career-details"><summary>Research &amp; activities</summary><p>Computer Science teaching and applied AI research.</p></details></div></article></div><div class="career-side career-below"><article class="career-node" style="--career-accent:#735b9b"><span class="career-mark" aria-hidden="true">ATI</span><div class="career-content"><div class="career-date">Sept 2026</div><div class="career-role">Data Study Group</div><div class="career-org">The Alan Turing Institute · UK</div><details class="career-details"><summary>Research &amp; activities</summary><p>AI-enabled analysis of maritime incident reports and recurring causal factors.</p></details></div></article><article class="career-node" style="--career-accent:#337b76"><span class="career-mark career-logo" aria-hidden="true"><img src="/assets/img/career-nuist.png" alt="" loading="lazy"></span><div class="career-content"><div class="career-date">23 Oct – 16 Dec 2026 <span class="career-status">Current</span></div><div class="career-role">Visiting Lecturer</div><div class="career-org"><a href="https://en.nuist.edu.cn/mainm.htm">Nanjing University of Information Science and Technology · China</a></div><details class="career-details"><summary>Research &amp; activities</summary><p>Teaching Developer Operations, Network and System Security, and Distributed Systems.</p></details></div></article></div></div>
</div>
</section>
