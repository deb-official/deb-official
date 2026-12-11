<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="banner.svg" />
  <img src="banner.svg" alt="Debjyoti Saha Roy — Large output spaces, interpretable reasoning" width="100%" />
</picture>

# Debjyoti Saha Roy

**PhD candidate in Computer Science · Northeastern University**<br>
*[Khoury College of Computer Sciences](https://www.khoury.northeastern.edu) · advised by [Javed A. Aslam](https://www.ccs.neu.edu/home/jaa/) and [Byron C. Wallace](https://www.byronwallace.com/)*

I study how language models choose a few right answers from thousands of candidates —<br>
and how to teach smaller models **where to look**.

**On the job market for research scientist roles · defending May 2027**

[![Website](https://img.shields.io/badge/debjyoti.org-000000?style=flat-square&logo=safari&logoColor=white)](https://debjyoti.org)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=EVdVapAAAAAJ)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:debjyoti.saharoy@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B)](https://linkedin.com/in/debjyotisaharoy)
[![X](https://img.shields.io/badge/@debjyotisaharoy-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/debjyotisaharoy)

</div>

---

## 🔬 Research

**Large output spaces.** Selecting a document's few true labels from thousands to millions of candidates, when most labels have only a handful of training examples — the setting of extreme multi-label classification and automated clinical coding.

**Mechanistic interpretability of reasoning.** Which components make a decision? In clinical coding, I measure each attention head's causal effect by ablating it — and by transplanting it into another patient's note.

**Making smaller models better.** Attention pretraining and mechanistic distillation: **PLANT** plants label-specific attention before fine-tuning begins; **MISTILL** teaches a student *where to look* as well as *what to write*.

<div align="center">
<table>
  <tr>
    <td align="center" valign="middle">
      <img src="plant-attention.gif" alt="PLANT moves each label's attention onto the words that signal it — a clinical note with attention highlights shifting from random to planted" width="300" /><br>
      <sub><b>PLANT</b> · attention over a clinical note,<br>random start vs. planted · <a href="https://debjyoti.org/plant/">debjyoti.org/plant</a></sub>
    </td>
    <td align="center" valign="middle">
      <img src="mistill-fig1.gif" alt="MISTILL Figure 1: the model writes N18.9 token by token; a loop-back head re-reads the near-miss N18.1, and the emission set carries the chapter decision at the final character" width="560" /><br>
      <sub><b>MISTILL</b> · one coding decision, token by token —<br>Figure 1 of the paper · <a href="https://arxiv.org/abs/2606.06840">arXiv:2606.06840</a></sub>
    </td>
  </tr>
</table>
</div>

## 📝 Selected Publications

**Don't Pay Attention, PLANT It: Pretraining Attention via Learning-to-Rank**<br>
**Debjyoti Saha Roy**, Byron C. Wallace, Javed A. Aslam<br>
*NeurIPS 2026 · Main Track*

We plant label-specific attention before fine-tuning begins: a backbone-agnostic strategy for large label spaces that outperforms state-of-the-art methods, with the largest gains on rare labels.

<div align="center">
  <img src="plant-results.gif" alt="Macro-F1 on MIMIC-IV: four fine-tuned LLMs from 3.8B to 671B all score 19.5–20.5, below the prior best of 22.3; with PLANT each gains 3.0 points and passes it" width="480" />
</div>

[![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026%20%C2%B7%20Main%20Track-6B4FBB?style=flat-square)](https://neurips.cc/virtual/2026/loc/sydney/poster/153443)
[![Project page](https://img.shields.io/badge/project-debjyoti.org%2Fplant-000000?style=flat-square)](https://debjyoti.org/plant/)
[![arXiv](https://img.shields.io/badge/arXiv-2410.23066-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2410.23066)
[![Code](https://img.shields.io/badge/code-deb--official%2Fplant-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/deb-official/plant)

---

**Characterize Then Distill: Mechanistic Reasoning in Large Output Spaces**<br>
**Debjyoti Saha Roy**<br>
*arXiv preprint · 2026*

Reasoning-trained language models can pick a document's few labels from thousands of candidates, zero-shot. We ask which components make these choices, and whether a student can be taught where to look as well as what to write.

<div align="center">
  <img src="mistill-heads.gif" alt="Of 1,600 attention heads in Qwen3-14B, the same 8 carry the decision — ablating them removes 62% of the logit margin, and patching them into another patient's note restores 67%" width="560" />
</div>

[![arXiv](https://img.shields.io/badge/arXiv-2606.06840-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.06840)
[![Code](https://img.shields.io/badge/code-deb--official%2Fmistill-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/deb-official/mistill)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25010693-1682D4?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3QgeD0iMyIgeT0iNCIgd2lkdGg9IjE4IiBoZWlnaHQ9IjQiIHJ4PSIxIi8%2BPHBhdGggZD0iTTUgOHYxMWExIDEgMCAwIDAgMSAxaDEyYTEgMSAwIDAgMCAxLTFWOE0xMCAxMmg0Ii8%2BPC9zdmc%2B)](https://doi.org/10.5281/zenodo.25010693)

## 📌 Pinned

Implementation code for **PLANT** and **MISTILL**, and two pre-registered studies that bring PLANT's statistic to RL: **empty-trap** and **evidence-from-labels**. Also the source of [debjyoti.org](https://debjyoti.org), and [**claude-watch**](https://github.com/deb-official/claude-watch), an iPhone app to see and answer my Claude Code sessions — all pinned below. My [digital card](https://debjyoti.org/card/) is on the site.

---

<div align="center">
<sub>News, talks, and the research in more depth at <a href="https://debjyoti.org">debjyoti.org</a></sub>
</div>
