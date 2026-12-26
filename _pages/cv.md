---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 3
---

{% assign cv_pdf = '/assets/pdf/Wanqiu_Dai_CV_2026.pdf' | relative_url %}

<p class="cv-actions">
  <a href="{{ cv_pdf }}">Open PDF</a>
  <span aria-hidden="true"> · </span>
  <a href="{{ cv_pdf }}" download="Wanqiu_Dai_CV_2026.pdf">Download PDF</a>
</p>

<iframe class="cv-preview" title="Wanqiu Dai’s curriculum vitae (PDF)" src="{{ cv_pdf }}#view=FitH" loading="lazy"></iframe>

<style>
.cv-preview {
  display: block;
  width: 100%;
  height: 75vh;
  min-height: 32rem;
  border: 1px solid var(--global-divider-color, #b6c8da);
  border-radius: .3rem;
}
@media (max-width: 42rem) {
  .cv-preview { display: none; }
}
</style>
