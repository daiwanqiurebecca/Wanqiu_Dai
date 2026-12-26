---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 2
---

<style>
.academic-card {
  margin: 1.6rem 0;
  padding: clamp(1rem, 3vw, 1.6rem);
  border: 1px solid var(--card-border);
  border-left: 3px solid var(--card-accent);
  border-radius: .3rem;
  background: var(--card-bg);
  --card-accent: #315477;
  --card-border: #afc3d6;
  --card-bg: #e2ecf6;
  --card-heading: #173653;
}
.academic-card:nth-of-type(even) {
  --card-accent: #3e6182;
  --card-bg: #d9e6f2;
}
html[data-theme="dark"] .academic-card {
  --card-accent: #91b0ce;
  --card-border: #455e77;
  --card-bg: #24384c;
  --card-heading: #d0e3f6;
}
.academic-card h2 { color: var(--card-heading); margin: 0 0 .85rem; font-size: 1.35rem; }
.academic-card p:last-child { margin-bottom: 0; }
</style>

<section class="academic-card" markdown="1">

## Conference paper

**(accepted)** **Dai, W.**, Wan, M., & Jiang, Z. (2026, November). **Evaluating LLMs as automatic prosody error detectors for TTS**. In *2026 IEEE 15th International Symposium on Chinese Spoken Language Processing (ISCSLP)*. IEEE. [Conference program](https://iscslp.org/2026/ISCSLP2026_Program_Book.pdf#page=22).

</section>

<section class="academic-card" markdown="1">

## Journal Article

**(under review)** **Dai, W.**, & Su, J. (2026). *How near is near-native: L2 acquisition of English intonation by Mandarin speakers*.

</section>

<section class="academic-card" markdown="1">

## Master's thesis

**Dai, W.** (2025). **An Experimental Study on Foreign Accents in English Intonation Acquisition by Chinese Speakers**. Master’s thesis, 147 pages.

</section>

<script>
  (() => {
    const home = new URL({{ '/' | relative_url | jsonify }}, window.location.origin);
    const revision = {{ site.time | date: '%s' | jsonify }};
    document.querySelectorAll('nav a[href]').forEach((link) => {
      const target = new URL(link.href);
      if (target.origin === home.origin && target.pathname === home.pathname) {
        target.searchParams.set('v', revision);
        link.href = target.href;
      }
    });
  })();
</script>
