<div align="center">

<img src="assets/owl.webp" alt="BiSeek" width="84">

# BiSeek

### Repurposing Generative Video–Language Models for Fine-Grained Perception

<p><a href="https://openreview.net/profile?id=~Deshui_Miao1">Deshui Miao</a><sup>1</sup> · <a href="https://openreview.net/profile?id=~Wenzhao_Gao1">Wenzhao Gao</a><sup>2</sup> · <a href="https://openreview.net/profile?id=~Xingsen_Huang1">Xingsen Huang</a><sup>3</sup> · <a href="https://openreview.net/profile?id=~Xin_Li24">Xin Li</a><sup>4,5,*</sup> · <a href="https://openreview.net/profile?id=~Haijun_Zhang1">Haijun Zhang</a><sup>1,*</sup> · <a href="https://openreview.net/profile?id=~Ming-Hsuan_Yang1">Ming-Hsuan Yang</a><sup>6</sup></p>
<p><sup>1</sup> Harbin Institute of Technology, Shenzhen · <sup>2</sup> Alibaba · <sup>3</sup> Hainan University<br>
<sup>4</sup> Pengcheng Laboratory · <sup>5</sup> Pazhou Lab · <sup>6</sup> University of California, Merced</p>
<p><sup>*</sup> Corresponding authors</p>

<p>
  <a href="https://arxiv.org/abs/2612.20721"><img src="https://img.shields.io/badge/arXiv-2612.20721-b31b1b" alt="arXiv 2612.20721"></a>
  <a href="https://yahooo-m.github.io/BiSeek/"><img src="https://img.shields.io/badge/Project_page-Demos-127763" alt="Project page"></a>
  <a href="https://huggingface.co/papers/2612.20721"><img src="https://img.shields.io/badge/Hugging_Face-Daily_Papers-ffce52" alt="Hugging Face Daily Papers"></a>
  <a href="assets/benchmark-results.csv"><img src="https://img.shields.io/badge/Results-CSV-4560a4" alt="Benchmark results (CSV)"></a>
</p>

<strong>English</strong> · <a href="README_zh-CN.md">简体中文</a>

</div>

**BiSeek** finds when an event happens, tracks the object a query refers to, and outlines it frame by frame. For each video and query, one bidirectional encoding supplies the video features for all output times.

<p align="center">
  <a href="https://huggingface.co/papers/2612.20721"><img src="assets/readme/biseek.webp" width="704" alt="BiSeek-4B predictions for skydiving, cycling, jump rope and street basketball."></a>
</p>

<p align="center">
  <a href="https://yahooo-m.github.io/BiSeek/#examples">Interactive comparisons</a> · <a href="https://yahooo-m.github.io/BiSeek/#film">Narrated film · 3:06</a> · <a href="https://yahooo-m.github.io/BiSeek/#method">Method walkthrough</a> · <a href="#release-plan">Release plan</a>
</p>

The preview shows BiSeek-4B predictions. Where two targets appear in different colors, each comes from a separate query. The clips are retimed, with boxes interpolated between sampled frames. Timestamps refer to the original videos.

## Release plan

- [x] [Paper](https://arxiv.org/abs/2612.20721), [project page](https://yahooo-m.github.io/BiSeek/) and [video demonstrations](https://huggingface.co/papers/2612.20721)
- [x] [Project page source](index.html), [recorded examples](assets/examples/), [benchmark results](assets/benchmark-results.csv) and [ablation charts](https://yahooo-m.github.io/BiSeek/#ablations)
- [ ] Model code and setup instructions
- [ ] Inference examples for all three tasks
- [ ] Evaluation scripts and instructions for reproducing the results

This repository contains the static project page and recorded predictions. Model code and checkpoints are not included. Release dates have not been announced.

## Three queries, three kinds of output

| Task | What to look for | View the result |
| --- | --- | --- |
| Video temporal grounding (VTG) | A woman takes two sips. Find the one where she holds a card. BiSeek-4B predicts **30.22–34.22 s** for the annotated **30–34 s** interval. | [Compare timelines](https://yahooo-m.github.io/BiSeek/#motion-vtg) |
| Spatio-temporal video grounding (STVG) | Two cows press together. Follow the cow on the left that pushes the other one. | [Compare box tracks](https://yahooo-m.github.io/BiSeek/assets/motion/stvg-cows-compare.mp4) |
| Referring video object segmentation (RVOS) | A keeper moves one of two pandas. Segment the panda the keeper repositions. | [Compare masks](https://yahooo-m.github.io/BiSeek/assets/showcase/panda-compare.mp4) |

[Explore the prediction gallery](https://yahooo-m.github.io/BiSeek/#examples) · [Watch the full film](https://yahooo-m.github.io/BiSeek/assets/biseek-film.mp4) · [Browse film chapters](assets/chapters/chapters.vtt)

## How BiSeek works

When a video comes before its query, causal attention prevents video tokens from seeing the later words. BiSeek lets video and text positions attend to the complete input while keeping each video position tied to its original time and location.

<a href="https://yahooo-m.github.io/BiSeek/#method"><img src="assets/architecture.webp" width="940" alt="BiSeek encodes the video and query together and reads out an event interval, a box trajectory or object masks."></a>

- **Intervals** use temporal boundaries to identify the start and end of an event.
- **Box trajectories** use spatial patches at each time step to locate the target.
- **Masks** combine the query and temporal boundary features with independently encoded image features.

[Explore the architecture and attention maps](https://yahooo-m.github.io/BiSeek/#method)

## Benchmark results

Scores are percentages. Each row compares the two model sizes on the same metric and split. Higher is better.

| Task | Benchmark | Metric | BiSeek-2B | BiSeek-4B |
| --- | --- | --- | ---: | ---: |
| VTG | Charades-TimeLens | mIoU | 58.5 | **60.5** |
| VTG | ActivityNet-TimeLens | mIoU | 51.8 | **53.9** |
| VTG | QVHighlights-TimeLens | mIoU | 59.4 | **60.9** |
| STVG | VidSTG declarative | m_vIoU | 35.8 | **36.7** |
| STVG | VidSTG interrogative | m_vIoU | 30.2 | **31.3** |
| STVG | HC-STVG v1 test | m_vIoU | 50.1 | **53.4** |
| STVG | HC-STVG v2 val | m_vIoU | 48.5 | **50.1** |
| RVOS | MeViS valid | J&F | 62.1 | **65.3** |
| RVOS | GroundMoRe test | J&F | 58.0 | **61.9** |
| RVOS | ReVOS Overall | J&F | 69.6 | **72.1** |
| RVOS | ReasonVOS | J&F | 68.5 | **72.2** |

[All comparison scores (CSV)](assets/benchmark-results.csv) · [Interactive charts](https://yahooo-m.github.io/BiSeek/#benchmarks) · [Ablations](https://yahooo-m.github.io/BiSeek/#ablations)

## View the project page locally

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1` and open [the local page](http://127.0.0.1:8000/). The browser plays recorded predictions from [assets](assets/). No model download or GPU is required.

## Citation

```bibtex
@misc{miao2026biseek,
  title         = {{BiSeek}: Repurposing Generative Video--Language Models for Fine-Grained Perception},
  author        = {Miao, Deshui and Gao, Wenzhao and Huang, Xingsen and
                   Li, Xin and Zhang, Haijun and Yang, Ming-Hsuan},
  year          = {2026},
  eprint        = {2612.20721},
  archivePrefix = {arXiv},
  url           = {https://arxiv.org/abs/2612.20721}
}
```
