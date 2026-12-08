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
.study-stage h2{font-size:1.45rem;font-weight:700;margin:.15rem 0}
.study-stage p{margin:0}
.study-controls{display:flex;align-items:center;gap:.8rem;flex-wrap:wrap}
.study-controls input{accent-color:var(--ink);flex:1;min-width:10rem}
.study-stats{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:.6rem;margin:1.15rem 0}
.study-stats div{border-top:1px solid var(--rail);padding-top:.55rem}
.study-stats dt{font-size:.82rem;font-weight:600}
.study-stats dd{font-size:clamp(1.15rem,3vw,1.65rem);font-weight:750;margin:0}
.study-note{font-size:.85rem}
.study-story button:focus-visible,.study-story input:focus-visible{outline:2px solid var(--global-text-color,#222);outline-offset:3px}
.study-story [hidden]{display:none}
@media(prefers-reduced-motion:no-preference){.study-stage.study-step-in{animation:study-reveal 260ms ease-out}@keyframes study-reveal{from{opacity:.35;transform:translateY(4px)}to{opacity:1;transform:none}}}
</style>

<section class="study-story" aria-labelledby="study-story-title">
  <p class="study-kicker">India · South Korea · Ireland</p>
  <h1 id="study-story-title">My education journey</h1>
  <p>From starting school at age three in Srinagar to completing my PhD studies in Galway.</p>
  <div id="study-interactive" hidden>
    <ol class="study-route" aria-label="Jump to a milestone">
      <li><button type="button" data-year="1991">School</button></li>
      <li><button type="button" data-year="2004">Higher secondary</button></li>
      <li><button type="button" data-year="2008">Engineering</button></li>
      <li><button type="button" data-year="2014">Master’s</button></li>
      <li><button type="button" data-year="2019">PhD</button></li>
    </ol>
    <div class="study-stage" id="study-stage">
      <p id="study-period"></p>
      <h2 id="study-institution"></h2>
      <p id="study-location"></p>
    </div>
    <div class="study-controls">
      <button type="button" class="study-play" id="study-play">Play journey</button>
      <label for="study-year">Year</label>
      <input id="study-year" type="range" min="1991" max="2023" value="1991" step="1">
      <output id="study-year-value" for="study-year">1991</output>
    </div>
    <dl class="study-stats">
      <div><dt>Age that year</dt><dd id="study-age"></dd></div>
      <div><dt>Years in education</dt><dd id="study-total"></dd></div>
      <div><dt>Share of life by then</dt><dd id="study-share"></dd></div>
    </dl>
  </div>
  <p><strong>25 years in education</strong> across five stages, or about <strong>71% of my first 35 years</strong>.</p>
  <details>
    <summary>View all milestones</summary>
    <ol>
      <li>1991–2004: Burn Hall School, Srinagar, Kashmir</li>
      <li>2004–2006: Higher secondary at IMI, Srinagar, Kashmir</li>
      <li>2008–2012: Engineering at Baba Ghulam Shah Badshah University, Jammu, India</li>
      <li>2014–2016: Master’s at Chonbuk National University, South Korea</li>
      <li>2019–2023: PhD studies at the University of Galway, Ireland</li>
    </ol>
  </details>
  <p class="study-note mt-2">Estimates use year ranges, exclude gaps between programmes and show the age reached in each calendar year. Study periods and degree award years are shown separately.</p>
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
  let timer = null;
  let lastStage;
  function render() {
    const year = Number(slider.value);
    const index = milestones.reduce((found, [start, end], i) => year >= start && year <= end ? i : found, -1);
    const milestone = milestones[index];
    const age = year - 1988;
    const total = milestones.reduce((sum, [start, end]) => sum + Math.max(0, Math.min(year, end) - start), 0);
    get('year-value').textContent = year;
    slider.setAttribute('aria-valuetext', year + ', age ' + age);
    get('age').textContent = age;
    get('total').textContent = total;
    get('share').textContent = Math.round(total / age * 100) + '%';
    if (lastStage !== index) {
      lastStage = index;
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
