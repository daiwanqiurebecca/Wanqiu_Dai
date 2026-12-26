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
  border-left: 4px solid var(--card-accent);
  border-radius: .75rem;
  background: var(--card-bg);
  --card-accent: #2864a0;
  --card-border: #d5e4f1;
  --card-bg: #f2f7fc;
  --card-heading: #164977;
}
.academic-card:nth-of-type(even) {
  --card-accent: #3879ac;
  --card-bg: #ebf4fb;
}
html[data-theme="dark"] .academic-card {
  --card-accent: #76b6ed;
  --card-border: #344e66;
  --card-bg: #192a3b;
  --card-heading: #b1d9ff;
}
.academic-card h2 { color: var(--card-heading); margin: 0 0 .85rem; font-size: 1.35rem; }
.academic-card p:last-child { margin-bottom: 0; }
</style>

<section class="academic-card" markdown="1">

## Conference paper

W. Dai, M. Wan, and Z. Jiang, “Evaluating LLMs as Automatic Prosody Error Detectors for TTS,” accepted for publication in *Proc. 2026 IEEE 15th Int. Symp. Chinese Spoken Lang. Process. (ISCSLP)*, Penang, Malaysia. [Conference program](https://iscslp.org/2026/program).

</section>

<section class="academic-card" markdown="1">

## Journal Article

**How Near is Near-native: L2 Acquisition of English Intonation by Mandarin Speakers**. Under review.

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
