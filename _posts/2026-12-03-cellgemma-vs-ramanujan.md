---
layout: post
title: "Ramanujan and CellGemma on my internal benchmark"
date: 2026-12-03
categories: [AI, virtual-cell]
tags: [virtual-cell-challenge, perturbation-modeling, benchmark]
description: "I ran the public CellGemma checkpoint through the internal benchmark of my Virtual Cell Challenge 2026 entry."
image: /assets/images/cellgemma-vs-ramanujan/share.png
---

I ran the public CellGemma checkpoint through the internal benchmark I use for Ramanujan, my entry to the Virtual Cell Challenge 2026 (team 42, 16th of 807 teams in the final ranking). Both models forecast the same knockdowns of public Perturb-seq screens and the scoring tool of the challenge (cell-eval2 with its vcc2026 profile) scores the forecasts against the measured cells. The test data of every line is held out from Ramanujan's training. CellGemma trained on HepG2, Jurkat and RPE1.

<style>
.cgr-wrap { overflow-x: auto; margin: var(--s-3) 0; }
.cgr-table { width: 100%; border-collapse: collapse; border: 0; color: var(--ink); font-family: var(--font-mono); font-size: 0.8rem; }
.cgr-table th, .cgr-table td { padding: 0.55rem 0.6rem; border: 0; border-bottom: 1px solid var(--stroke); background: transparent; text-align: right; }
.cgr-table tr:nth-child(even) { background: transparent; }
.cgr-table th { color: var(--muted); font-weight: 500; vertical-align: bottom; border-bottom: 1px solid var(--stroke-strong); }
.cgr-table th:first-child, .cgr-table td:first-child { text-align: left; }
.cgr-table td:first-child { color: var(--ink); font-family: var(--font-serif); font-size: 1rem; }
</style>
<div class="cgr-wrap">
<table class="cgr-table">
<thead><tr><th>Cell line</th><th>Ramanujan</th><th>CellGemma, best of 4</th><th>Knockdowns</th><th>CellGemma answers</th><th>PDS, Ramanujan</th><th>PDS, CellGemma</th></tr></thead>
<tbody>
<tr><td>H1</td><td>0.306</td><td>0.015</td><td>80</td><td>16</td><td>0.919</td><td>0.493</td></tr>
<tr><td>HepG2</td><td>0.516</td><td>0.368</td><td>204</td><td>15</td><td>0.868</td><td>0.521</td></tr>
<tr><td>Jurkat</td><td>0.613</td><td>0.230</td><td>204</td><td>27</td><td>0.922</td><td>0.543</td></tr>
<tr><td>RPE1</td><td>0.408</td><td>0.582</td><td>204</td><td>24</td><td>0.890</td><td>0.534</td></tr>
<tr><td>HEK293</td><td>0.328</td><td>−0.031</td><td>291</td><td>16</td><td>0.699</td><td>0.502</td></tr>
<tr><td>HCT116</td><td>0.595</td><td>0.033</td><td>282</td><td>16</td><td>0.721</td><td>0.502</td></tr>
<tr><td>KOLF</td><td>0.210</td><td>0.184</td><td>282</td><td>16</td><td>0.589</td><td>0.505</td></tr>
</tbody>
</table>
</div>

The score is the mean of six metrics, where 0 is the mean-response baseline of the line and 1 is a repeat of the experiment. PDS is one of the six, shown as its raw value. These are scores of my internal benchmark and the official leaderboard score of Ramanujan is on other cell lines. How the two relate is at the end of the post.

Ramanujan has the higher score on H1, HepG2, Jurkat, HEK293, HCT116 and KOLF and CellGemma has the higher score on RPE1. On PDS (0.5 is chance), on the 7 lines where I have both values, Ramanujan is between 0.59 and 0.92 and CellGemma between 0.49 and 0.54, so Ramanujan is higher on all of them.

The seven lines come from three single-cell chemistries: 10x Flex (H1), 10x 3′ (HepG2, Jurkat, RPE1 and KOLF) and 10x 5′ on fixed cells (HEK293 and HCT116). Ramanujan has the higher score on the Flex line, on both 5′ lines and on three of the four 3′ lines.

<figure>
  <img src="/assets/images/cellgemma-vs-ramanujan/fig14.png" alt="Bar chart of the overall score per cell line for Ramanujan, CellGemma and CellGemma's mean shift, with the official leaderboard scores on top" loading="lazy">
  <figcaption>Overall score per line, with the two official leaderboard scores of Ramanujan at the top for reference. The orange bar is CellGemma at its best of four settings and the grey bar is its mean shift alone.</figcaption>
</figure>

The second figure has the six metrics as raw values. Ramanujan is better on PDS and MSE on all 7 lines. CellGemma is better on NMAE (HepG2, RPE1 and KOLF), Fidelity (RPE1), Reach (HepG2 and RPE1) and Jaccard (KOLF).

<figure>
  <img src="/assets/images/cellgemma-vs-ramanujan/fig16.png" alt="Six panels, one per metric (PDS, MSE, NMAE, Fidelity, Reach, Jaccard), with the raw value per cell line for Ramanujan and CellGemma" loading="lazy">
  <figcaption>The six metrics of the challenge score as raw values, one panel per metric. Blue is Ramanujan and orange is CellGemma at its best setting. The dark tick is the mean-response baseline of the set and the two top rows are the official leaderboard values of Ramanujan.</figcaption>
</figure>

## How the benchmark works

A set is a public Perturb-seq screen of one cell line. I hold out a list of knockdowns as the test. The model forecasts the mean expression change of each one, a cell generator makes 400 cells per knockdown from the forecast and cell-eval2 scores these cells against the measured cells. The scoring tool, the six metrics and the 0 to 1 scale are the same as on the leaderboard. The data is different: public screens with known answers in place of the challenge lines.

<figure>
  <img src="/assets/images/cellgemma-vs-ramanujan/fig17.png" alt="Diagram of the internal benchmark: public screen, split, forecast, cell generator, score and scale, with the six metrics and the sets" loading="lazy">
  <figcaption>How the benchmark works. The model side never sees the measured cells of the held-out knockdowns. Each metric is put on the 0 to 1 scale of its line and the line score is the mean of the six.</figcaption>
</figure>

## How Ramanujan works

<figure>
  <img src="/assets/images/cellgemma-vs-ramanujan/fig20.png" alt="Diagram of how Ramanujan works: the control cells of the new cell line and past screens go in, the steps borrow, correct and calibrate run, and a forecast and cells come out" loading="lazy">
  <figcaption>How Ramanujan works. It starts from what past screens measured for the same knockdown, a learned model adjusts this for the new cell line, and a cell generator makes the cells that get scored.</figcaption>
</figure>

## How I ran CellGemma

CellGemma's forecast for a knockdown is the mean of its sampled answers. I took the number of answers per knockdown from its report: 15 on HepG2, 27 on Jurkat and 24 on RPE1 (the median number of forecasts per knockdown behind its report's scores there, by my count of its public files). For H1, HEK293, HCT116 and KOLF I have no count from the report and used 16. Its forecasts went through both of my cell generators, each with and without the size correction I tuned for Ramanujan. These are its four settings and its row in the table is the best one.

CellGemma never trained on HEK293, HCT116 and KOLF and has no decoder for them. Its model card says: "Pick the decoder whose dataset best matches your assay, cell context and normalization." So there it runs with the decoder of its closest training line. For a new assay the card says to train a decoder again on matched data, and I did not do that. For knockdowns its report has no test on a cell line it did not train on. KOLF got a second CellGemma run after I saw its first score, with the H1 decoder. My rule had left that decoder out and it is the closest one for KOLF. CellGemma's KOLF row is the better of the two runs, the H1 decoder with 16 answers. With the Jurkat decoder and 8 answers it scored 0.168. For HEK293 the K562 decoder is about as close as the Jurkat decoder I used, and I did not run it.

## The benchmark and the leaderboard

The answers of the leaderboard lines are hidden, so I can not score CellGemma there. I can check if my internal scores followed the leaderboard during the challenge. They did for my later submissions on every line. Over the whole challenge they did on H1, Jurkat and RPE1 and not on HepG2. I logged the leaderboard score of every submission next to its internal scores. The table has the rank agreement of the two (Spearman, 1 is the same order), with the number of submissions in brackets. The later submissions are the ones with a leaderboard score of 0.27 or more.

<div class="cgr-wrap">
<table class="cgr-table">
<thead><tr><th>Internal set</th><th>All submissions</th><th>Later submissions</th></tr></thead>
<tbody>
<tr><td>H1</td><td>0.99 (39)</td><td>0.98 (15)</td></tr>
<tr><td>HepG2</td><td>0.17 (36)</td><td>0.90 (17)</td></tr>
<tr><td>Jurkat</td><td>0.86 (38)</td><td>0.89 (18)</td></tr>
<tr><td>RPE1</td><td>0.89 (35)</td><td>0.87 (17)</td></tr>
<tr><td>HEK293</td><td>0.87 (13)</td><td>0.87 (13)</td></tr>
<tr><td>HCT116</td><td>0.88 (13)</td><td>0.88 (13)</td></tr>
<tr><td>KOLF (raw PDS)</td><td>0.94 (13)</td><td>0.94 (13)</td></tr>
</tbody>
</table>
</div>

On H1 the two scores are also close in size and differ by 0.01 on average. On HepG2 my early submissions (leaderboard score under 0.17) already scored about as high as my later ones (median 0.49 and 0.47), so it does not follow the leaderboard over the whole challenge. HEK293, HCT116 and KOLF have internal scores for the later submissions only, on a different set of knockdowns than the first table. My log has no overall score for KOLF, so its row is the raw PDS. CellGemma has no leaderboard entry, so this check is on my own submissions only.

## Limits

This is one public checkpoint of CellGemma and one run per row. I picked CellGemma's best of four settings after I saw the scores. Ramanujan's rows come from my own log and result files and I did not run them again for this post.
