<div align="center">

<img src="assets/owl.webp" alt="BiSeek" width="84">

# BiSeek

### Repurposing Generative Video–Language Models for Fine-Grained Perception

<p><a href="https://openreview.net/profile?id=~Deshui_Miao1">Deshui Miao</a><sup>1</sup> · <a href="https://openreview.net/profile?id=~Wenzhao_Gao1">Wenzhao Gao</a><sup>2</sup> · <a href="https://openreview.net/profile?id=~Xingsen_Huang1">Xingsen Huang</a><sup>3</sup> · <a href="https://openreview.net/profile?id=~Xin_Li24">Xin Li</a><sup>4,5,*</sup> · <a href="https://openreview.net/profile?id=~Haijun_Zhang1">Haijun Zhang</a><sup>1,*</sup> · <a href="https://openreview.net/profile?id=~Ming-Hsuan_Yang1">Ming-Hsuan Yang</a><sup>6</sup></p>
<p><sup>1</sup> Harbin Institute of Technology, Shenzhen · <sup>2</sup> Alibaba · <sup>3</sup> Hainan University<br>
<sup>4</sup> Pengcheng Laboratory · <sup>5</sup> Pazhou Lab · <sup>6</sup> University of California, Merced</p>
<p><sup>*</sup> 通讯作者</p>

<p>
  <a href="https://arxiv.org/abs/2612.20721"><img src="https://img.shields.io/badge/arXiv-2612.20721-b31b1b" alt="arXiv 2612.20721"></a>
  <a href="https://yahooo-m.github.io/BiSeek/"><img src="https://img.shields.io/badge/Project_page-Demos-127763" alt="Project page"></a>
  <a href="https://huggingface.co/papers/2612.20721"><img src="https://img.shields.io/badge/Hugging_Face-Daily_Papers-ffce52" alt="Hugging Face Daily Papers"></a>
  <a href="assets/benchmark-results.csv"><img src="https://img.shields.io/badge/Results-CSV-4560a4" alt="Benchmark results (CSV)"></a>
</p>

<a href="README.md">English</a> · <strong>简体中文</strong>

</div>

**BiSeek** 根据文字描述定位事件的起止时间、跟踪目标的位置，或逐帧分割目标。给定一段视频和一条查询，所有时刻的预测都复用同一次视频与文本的双向编码。

<p align="center">
  <a href="https://huggingface.co/papers/2612.20721"><img src="assets/readme/biseek.webp" width="704" alt="BiSeek-4B 的跳伞、骑行、跳绳和街球预测。"></a>
</p>

<p align="center">
  <a href="https://yahooo-m.github.io/BiSeek/#examples">交互对比</a> · <a href="https://yahooo-m.github.io/BiSeek/#film">论文讲解视频 · 3 分 06 秒</a> · <a href="https://yahooo-m.github.io/BiSeek/#method">方法图解</a> · <a href="#发布计划">发布计划</a>
</p>

动图展示 BiSeek-4B 的预测。画面中用两种颜色区分的目标来自两条独立查询。视频经过变速剪辑，跟踪框在相邻采样帧之间插值，时间戳对应原视频。

## 发布计划

- [x] [论文](https://arxiv.org/abs/2612.20721)、[项目主页](https://yahooo-m.github.io/BiSeek/)和[演示视频](https://huggingface.co/papers/2612.20721)
- [x] [项目页源码](index.html)、[可视化样例](assets/examples/)、[评测结果](assets/benchmark-results.csv)和[消融实验图表](https://yahooo-m.github.io/BiSeek/#ablations)
- [ ] 模型代码与环境配置说明
- [ ] 三项任务的推理示例
- [ ] 评测脚本与结果复现说明

当前仓库包含静态项目页和预先生成的预测结果。模型代码和权重尚未公开，具体发布日期待定。

## 三个案例看懂三项任务

| 任务 | 观察重点 | 查看结果 |
| --- | --- | --- |
| 视频时序定位（VTG） | 女子两次喝水，哪一次手里拿着卡片？标注区间为 **30–34 秒**，BiSeek-4B 预测为 **30.22–34.22 秒**。 | [对比时间轴](https://yahooo-m.github.io/BiSeek/#motion-vtg) |
| 视频时空定位（STVG） | 两头牛靠在一起，跟踪左侧主动推挤另一头牛的目标。 | [对比跟踪框](https://yahooo-m.github.io/BiSeek/assets/motion/stvg-cows-compare.mp4) |
| 指代视频目标分割（RVOS） | 画面里有两只熊猫，逐帧分割饲养员挪动的那只。 | [对比分割结果](https://yahooo-m.github.io/BiSeek/assets/showcase/panda-compare.mp4) |

[浏览更多案例](https://yahooo-m.github.io/BiSeek/#examples) · [观看完整讲解](https://yahooo-m.github.io/BiSeek/assets/biseek-film.mp4) · [查看视频章节](assets/chapters/chapters.vtt)

## 方法概览

当视频排在查询文本之前时，因果注意力使视频位置无法读取后面的文字。BiSeek 让视频和文本中的每个有效位置都能读取完整输入，同时保留视频原有的时间和空间索引。

<a href="https://yahooo-m.github.io/BiSeek/#method"><img src="assets/architecture.webp" width="940" alt="BiSeek 对视频和查询进行双向编码，分别预测时间区间、目标框轨迹和分割掩码。"></a>

- **时间区间**根据时间单元的边界特征确定事件的开始和结束。
- **目标轨迹**利用各时刻的空间图块特征定位目标框。
- **分割掩码**结合查询特征、时间边界特征和独立编码的图像特征生成。

[查看交互式方法图和注意力可视化](https://yahooo-m.github.io/BiSeek/#method)

## 评测结果

以下得分均为百分数，数值越高越好。每行使用相同的数据划分和指标对比两个模型规模。

| 任务 | 数据集 | 指标 | BiSeek-2B | BiSeek-4B |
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

[完整对比数据（CSV）](assets/benchmark-results.csv) · [交互图表](https://yahooo-m.github.io/BiSeek/#benchmarks) · [消融实验](https://yahooo-m.github.io/BiSeek/#ablations)

## 在本地查看项目页

在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，然后打开[本地项目页](http://127.0.0.1:8000/)。网页直接读取 [assets](assets/) 中的预测结果，无需下载模型或使用 GPU。

## 引用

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
