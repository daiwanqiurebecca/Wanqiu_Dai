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
  --card-accent: #47627c;
  --card-border: #d9e1e8;
  --card-bg: #f6f8fa;
  --card-heading: #263e56;
}
.academic-card:nth-of-type(even) {
  --card-accent: #5b7186;
  --card-bg: #f0f4f7;
}
html[data-theme="dark"] .academic-card {
  --card-accent: #8ba9c4;
  --card-border: #34465a;
  --card-bg: #202a36;
  --card-heading: #c2d3e3;
}
.academic-card h2 { color: var(--card-heading); margin: 0 0 .85rem; font-size: 1.35rem; }
.academic-card p:last-child { margin-bottom: 0; }
</style>

<section class="academic-card" markdown="1">

## Conference paper

**(accepted)** Dai, W., Wan, M., & Jiang, Z. (2026). **Evaluating LLMs as automatic prosody error detectors for TTS**. In *2026 IEEE 15th International Symposium on Chinese Spoken Language Processing (ISCSLP)*. IEEE. [Conference program](https://iscslp.org/2026/ISCSLP2026_Program_Book.pdf#page=22).

</section>

<section class="academic-card" markdown="1">

## Journal Article

**(under review)** **How Near is Near-native: L2 Acquisition of English Intonation by Mandarin Speakers**.

</section>

<section class="academic-card" markdown="1">

## Master's thesis

Dai, W. (2025). **An Experimental Study on Foreign Accents in English Intonation Acquisition by Chinese Speakers**. Master's thesis, Beijing Foreign Studies University, 147 pages.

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
