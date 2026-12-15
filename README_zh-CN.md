<div align="center">

<h1><img src="site/assets/owl.webp" width="48" alt="" align="absmiddle"> BiSeek</h1>

**Repurposing Generative Video–Language Models for Fine-Grained Perception**

<p><a href="https://openreview.net/profile?id=~Deshui_Miao1">Deshui Miao</a><sup>1</sup> · <a href="https://openreview.net/profile?id=~Wenzhao_Gao1">Wenzhao Gao</a><sup>2</sup> · <a href="https://openreview.net/profile?id=~Xingsen_Huang1">Xingsen Huang</a><sup>3</sup> · <a href="https://openreview.net/profile?id=~Xin_Li24">Xin Li</a><sup>4,5,*</sup> · <a href="https://openreview.net/profile?id=~Haijun_Zhang1">Haijun Zhang</a><sup>1,*</sup> · <a href="https://openreview.net/profile?id=~Ming-Hsuan_Yang1">Ming-Hsuan Yang</a><sup>6</sup></p>

<p>
  <a href="https://arxiv.org/abs/2612.20721"><img src="https://img.shields.io/badge/arXiv-2612.20721-b31b1b" alt="arXiv 2612.20721"></a>
  <a href="https://yahooo-m.github.io/BiSeek/"><img src="https://img.shields.io/badge/Project_page-Demos-127763" alt="Project page"></a>
  <a href="https://huggingface.co/papers/2612.20721"><img src="https://img.shields.io/badge/Hugging_Face-Daily_Papers-ffce52" alt="Hugging Face Daily Papers"></a>
</p>

<a href="README.md">English</a> · <strong>简体中文</strong>

</div>

BiSeek 只需对视频和文字查询联合编码一次，即可定位事件、跟踪目标或逐帧分割物体。

<p align="center">
  <a href="https://huggingface.co/papers/2612.20721"><img src="site/assets/readme/biseek.webp" width="704" alt="BiSeek-4B 跟踪骑手、定位空翻片段并分割交错换位的两名球员。"></a><br>
  <a href="https://yahooo-m.github.io/BiSeek/#examples">交互演示</a> · <a href="https://yahooo-m.github.io/BiSeek/#film">论文讲解 · 3 分 06 秒</a> · <a href="https://yahooo-m.github.io/BiSeek/#method">方法图解</a> · <a href="https://yahooo-m.github.io/BiSeek/#benchmarks">评测结果</a>
</p>

## 发布计划

- [x] [项目页源码](site/)、[演示视频](site/assets/)和[评测数据](site/data/benchmark-results.csv)
- [ ] 模型代码与环境配置说明
- [ ] 三项任务的推理示例
- [ ] 评测脚本与复现指南

演示使用预先生成的预测结果，模型代码与权重尚未公开。

## 任务示例

| 任务 | 查询 | 输出 |
| --- | --- | --- |
| 视频时序定位 | 她什么时候拿着卡片喝水？ | [30.22–34.22 秒](https://yahooo-m.github.io/BiSeek/#motion-vtg) |
| 视频时空定位 | 哪头牛从左侧推挤另一头牛？ | [跟踪框轨迹](https://yahooo-m.github.io/BiSeek/assets/motion/stvg-cows-compare.mp4) |
| 指代视频目标分割 | 饲养员挪动的是哪只熊猫？ | [逐帧掩码](https://yahooo-m.github.io/BiSeek/assets/showcase/panda-compare.mp4) |

<details>
<summary><strong>方法图与演示说明</strong></summary>

每个视频位置都能读取完整查询，同时保留时间与空间索引。BiSeek 根据时间特征定位事件边界，利用空间图块预测目标轨迹。分割解码器还会读取独立编码的图像特征。

首页动图展示 BiSeek-4B 的预测。两个目标的颜色分别对应两条独立查询。视频经过变速剪辑，跟踪框在采样帧之间插值，时间戳对应原视频。

<a href="https://yahooo-m.github.io/BiSeek/#method"><img src="site/assets/architecture.webp" width="920" alt="BiSeek 方法总图"></a>

</details>

<details>
<summary><strong>评测结果 · BiSeek-2B 与 BiSeek-4B</strong></summary>

以下指标均以百分数表示，数值越高越好。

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

[完整评测表（CSV）](site/data/benchmark-results.csv) · [消融实验](https://yahooo-m.github.io/BiSeek/#ablations)

</details>

<details>
<summary><strong>本地预览</strong></summary>

在仓库根目录启动本地服务，然后打开[项目页](http://127.0.0.1:8000/)。

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

</details>

<details>
<summary><strong>作者单位与引用</strong></summary>

<p><sup>1</sup> Harbin Institute of Technology, Shenzhen · <sup>2</sup> Alibaba · <sup>3</sup> Hainan University<br>
<sup>4</sup> Pengcheng Laboratory · <sup>5</sup> Pazhou Lab · <sup>6</sup> University of California, Merced</p>

<sup>*</sup> 通讯作者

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
