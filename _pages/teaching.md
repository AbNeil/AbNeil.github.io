---
layout: page
permalink: /Teaching/
title: Teaching
description: University courses taught in 2025 and 2026.
nav: true
nav_order: 6
---

<style>
.teaching-portfolio {
  --teaching-nuist: #187b77;
  --teaching-setu: #355b99;
  --teaching-tus: #93613a;
  margin: 1.65rem 0 2.5rem;
}
.teaching-year {
  display: grid;
  grid-template-columns: 6.25rem minmax(0, 1fr);
  gap: 1rem;
  margin-bottom: 1.8rem;
}
.teaching-year-label {
  align-self: start;
  padding: .3rem 0;
}
.teaching-year-label h2 {
  font-size: 1.65rem;
  font-weight: 750;
  line-height: 1.1;
  margin: 0;
  color: var(--global-text-color);
  letter-spacing: -.045em;
}
.teaching-year-label p {
  color: var(--global-text-color-light);
  font-size: .8rem;
  margin: .4rem 0 0;
}
.teaching-institutions {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: .8rem;
  padding-left: 1.1rem;
  border-left: 2px solid var(--global-divider-color);
}
.teaching-institution {
  --accent: var(--teaching-nuist);
  position: relative;
  border: 1px solid var(--global-divider-color);
  border-left: 4px solid var(--accent);
  border-radius: 12px;
  padding: 1rem 1.15rem;
  background: var(--global-bg-color);
  background-image: linear-gradient(115deg, color-mix(in srgb, var(--accent) 9%, transparent), transparent 78%);
  box-shadow: 0 4px 16px rgba(25, 42, 66, .045);
  transition: box-shadow .2s ease, transform .2s ease;
}
.teaching-institution:hover {
  transform: translateY(-2px);
  box-shadow: 0 7px 20px rgba(25, 42, 66, .09);
}
.teaching-setu { --accent: var(--teaching-setu); }
.teaching-tus { --accent: var(--teaching-tus); }
.teaching-nuist { --accent: var(--teaching-nuist); }
.teaching-institution-header {
  display: flex;
  align-items: center;
  gap: .8rem;
  margin-bottom: .85rem;
}
.teaching-brand {
  display: flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 56px;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: var(--accent);
  color: #fff;
  padding: 7px;
  box-sizing: border-box;
  font-size: .8rem;
  font-weight: 800;
  letter-spacing: .02em;
}
.teaching-brand img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
}
.teaching-brand-nuist {
  background: #fff;
  border: 2px solid var(--accent);
}
.teaching-university {
  flex: 1;
  min-width: 0;
}
.teaching-university h3 {
  font-size: 1rem;
  line-height: 1.35;
  font-weight: 750;
  color: var(--global-text-color);
  margin: 0 0 .28rem;
}
.teaching-university a { color: inherit; }
.teaching-period {
  display: inline-block;
  font-size: .76rem;
  line-height: 1.4;
  font-weight: 650;
  border-radius: 6px;
  padding: .18rem .5rem;
  color: var(--global-text-color);
  background: color-mix(in srgb, var(--accent) 14%, var(--global-bg-color));
}
.teaching-modules {
  display: grid;
  gap: .45rem;
  list-style: none;
  padding: 0;
  margin: 0;
}
.teaching-modules li {
  list-style: none;
  display: flex;
  align-items: center;
  gap: .65rem;
  margin: 0;
  padding: .48rem .7rem;
  border-radius: 6px;
  background: color-mix(in srgb, var(--accent) 7%, var(--global-bg-color));
  color: var(--global-text-color);
  font-size: .91rem;
  line-height: 1.4;
  font-weight: 600;
}
.teaching-modules li::before {
  content: "";
  width: 3px;
  height: 1rem;
  flex: 0 0 3px;
  border-radius: 2px;
  background: var(--accent);
}
@media (max-width: 575px) {
  .teaching-year { grid-template-columns: 1fr; gap: .6rem; }
  .teaching-year-label { display: flex; align-items: baseline; gap: .6rem; }
  .teaching-year-label h2 { font-size: 1.4rem; }
  .teaching-year-label p { margin: 0; }
  .teaching-institutions { padding-left: .6rem; }
  .teaching-institution { padding: .85rem; }
  .teaching-brand { flex-basis: 48px; width: 48px; height: 48px; }
}
@media (prefers-reduced-motion: reduce) {
  .teaching-institution { transition: none; }
  .teaching-institution:hover { transform: none; }
}
</style>

<div class="teaching-portfolio">
  <section class="teaching-year" aria-labelledby="teaching-2026">
    <div class="teaching-year-label">
      <h2 id="teaching-2026">2026</h2>
      <p>4 modules</p>
    </div>
    <div class="teaching-institutions">
      <article class="teaching-institution teaching-nuist">
        <div class="teaching-institution-header">
          <span class="teaching-brand teaching-brand-nuist"><img src="/assets/img/career-nuist.png" alt="" loading="lazy"></span>
          <div class="teaching-university">
            <h3><a href="https://en.nuist.edu.cn/mainm.htm">Nanjing University of Information Science and Technology (NUIST), China</a></h3>
            <span class="teaching-period">October–December 2026</span>
          </div>
        </div>
        <ul class="teaching-modules">
          <li>Development Operations (DevOps)</li>
          <li>Network and System Security</li>
          <li>Distributed Systems</li>
        </ul>
      </article>
      <article class="teaching-institution teaching-setu">
        <div class="teaching-institution-header">
          <span class="teaching-brand"><img src="/assets/img/setu-logo-white.png" alt="" loading="lazy"></span>
          <div class="teaching-university">
            <h3><a href="https://www.setu.ie/">South East Technological University (SETU), Ireland</a></h3>
            <span class="teaching-period">Fall Semester 2026</span>
          </div>
        </div>
        <ul class="teaching-modules">
          <li>Data Handling and Infrastructure for AI</li>
        </ul>
      </article>
    </div>
  </section>
  <section class="teaching-year" aria-labelledby="teaching-2025">
    <div class="teaching-year-label">
      <h2 id="teaching-2025">2025</h2>
      <p>1 module</p>
    </div>
    <div class="teaching-institutions">
      <article class="teaching-institution teaching-tus">
        <div class="teaching-institution-header">
          <span class="teaching-brand" aria-hidden="true">TUS</span>
          <div class="teaching-university">
            <h3><a href="https://tus.ie/">Technological University of the Shannon (TUS), Ireland</a></h3>
            <span class="teaching-period">2025</span>
          </div>
        </div>
        <ul class="teaching-modules">
          <li>Autonomous Vehicle Sensing Technology</li>
        </ul>
      </article>
    </div>
  </section>
</div>
