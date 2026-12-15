<div align="center">

<h1><img src="site/assets/owl.webp" width="48" alt="" align="absmiddle"> BiSeek</h1>

**Repurposing Generative Video–Language Models for Fine-Grained Perception**

<p><a href="https://openreview.net/profile?id=~Deshui_Miao1">Deshui Miao</a><sup>1</sup> · <a href="https://openreview.net/profile?id=~Wenzhao_Gao1">Wenzhao Gao</a><sup>2</sup> · <a href="https://openreview.net/profile?id=~Xingsen_Huang1">Xingsen Huang</a><sup>3</sup> · <a href="https://openreview.net/profile?id=~Xin_Li24">Xin Li</a><sup>4,5,*</sup> · <a href="https://openreview.net/profile?id=~Haijun_Zhang1">Haijun Zhang</a><sup>1,*</sup> · <a href="https://openreview.net/profile?id=~Ming-Hsuan_Yang1">Ming-Hsuan Yang</a><sup>6</sup></p>

<p>
  <a href="https://arxiv.org/abs/2612.20721"><img src="https://img.shields.io/badge/arXiv-2612.20721-b31b1b" alt="arXiv 2612.20721"></a>
  <a href="https://yahooo-m.github.io/BiSeek/"><img src="https://img.shields.io/badge/Project_page-Demos-127763" alt="Project page"></a>
  <a href="https://huggingface.co/papers/2612.20721"><img src="https://img.shields.io/badge/Hugging_Face-Daily_Papers-ffce52" alt="Hugging Face Daily Papers"></a>
</p>

<strong>English</strong> · <a href="README_zh-CN.md">简体中文</a>

</div>

BiSeek uses one encoding of a video and a text query to locate events, track objects, or predict pixel masks across frames.

<p align="center">
  <a href="https://huggingface.co/papers/2612.20721"><img src="site/assets/readme/biseek.webp" width="704" alt="BiSeek-4B tracks a cyclist, locates a flip and separates two basketball players."></a><br>
  <a href="https://yahooo-m.github.io/BiSeek/#examples">Interactive demos</a> · <a href="https://yahooo-m.github.io/BiSeek/#film">Narrated film · 3:06</a> · <a href="https://yahooo-m.github.io/BiSeek/#method">Method</a> · <a href="https://yahooo-m.github.io/BiSeek/#benchmarks">Results</a>
</p>

## Release plan

- [x] [Project page source](site/), [videos](site/assets/) and [benchmark results](site/data/benchmark-results.csv)
- [ ] Model code and setup instructions
- [ ] Inference examples for all three tasks
- [ ] Evaluation scripts and reproduction guide

The demos use recorded predictions. Model code and checkpoints are not yet public.

## Examples

| Task | Query | Output |
| --- | --- | --- |
| Temporal grounding | When does she take a sip while holding a card? | [30.22–34.22 s](https://yahooo-m.github.io/BiSeek/#motion-vtg) |
| Spatio-temporal grounding | Which cow pushes the other from the left? | [Box trajectory](https://yahooo-m.github.io/BiSeek/assets/motion/stvg-cows-compare.mp4) |
| Referring segmentation | Which panda does the keeper move? | [Frame masks](https://yahooo-m.github.io/BiSeek/assets/showcase/panda-compare.mp4) |

<details>
<summary><strong>Method and preview notes</strong></summary>

Each video position can attend to the full query while retaining its time and spatial coordinates. BiSeek reads event boundaries from temporal features and box trajectories from spatial patches. For segmentation, the decoder also uses independently encoded image features.

The preview shows BiSeek-4B predictions. Two colors on separate targets indicate independent queries. Clips are retimed, boxes are interpolated between samples, and timestamps refer to the source videos.

<a href="https://yahooo-m.github.io/BiSeek/#method"><img src="site/assets/architecture.webp" width="920" alt="BiSeek architecture"></a>

</details>

<details>
<summary><strong>Benchmark results · BiSeek-2B and BiSeek-4B</strong></summary>

All scores are percentages. Higher is better.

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

[Full results (CSV)](site/data/benchmark-results.csv) · [Ablations](https://yahooo-m.github.io/BiSeek/#ablations)

</details>

<details>
<summary><strong>Local preview</strong></summary>

From the repository root, start a local server and open [the project page](http://127.0.0.1:8000/).

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

</details>

<details>
<summary><strong>Affiliations and citation</strong></summary>

<p><sup>1</sup> Harbin Institute of Technology, Shenzhen · <sup>2</sup> Alibaba · <sup>3</sup> Hainan University<br>
<sup>4</sup> Pengcheng Laboratory · <sup>5</sup> Pazhou Lab · <sup>6</sup> University of California, Merced</p>

<sup>*</sup> Corresponding authors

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

</details>
