---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 1
_styles: |
  .pub-actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.6rem;
    margin: 0 0 1.25rem;
  }
  /* The filter box sits on the right of the gallery button and drops below it on narrow screens. */
  .pub-actions .bibsearch-form-input {
    flex: 1 1 220px;
    margin: 0 0 0 auto;
  }
  .pub-actions a.pub-action {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.45rem 1rem;
    border: 1px solid var(--global-theme-color);
    border-radius: 6px;
    color: var(--global-theme-color);
    font-weight: 600;
    text-decoration: none;
    transition: background-color 0.15s ease, color 0.15s ease;
  }
  .pub-actions a.pub-action:hover,
  .pub-actions a.pub-action:focus-visible {
    background-color: var(--global-theme-color);
    color: var(--global-bg-color);
  }
  /* Spinning 3D book in the gallery button: six faces of a box, drawn in CSS. */
  .pub-actions a.pub-action {
    --book-cover: var(--global-theme-color);
    --book-ink: var(--global-bg-color);
  }
  .pub-actions a.pub-action:hover,
  .pub-actions a.pub-action:focus-visible {
    --book-cover: var(--global-bg-color);
    --book-ink: var(--global-theme-color);
  }
  .pub-book {
    flex: none;
    display: inline-block;
    width: 20px;
    height: 26px;
    margin: 0 0.35rem 0 0.2rem;
    perspective: 160px;
  }
  .pub-book-body {
    position: relative;
    display: block;
    width: 100%;
    height: 100%;
    transform-style: preserve-3d;
    transform-origin: 50% 100%;
    animation: pub-book-spin 2.6s ease-in-out infinite;
  }
  /* Crouch, hop up with a full turn, land with a squash, then rest for a moment. 335deg and -25deg are the same pose, so the loop is seamless. */
  @keyframes pub-book-spin {
    0% {
      transform: translateY(0) rotateX(-16deg) rotateY(-25deg) rotateZ(-4deg) scale(1, 1);
    }
    12% {
      transform: translateY(1px) rotateX(-16deg) rotateY(-40deg) rotateZ(-7deg) scale(1.08, 0.88);
    }
    40% {
      transform: translateY(-7px) rotateX(-22deg) rotateY(160deg) rotateZ(8deg) scale(0.96, 1.08);
    }
    64% {
      transform: translateY(0) rotateX(-16deg) rotateY(335deg) rotateZ(-4deg) scale(1, 1);
    }
    71% {
      transform: translateY(1px) rotateX(-16deg) rotateY(335deg) rotateZ(-2deg) scale(1.1, 0.86);
    }
    79% {
      transform: translateY(-1.5px) rotateX(-16deg) rotateY(335deg) rotateZ(-5deg) scale(0.98, 1.04);
    }
    86%,
    100% {
      transform: translateY(0) rotateX(-16deg) rotateY(335deg) rotateZ(-4deg) scale(1, 1);
    }
  }
  .pub-book-body span {
    position: absolute;
    display: block;
    background: var(--book-cover);
    transition: background-color 0.15s ease;
  }
  .pub-book-front {
    inset: 0;
    transform: translateZ(3.5px);
    border-radius: 0 1.5px 1.5px 0;
  }
  .pub-book-front::after {
    content: "";
    position: absolute;
    top: 5px;
    left: 5px;
    right: 3px;
    height: 2px;
    background: var(--book-ink);
    box-shadow: 0 4px 0 var(--book-ink);
    opacity: 0.85;
  }
  .pub-book-back {
    inset: 0;
    transform: rotateY(180deg) translateZ(3.5px);
    filter: brightness(0.8);
    border-radius: 1.5px 0 0 1.5px;
  }
  .pub-book-spine {
    top: 0;
    left: -3.5px;
    width: 7px;
    height: 100%;
    transform: rotateY(-90deg);
    filter: brightness(0.65);
  }
  .pub-book-body span.pub-book-pages {
    background: repeating-linear-gradient(90deg, #f3ecdd 0 1px, #cfc6b2 1px 2px);
  }
  .pub-book-edge {
    top: 1px;
    bottom: 1px;
    left: calc(100% - 4.5px);
    width: 7px;
    transform: rotateY(90deg);
  }
  .pub-book-top {
    left: 0;
    right: 1px;
    top: -2.5px;
    height: 7px;
    transform: rotateX(90deg);
  }
  .pub-book-bottom {
    left: 0;
    right: 1px;
    top: calc(100% - 4.5px);
    height: 7px;
    transform: rotateX(-90deg);
  }
  @media (prefers-reduced-motion: reduce) {
    .pub-book-body {
      animation: none;
      transform: rotateX(-16deg) rotateY(-25deg) rotateZ(-4deg);
    }
  }
  .post-header .post-description {
    display: none;
  }
  p.pub-intro {
    font-size: 0.875rem;
    margin: -0.5rem 0 2rem;
  }
  #english-papers,
  #chinese-journal-papers {
    scroll-margin-top: 5rem;
  }
  h2.pub-section {
    margin-top: 3.5rem;
    padding-bottom: 0.4rem;
    border-bottom: 1px solid var(--global-divider-color);
  }
  p.pub-section-note {
    color: var(--global-text-color);
    opacity: 0.75;
    font-size: 0.9rem;
  }
---

<!-- _pages/publications.md -->

<!-- These links scroll with JS instead of #anchors: bibsearch.js treats the URL hash as a filter query. -->
<p class="pub-intro">{% bibliography_count %} <a href="#" onclick="document.getElementById('english-papers').scrollIntoView({ behavior: 'smooth' }); return false;">English</a> and {% bibliography_count --file chinese %} <a href="#" onclick="document.getElementById('chinese-journal-papers').scrollIntoView({ behavior: 'smooth' }); return false;">Chinese</a> papers, in reversed chronological order.</p>

<div class="pub-actions">
  <a class="pub-action" href="https://zewen-yang.github.io/PubGallery/" target="_blank" rel="noopener">
    <span class="pub-book" aria-hidden="true"><span class="pub-book-body"><span class="pub-book-front"></span><span class="pub-book-back"></span><span class="pub-book-spine"></span><span class="pub-book-pages pub-book-edge"></span><span class="pub-book-pages pub-book-top"></span><span class="pub-book-pages pub-book-bottom"></span></span></span> Explore the 3D Publication Gallery <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
  </a>
  <!-- Bibsearch Feature -->
  {% include bib_search.liquid %}
</div>

<div class="publications" id="english-papers">

{% bibliography %}

</div>

<h2 class="pub-section" id="chinese-journal-papers">Chinese Journal Papers</h2>
<p class="pub-section-note">Papers published in Chinese-language journals; the original Chinese title is given under each entry. <sup>†</sup> corresponding author.</p>

<div class="publications">

{% bibliography --file chinese %}

</div>
