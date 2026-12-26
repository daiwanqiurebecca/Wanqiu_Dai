---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 2
---

<style>
.academic-card {
  margin: 1.8rem 0;
  padding: 0 clamp(1rem, 3vw, 1.6rem) 1.25rem;
  border: 1px solid var(--card-border);
  border-radius: .4rem;
  overflow: hidden;
  background: var(--card-bg);
  --card-border: #a5bce1;
  --card-bg: #eef4ff;
  --card-heading-bg: #d4e2f0;
  --card-heading-text: #233e5a;
  --card-marker: #4c7194;
}
html[data-theme="dark"] .academic-card {
  --card-border: #4e6f9e;
  --card-bg: #1a273d;
  --card-heading-bg: #334b65;
  --card-heading-text: #edf4fc;
  --card-marker: #a3c2e1;
}
.academic-card h2 {
  display: flex;
  align-items: center;
  gap: .65rem;
  margin: 0 calc(-1 * clamp(1rem, 3vw, 1.6rem)) 1.05rem;
  padding: .55rem clamp(1rem, 3vw, 1.6rem);
  background: var(--card-heading-bg);
  color: var(--card-heading-text);
  font-size: clamp(1.1rem, 2vw, 1.25rem);
  font-weight: 650;
  line-height: 1.25;
}
.academic-card h2::before {
  content: "";
  display: block;
  flex: 0 0 .45rem;
  height: .45rem;
  background: var(--card-marker);
}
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
