---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 2
---

<style>
.academic-card {
  margin: 1.75rem 0 0;
  padding: 1.2rem 0 0;
  border-top: 1px solid var(--global-divider-color, #dce1e5);
  --section-marker: #617d95;
}
html[data-theme="dark"] .academic-card { --section-marker: #9ab2c7; }
.academic-card h2 {
  display: flex;
  align-items: center;
  gap: .55rem;
  margin: 0 0 .7rem;
  color: var(--global-text-color, #25282c);
  font-size: 1.2rem;
  font-weight: 650;
  line-height: 1.35;
}
.academic-card h2::before {
  content: "";
  display: block;
  flex: 0 0 .4rem;
  height: .4rem;
  background: var(--section-marker);
}
.academic-card p:last-child { margin-bottom: 0; }
</style>

<section class="academic-card" markdown="1">

## Conference paper

**(accepted)** **Dai, W.**, Wan, M., & Jiang, Z. (2026, November). **Evaluating LLMs as automatic prosody error detectors for TTS**. In *2026 IEEE 15th International Symposium on Chinese Spoken Language Processing (ISCSLP)*. IEEE. [Conference program](https://iscslp.org/2026/ISCSLP2026_Program_Book.pdf#page=22).

</section>

<section class="academic-card" markdown="1">

## Journal Article

**(under review)** **Dai, W.**, & Su, J. (2026). **How near is near-native: L2 acquisition of English intonation by Mandarin speakers**. Journal article.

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
