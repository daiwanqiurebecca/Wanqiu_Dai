---
layout: about
title: About
permalink: /
subtitle: >
  <span lang="zh-Hans">代婉秋</span> · <span title="Mandarin IPA in family-name-first order">/tai˥˩ uan˨˩˦ tɕʰiou˥/</span>
  <a class="name-audio" href="assets/audio/dai-wanqiu-mandarin.mp3" aria-label="Play the pronunciation of 代婉秋" title="Hear 代婉秋" onclick="const clip = document.getElementById('name-pronunciation'); if (clip) { event.preventDefault(); clip.currentTime = 0; clip.play().catch(() => window.location.assign(this.href)); }"><i class="fa-solid fa-volume-high" aria-hidden="true"></i></a>

selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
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
.name-audio {
  display: inline-grid;
  place-items: center;
  vertical-align: middle;
  width: 2rem;
  height: 2rem;
  margin-inline-start: .25rem;
  border-radius: 50%;
  border: 1px solid currentColor;
  color: var(--global-theme-color);
  background: transparent;
  cursor: pointer;
}
.name-audio:hover { background: color-mix(in srgb, currentColor 12%, transparent); }
.name-audio:focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
</style>

<audio id="name-pronunciation" hidden preload="none" src="{{ '/assets/audio/dai-wanqiu-mandarin.mp3' | relative_url }}"></audio>

Hello! I’m Wanqiu Dai, a PhD student in the [Department of Chinese Language and Literature at Fudan University](https://chinese.fudan.edu.cn/). My research interests include **phonetics**, **tone and intonation**, and **speech synthesis**. For example, I’m interested in how second language learners’ use of English intonation differs from that of native English speakers. I’m also interested in prosody evaluation in text-to-speech (TTS) systems and differences between human and machine perception of speech.

Email: [daiwanqiurebecca@gmail.com](mailto:daiwanqiurebecca@gmail.com)

<section class="academic-card" markdown="1">

## Education

**Fudan University** · September 2026–present  
PhD student in Linguistics and Applied Linguistics

**Beijing Foreign Studies University** · 2022–2025  
MA in Foreign Linguistics and Applied Linguistics

**Donghua University** · 2018–2022  
Bachelor of Engineering in Smart Textiles

</section>

<section class="academic-card" markdown="1">

## Employment

**iFLYTEK** · 2025–2026  
Linguistics Specialist, Text-to-Speech (TTS) Department

</section>

<section class="academic-card" markdown="1">

## Publications

**(accepted)** **Dai, W.**, Wan, M., & Jiang, Z. (2026, November). **Evaluating LLMs as automatic prosody error detectors for TTS**. In *2026 IEEE 15th International Symposium on Chinese Spoken Language Processing (ISCSLP)*. IEEE. [Conference program](https://iscslp.org/2026/ISCSLP2026_Program_Book.pdf#page=22).

**(under review)** **Dai, W.**, & Su, J. (2026). *How near is near-native: L2 acquisition of English intonation by Mandarin speakers*.

**Dai, W.** (2025). **An Experimental Study on Foreign Accents in English Intonation Acquisition by Chinese Speakers**. Master’s thesis, 147 pages.

[View full publication details]({{ '/publications/' | relative_url }})

</section>

<section class="academic-card" markdown="1">

## Conference Presentations

**Evaluating LLMs as Automatic Prosody Error Detectors for TTS**<br>
Oral presentation, [ISCSLP 2026](https://iscslp.org/2026/ISCSLP2026_Program_Book.pdf#page=22), Penang, Malaysia, 2026.

**Towards Automatic ToBI Annotation of English Prosody Produced by Mandarin Speakers: A Speech Foundation Model-Based Pilot Study**  
Oral presentation, [Buckeye East Asian Linguistics Forum 7 (BEAL Forum 7)](https://easc.osu.edu/events/beal-7), The Ohio State University, online, 2026.

**Human Perception of Lengthening Errors in Mandarin Text-to-Speech: Acoustic Correlates and a Comparison with Gemini**  
Oral presentation, Fourth Beijing–Shanghai–Hong Kong–Macao Postgraduate Forum on Chinese Studies, Macau, China, 2026.

**The Systemic and Realizational Differences Between Mandarin and English Intonation and Their Effects on L2 Intonation Learning**  
Oral presentation, 1st International Symposium on Contemporary Phonology, Beijing, China, 2024.

**The Acquisition of Unaccusative and Unergative Verbs by Chinese English Learners: A Corpus Study of “Passive” Unaccusative Verbs**  
Oral presentation, 2nd Key Topics Forum: Innovations in the Knowledge System of Corpus-Based Research, Beijing, China, 2023.

</section>
