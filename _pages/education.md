---
layout: page
title: Education
permalink: /education/
nav: true
nav_order: 6
_styles: |
  .post-header { display: none; }
---


<style>
.study-story{--ink:#246b72;--rail:var(--global-divider-color,#d0d5da);margin:2rem 0 3rem;padding:clamp(1rem,3vw,2rem);border:1px solid var(--rail);border-radius:1.25rem;background:color-mix(in srgb,var(--ink) 5%,var(--global-bg-color,#fff))}
.study-story h1{font-size:clamp(1.8rem,4vw,2.6rem);font-weight:750;letter-spacing:-.04em}
.study-story .study-kicker{font-size:.8rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase}
.study-route{display:flex;flex-wrap:wrap;gap:.5rem;list-style:none;padding:0;margin:1.2rem 0}
.study-route button,.study-play{border:1px solid var(--rail);border-radius:1.5rem;padding:.45rem .8rem;background:var(--global-bg-color,#fff);color:var(--global-text-color,#222);font:inherit;cursor:pointer}
.study-route button[aria-current="step"],.study-play{background:var(--ink);border-color:var(--ink);color:#fff}
.study-stage{border-inline-start:4px solid var(--ink);padding:.5rem 0 .5rem 1rem;margin:1rem 0;min-height:6rem}
.study-stage h2{font-size:1.1rem;font-weight:450;font-style:italic;margin:.15rem 0}
.study-stage p{margin:0}
.study-stage{display:flex;align-items:center;gap:1rem;flex-wrap:wrap}
.study-stage-copy{flex:1;min-width:12rem}
.study-stage-media{width:clamp(5rem,22vw,12rem);height:6rem;object-fit:contain;border-radius:.35rem}
.study-stage-media[hidden]{display:none}
.study-controls{display:flex;align-items:center;gap:.8rem;flex-wrap:wrap}
.study-controls input{accent-color:var(--ink);flex:1;min-width:10rem}
.study-note{font-size:.85rem}
.study-score{margin:1rem 0;padding:.65rem 0;border-block:1px solid var(--rail);font-size:1rem;line-height:1.55}
.study-score > strong{font-size:1.35rem;font-variant-numeric:tabular-nums}
.study-story button:focus-visible,.study-story input:focus-visible{outline:2px solid var(--global-text-color,#222);outline-offset:3px}
.study-story [hidden]{display:none}
@media(prefers-reduced-motion:no-preference){.study-stage.study-step-in{animation:study-reveal 260ms ease-out}@keyframes study-reveal{from{opacity:.35;transform:translateY(4px)}to{opacity:1;transform:none}}}

.study-atlas { margin: 1.15rem 0; border: 1px solid var(--rail); border-radius: 1rem; overflow: hidden; background: var(--global-bg-color,#fff); }
.study-atlas-label { display:flex; justify-content:space-between; gap:.45rem 1rem; flex-wrap:wrap; padding:.7rem 1rem 0; }
.study-atlas-label span { font-size:.8rem; }
#study-atlas { display:block; width:100%; height:auto; }
#study-map-tiles { opacity:.83; pointer-events:none; }
html[data-theme="dark"] #study-map-tiles { opacity:.52; }
.study-map-credit { text-align:right; padding:0 .65rem .35rem; font-size:.73rem; }
.study-stop text { paint-order:stroke; stroke:var(--global-bg-color,#fff); stroke-width:3px; stroke-linejoin:round; }
.study-trail-base,.study-trail-done { fill:none; stroke-width:3; stroke-linecap:round; }
.study-trail-base { stroke:currentColor; opacity:.26; stroke-dasharray:1 7; }
.study-trail-done { stroke:#3a9496; }
.study-stop circle { fill:var(--global-bg-color,#fff); stroke:#3a9496; stroke-width:1.3; }
.study-stop.active circle { stroke-width:3; fill:color-mix(in srgb,#3a9496 16%,var(--global-bg-color,#fff)); }
.study-stop text { fill:currentColor; text-anchor:middle; font-size:14px; font-weight:450; font-style:italic; }
.study-stop .study-place { font-size:12px; font-weight:400; font-style:normal; }
.study-stop use { color: #246b72; }
.study-stop.active use { color: #a45d19; }
html[data-theme="dark"] .study-stop use { color:#82d0cf; }
html[data-theme="dark"] .study-stop.active use { color:#f3bd78; }
.study-moving-dot { fill:#d69331; stroke:var(--global-bg-color,#fff); stroke-width:3; }
@media(prefers-reduced-motion:no-preference) { #study-traveller { transition:transform .35s ease; } .study-trail-done { transition:stroke-dasharray .35s ease; } }
.study-duration { display:flex; height:.55rem; border-radius:10px; overflow:hidden; border:1px solid var(--rail); margin:.8rem 0 .3rem; }
.study-duration span { flex:var(--years) 1 0; background:var(--tone,#3a9496); }
.study-duration .study-gap { background:var(--rail); }
</style>

<section class="study-story" aria-labelledby="study-story-title">
  <p class="study-kicker">India · South Korea · Ireland</p>
  <h1 id="study-story-title">My education journey</h1>
  <p>From school to university.</p>
  <div id="study-interactive" hidden>
    <div class="study-atlas">
      <div class="study-atlas-label"><strong>From Srinagar to Galway</strong><span>Map backdrop: <span id="study-map-place">Srinagar</span> · route not to scale</span></div>
      <svg id="study-atlas" viewBox="0 0 622 210" role="img" aria-label="A route connecting five education milestones in Srinagar, Jammu, South Korea and Ireland">
        <defs>
          <pattern id="study-grid" width="24" height="24" patternUnits="userSpaceOnUse"><path d="M24 0H0V24" fill="none" stroke="currentColor" opacity=".09"/></pattern>
          <symbol id="study-icon-school" viewBox="0 0 24 24"><path d="M3 10 12 4l9 6M5 9v11h14V9M10 20v-5h4v5M8 12h.01m8 0h.01" fill="none" stroke="currentColor" stroke-width="1.65" stroke-linecap="round" stroke-linejoin="round"/></symbol>
          <symbol id="study-icon-book" viewBox="0 0 24 24"><path d="M12 6v14M12 7C9 5 6 5 3 6v12c3-1 6-1 9 1 3-2 6-2 9-1V6c-3-1-6-1-9 1Z" fill="none" stroke="currentColor" stroke-width="1.65" stroke-linecap="round" stroke-linejoin="round"/></symbol>
          <symbol id="study-icon-engineering" viewBox="0 0 24 24"><path d="M8 3v3m8-3v3M8 18v3m8-3v3M3 8h3m-3 8h3m12-8h3m-3 8h3M6 6h12v12H6zM10 10h4v4h-4z" fill="none" stroke="currentColor" stroke-width="1.65" stroke-linecap="round" stroke-linejoin="round"/></symbol>
          <symbol id="study-icon-masters" viewBox="0 0 24 24"><path d="M2 9l10-5 10 5-10 5L2 9Zm4 2v5c4 3 8 3 12 0v-5m4-2v7" fill="none" stroke="currentColor" stroke-width="1.65" stroke-linecap="round" stroke-linejoin="round"/></symbol>
          <symbol id="study-icon-research" viewBox="0 0 24 24"><path d="M10 4h4m-3 0v6l-4 7a2 2 0 0 0 2 3h6a2 2 0 0 0 2-3l-4-7V4M9 15h6" fill="none" stroke="currentColor" stroke-width="1.65" stroke-linecap="round" stroke-linejoin="round"/></symbol>
        </defs>
        <g id="study-map-tiles" aria-hidden="true"></g>

        <rect width="622" height="210" rx="16" fill="url(#study-grid)"/>
        <path class="study-trail-base" d="M65 128 Q119 61 188 94"/><path class="study-trail-done" d="M65 128 Q119 61 188 94" pathLength="1" stroke-dasharray="0 1"/>
        <path class="study-trail-base" d="M188 94 Q247 60 311 134"/><path class="study-trail-done" d="M188 94 Q247 60 311 134" pathLength="1" stroke-dasharray="0 1"/>
        <path class="study-trail-base" d="M311 134 Q367 35 434 69"/><path class="study-trail-done" d="M311 134 Q367 35 434 69" pathLength="1" stroke-dasharray="0 1"/>
        <path class="study-trail-base" d="M434 69 Q506 25 557 106"/><path class="study-trail-done" d="M434 69 Q506 25 557 106" pathLength="1" stroke-dasharray="0 1"/>
        <g class="study-stop"><circle cx="65" cy="128" r="17"/><svg x="54" y="117" width="22" height="22" viewBox="36 26 136 132" overflow="hidden"><image href="{{ '/assets/img/education-burn-hall.webp' | relative_url }}" width="655" height="439"/></svg><text x="65" y="166">Burn Hall</text><text class="study-place" x="65" y="184">Srinagar</text></g>
        <g class="study-stop"><circle cx="188" cy="94" r="17"/><image href="{{ '/assets/img/education-imi.webp' | relative_url }}" x="177" y="83" width="22" height="22" preserveAspectRatio="xMidYMid meet"/><text x="188" y="132">IMI</text><text class="study-place" x="188" y="150">Srinagar</text></g>
        <g class="study-stop"><circle cx="311" cy="134" r="17"/><image href="{{ '/assets/img/education-bgsbu.png' | relative_url }}" x="300" y="123" width="22" height="22" preserveAspectRatio="xMidYMid meet"/><text x="311" y="172">BGSBU</text><text class="study-place" x="311" y="190">Jammu</text></g>
        <g class="study-stop"><circle cx="434" cy="69" r="17"/><image href="{{ '/assets/img/education-jeonbuk.png' | relative_url }}" x="423" y="58" width="22" height="22" preserveAspectRatio="xMidYMid meet"/><text x="434" y="107">Chonbuk</text><text class="study-place" x="434" y="125">South Korea</text></g>
        <g class="study-stop"><circle cx="557" cy="106" r="17"/><image href="{{ '/assets/img/education-galway-crest.webp' | relative_url }}" x="546" y="95" width="22" height="22" preserveAspectRatio="xMidYMid meet"/><text x="557" y="144">Galway</text><text class="study-place" x="557" y="162">Ireland</text></g>
        <g id="study-traveller" style="transform:translate(65px,128px)"><defs><clipPath id="study-portrait-clip"><circle cy="-21" r="17"/></clipPath></defs><path d="M0 0V-5" stroke="#ad6c1e" stroke-width="2"/><circle cy="-21" r="19" fill="#ad6c1e"/><image href="{{ '/assets/img/profile-ati-2026-clean.jpeg' | relative_url }}" x="-17" y="-38" width="34" height="34" preserveAspectRatio="xMidYMid slice" clip-path="url(#study-portrait-clip)"/><circle r="4" class="study-moving-dot"/></g>
      </svg>
      <div class="study-map-credit">© <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a></div>
    </div>
    <ol class="study-route" aria-label="Jump to a milestone">
      <li><button type="button" data-year="1991">School</button></li>
      <li><button type="button" data-year="2004">Higher secondary</button></li>
      <li><button type="button" data-year="2008">Engineering</button></li>
      <li><button type="button" data-year="2014">Master’s</button></li>
      <li><button type="button" data-year="2019">PhD</button></li>
    </ol>
    <div class="study-stage" id="study-stage">
      <div class="study-stage-copy">
      <p id="study-period"></p>
      <h2 id="study-institution"></h2>
      <p id="study-location"></p>
      </div>
      <img id="study-media" class="study-stage-media" alt="" hidden>
    </div>
    <div class="study-controls">
      <button type="button" class="study-play" id="study-play">Play journey</button>
      <label for="study-year">Year</label>
      <input id="study-year" type="range" min="1991" max="2023" value="1991" step="1">
      <output id="study-year-value" for="study-year">1991</output>
    </div>
    <div class="study-duration" role="img" aria-label="Education periods total 25 years; gaps between programmes total seven years">
      <span style="--years:13;--tone:#35898b"></span><span style="--years:2;--tone:#5975a9"></span><span class="study-gap" style="--years:2"></span><span style="--years:4;--tone:#735b9b"></span><span class="study-gap" style="--years:2"></span><span style="--years:2;--tone:#a46350"></span><span class="study-gap" style="--years:3"></span><span style="--years:4;--tone:#397255"></span>
    </div>
    <p class="study-note">1991–2023 · Colour shows time in education; grey shows gaps between programmes.</p>
    <p class="study-score"><strong id="study-total"></strong> <span>years in education</span> <span aria-hidden="true">·</span> <strong id="study-share"></strong> <span>of my <strong id="study-age"></strong> years</span></p>
  </div>
  <p><strong>25 years</strong> across five stages.</p>
  <details>
    <summary>Milestones</summary>
    <ol>
      <li>1991–2004: Burn Hall School, Srinagar, Kashmir</li>
      <li>2004–2006: Higher secondary at IMI, Srinagar, Kashmir</li>
      <li>2008–2012: Engineering at Baba Ghulam Shah Badshah University, Jammu, India</li>
      <li>2014–2016: Master’s at Chonbuk National University, South Korea</li>
      <li>2019–2023: PhD studies at the University of Galway, Ireland</li>
    </ol>
  </details>
</section>

<script>
(() => {
  const milestones = [
    [1991, 2004, 'Burn Hall School', 'School · Srinagar, Kashmir'],
    [2004, 2006, 'IMI', 'Higher secondary · Srinagar, Kashmir'],
    [2008, 2012, 'Baba Ghulam Shah Badshah University', 'Engineering · Jammu, India'],
    [2014, 2016, 'Chonbuk National University', 'Master’s · South Korea'],
    [2019, 2023, 'University of Galway', 'PhD studies · Galway, Ireland']
  ];
  const get = (id) => document.getElementById('study-' + id);
  const slider = get('year');
  const play = get('play');
  const stage = get('stage');
  const buttons = [...get('interactive').querySelectorAll('[data-year]')];

  const trails = [...get('atlas').querySelectorAll('.study-trail-done')];
  const stops = [...get('atlas').querySelectorAll('.study-stop')];
  const travel = [[2003, 2004], [2006, 2008], [2012, 2014], [2016, 2019]];
  const maps = [
    ['Srinagar', 34.0837, 74.7973, 8],
    ['Srinagar', 34.0837, 74.7973, 8],
    ['Jammu', 32.7266, 74.8570, 8],
    ['Jeonju, South Korea', 35.8242, 127.1480, 9],
    ['Galway, Ireland', 53.2707, -9.0568, 9]
  ];
  let currentMap;
  function showMap(year) {
    const stageIndex = milestones.reduce((found, [start], i) => year >= start ? i : found, 0);
    const [place, lat, lon, zoom] = maps[stageIndex];
    if (currentMap === place) return;
    currentMap = place;
    get('map-place').textContent = place;
    const layer = get('map-tiles');
    layer.replaceChildren();
    const scale = 2 ** zoom;
    const phi = lat * Math.PI / 180;
    const left = (lon + 180) / 360 * scale * 256 - 311;
    const top = (1 - Math.asinh(Math.tan(phi)) / Math.PI) / 2 * scale * 256 - 105;
    for (let x = Math.floor(left / 256); x * 256 < left + 622; x++) {
      for (let y = Math.floor(top / 256); y * 256 < top + 210; y++) {
        const tile = document.createElementNS('http://www.w3.org/2000/svg', 'image');
        tile.setAttribute('x', x * 256 - left);
        tile.setAttribute('y', y * 256 - top);
        tile.setAttribute('width', 256);
        tile.setAttribute('height', 256);
        tile.setAttribute('href', 'https://tile.openstreetmap.org/' + zoom + '/' + x + '/' + y + '.png');
        layer.append(tile);
      }
    }
  }
  function drawRoute(year, index) {
    showMap(year);
    let point = trails[0].getPointAtLength(0);
    trails.forEach((trail, i) => {
      const [start, end] = travel[i];
      const fraction = Math.max(0, Math.min(1, (year - start) / (end - start)));
      trail.setAttribute('stroke-dasharray', fraction + ' 1');
      if (fraction > 0) point = trail.getPointAtLength(fraction * trail.getTotalLength());
    });
    get('traveller').style.transform = 'translate(' + point.x + 'px,' + point.y + 'px)';
    stops.forEach((stop, i) => stop.classList.toggle('active', i === index));
  }
  const today = new Date();
  const beforeBirthday = today.getMonth() < 7 || (today.getMonth() === 7 && today.getDate() < 23);
  const currentAge = today.getFullYear() - 1988 - Number(beforeBirthday);
  let timer = null;
  const stageMedia = [
    ["{{ '/assets/img/education-burn-hall.webp' | relative_url }}", "Burn Hall School and its crest"],
    ["{{ '/assets/img/education-imi.webp' | relative_url }}", "IMI crest"],
    ["{{ '/assets/img/education-bgsbu.png' | relative_url }}", "Baba Ghulam Shah Badshah University crest"],
    ["{{ '/assets/img/education-chonbuk-gate.webp' | relative_url }}", "Chonbuk National University entrance gate"],
    ["{{ '/assets/img/education-galway-crest.webp' | relative_url }}", "University of Galway crest"]
  ];
  let lastStage;
  function render() {
    const year = Number(slider.value);
    const index = milestones.reduce((found, [start, end], i) => year >= start && year <= end ? i : found, -1);
    drawRoute(year, index);
    const milestone = milestones[index];
    const age = year - 1988;
    const total = milestones.reduce((sum, [start, end]) => sum + Math.max(0, Math.min(year, end) - start), 0);
    get('year-value').textContent = year;
    slider.setAttribute('aria-valuetext', year + ', age ' + age);
    get('age').textContent = currentAge;
    get('total').textContent = total;
    get('share').textContent = Math.round(total / currentAge * 100) + '%';
    if (lastStage !== index) {
      lastStage = index;
      const media = get('media');
      media.hidden = index < 0;
      if (index >= 0) {
        const [src, alt] = stageMedia[index];
        media.src = src;
        media.alt = alt;
      }
      get('period').textContent = milestone ? milestone[0] + '–' + milestone[1] : 'Between programmes';
      get('institution').textContent = milestone ? milestone[2] : 'Between education milestones';
      get('location').textContent = milestone ? milestone[3] : 'The education total stays unchanged during gaps.';
      stage.classList.remove('study-step-in');
      requestAnimationFrame(() => stage.classList.add('study-step-in'));
    }
    buttons.forEach((button, i) => {
      if (i === index) button.setAttribute('aria-current', 'step');
      else button.removeAttribute('aria-current');
    });
  }
  function pause() {
    clearInterval(timer);
    timer = null;
    play.textContent = slider.value === slider.max ? 'Replay journey' : 'Play journey';
  }
  slider.addEventListener('input', () => { pause(); render(); });
  buttons.forEach((button) => button.addEventListener('click', () => { slider.value = button.dataset.year; pause(); render(); }));
  play.addEventListener('click', () => {
    if (timer !== null) { pause(); return; }
    if (slider.value === slider.max) { slider.value = slider.min; render(); }
    play.textContent = 'Pause journey';
    timer = setInterval(() => {
      slider.value = Number(slider.value) + 1;
      render();
      if (slider.value === slider.max) pause();
    }, 430);
  });
  render();
  get('interactive').hidden = false;
})();
</script>

<h2 class="mt-4">Qualifications</h2>

<style>
.edu-journey { max-width:980px; margin:2rem auto 3rem; }
.edu-timeline { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); grid-template-rows:auto 46px auto; column-gap:1.25rem; position:relative; list-style:none; padding:0; margin:0; }
.edu-ribbon { grid-row:2; grid-column:1 / -1; align-self:stretch; display:flex; justify-content:center; align-items:center; border-radius:5px; background:linear-gradient(100deg,#233f5b,#376c79 52%,#733d65); color:white; font-size:.95rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase; box-shadow:0 3px 10px rgba(20,40,60,.15); z-index:2; }
.edu-milestone { display:flex; flex-direction:column; align-items:center; text-align:center; position:relative; min-width:0; gap:.55rem; grid-column:var(--col); }
.edu-milestone:nth-child(odd) { grid-row:1; align-self:end; padding-bottom:0; }
.edu-milestone:nth-child(even) { grid-row:3; align-self:start; }
.edu-milestone:nth-child(even) .edu-logo { order:-1; border-radius:0 0 75px 75px; }
.edu-text { width:100%; max-width:275px; padding:0 .35rem; }
.edu-year { color:var(--global-text-color); font-size:1.45rem; font-weight:800; letter-spacing:.02em; line-height:1.1; margin:0 0 .35rem; }
.edu-degree { font-size:1rem; font-weight:750; line-height:1.4; margin:.2rem 0 .3rem; color:var(--global-text-color); }
.edu-university { font-size:.88rem; font-weight:600; line-height:1.45; color:var(--global-text-color); margin:0; }
.edu-place { font-size:.77rem; color:var(--global-text-color-light); display:block; margin:.2rem 0; }
.edu-logo { display:flex; width:142px; height:138px; align-items:center; justify-content:center; background:#fff; border:3px solid var(--accent); border-bottom:0; border-radius:75px 75px 0 0; padding:12px; margin:.15rem 0 0; text-decoration:none; box-shadow:0 4px 15px rgba(25,45,65,.10); transition:transform .2s,box-shadow .2s; }
.edu-milestone:nth-child(even) .edu-logo { border-bottom:3px solid var(--accent); border-top:0; margin:0 0 .15rem; }
.edu-logo img { width:100%; height:100%; object-fit:contain; }
.edu-logo:hover,.edu-logo:focus-visible { transform:scale(1.04); box-shadow:0 8px 22px rgba(25,45,65,.18); }
.edu-milestone:nth-child(even) .edu-text { padding-top:.2rem; }
@media(max-width:767px) { .edu-journey { margin:1.4rem auto 2rem; } .edu-timeline { display:flex; flex-direction:column; gap:1.2rem; border-left:3px solid #376c79; margin:0 0 0 .5rem; padding-left:1rem; } .edu-ribbon { order:-1; min-height:40px; margin-left:-1rem; } .edu-milestone { flex-direction:row; text-align:left; gap:.85rem; align-items:center!important; } .edu-milestone .edu-logo,.edu-milestone:nth-child(even) .edu-logo { order:-1; width:82px; height:90px; flex:0 0 82px; padding:6px; border:2px solid var(--accent); border-radius:9px; margin:0; } .edu-text { padding:0; max-width:none; } .edu-year { font-size:1.15rem; } .edu-degree { font-size:.92rem; } }
@media(prefers-reduced-motion:reduce) { .edu-logo { transition:none; } }

.edu-logo { overflow:hidden; box-sizing:border-box; padding:18px; }
.edu-logo img { display:block; width:100%; height:100%; max-width:100%; max-height:100%; object-fit:contain; }
.edu-milestone:nth-child(2) .edu-logo img { width:80%; height:80%; }
.edu-milestone:nth-child(3) .edu-logo { padding:8px; }
.edu-milestone:nth-child(3) .edu-logo img { width:100%; height:100%; object-fit:contain; }
.edu-place { color:var(--global-text-color); font-weight:700; }
@media(max-width:767px) { .edu-logo { padding:6px; } }
</style>

<div class="edu-journey" aria-label="Education timeline">
<ol class="edu-timeline">
<li class="edu-milestone" style="--col:1;--accent:#6b4b83">
<div class="edu-text"><div class="edu-year">2012</div><h2 class="edu-degree"><em>BTech in Information Technology Engineering</em></h2><p class="edu-university">Baba Ghulam Shah Badshah University</p><span class="edu-place">India</span></div>
<a class="edu-logo" href="https://www.bgsbu.ac.in/" target="_blank" rel="noopener" aria-label="Visit Baba Ghulam Shah Badshah University"><img src="/assets/img/education-bgsbu.png" alt="Baba Ghulam Shah Badshah University logo"></a>
</li>
<li class="edu-milestone" style="--col:2;--accent:#245c91">
<div class="edu-text"><div class="edu-year">2016</div><h2 class="edu-degree"><em>MS in Electronics and Information Engineering</em></h2><p class="edu-university">Chonbuk National University</p><span class="edu-place">South Korea</span></div>
<a class="edu-logo" href="https://www.jbnu.ac.kr/en/" target="_blank" rel="noopener" aria-label="Visit Jeonbuk National University"><img src="/assets/img/education-jeonbuk.png" alt="Jeonbuk National University logo"></a>
</li>
<li class="edu-milestone" style="--col:3;--accent:#a90055">
<div class="edu-text"><div class="edu-year">2024</div><h2 class="edu-degree"><em>PhD in Electrical and Electronic Engineering</em></h2><p class="edu-university">University of Galway</p><span class="edu-place">Ireland</span></div>
<a class="edu-logo" href="https://www.universityofgalway.ie/" target="_blank" rel="noopener" aria-label="Visit University of Galway"><img src="/assets/img/education-galway-round.png" alt="University of Galway logo"></a>
</li>
<li class="edu-ribbon" aria-hidden="true">Education Timeline &nbsp; →</li>
</ol>
</div>
