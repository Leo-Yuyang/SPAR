<h1 align="center">SPAR</h1>
<p align="center">
  <strong>Learning VLM Risk from Structured Peer Agreement</strong><br>
  Yuyang Liu · Meng Cao · Jian Zhang · Haoze Zhao<br>
  <sub>Mohamed bin Zayed University of Artificial Intelligence</sub>
</p>
<p align="center">
  <strong>ICLR 2027</strong> &nbsp;·&nbsp; <a href="https://openreview.net/pdf?id=UXvjrUh7KS">Paper (PDF)</a> &nbsp;·&nbsp; <a href="https://openreview.net/forum?id=UXvjrUh7KS">OpenReview</a> &nbsp;·&nbsp; <a href="#citation">BibTeX</a>
</p>
<p align="center"><em>Code release planned for mid-January 2027.</em></p>

## Same disagreement, different risk

A vision-language model counts **two cars**. Would you trust it equally if three other models answered **3, 3, 3** or **1, 3, 5**? All three disagree with the original answer in both cases. Only the first group agrees on an alternative.

**SPAR** uses this distinction and the models’ relative confidence to decide when to accept the original answer and when to abstain. It never changes the answer.

<p align="center">
  <img src="assets/overview.png" width="100%" alt="SPAR compares the original answer with three peer answers, measures agreement among the peers, and estimates the risk of accepting the original answer.">
</p>

## What changes in practice?

**New models and datasets.** When both the model family and dataset changed, SPAR reduced macro-AURC by **7.05%** compared with Consensus Entropy. It improved all four combinations without retraining. AURC measures the average error rate as we vary the fraction of answers we accept. Lower is better.

<details>
<summary>See all four comparisons</summary>

| Model | Dataset | Consensus Entropy ↓ | SPAR ↓ |
| :--- | :--- | ---: | ---: |
| GLM-4.1V | TextVQA | 0.1043 | **0.0940** |
| GLM-4.1V | VizWiz | 0.3544 | **0.3194** |
| Llama-3.2 | TextVQA | 0.1119 | **0.1070** |
| Llama-3.2 | VizWiz | 0.3229 | **0.3101** |
| **Macro average** | | 0.2234 | **0.2076** |

</details>

**Generation cost.** SPAR calls each of four models once. On the efficiency subset, it used **9.96 GPU seconds** per example versus **100.31** for SCoOP (k = 10), a **10.1× speedup** in generation.

<p align="center">
  <img src="assets/efficiency.png" width="540" alt="SPAR achieves the largest reduction in macro-AURC while using the same inference time as Consensus Entropy. SCoOP with ten samples uses about ten times as much compute."><br>
  <sub>Higher is better and farther left is faster. The vertical axis measures improvement over SL(norm). Larger bubbles mean more model calls.</sub>
</p>

## Citation

```bibtex
@inproceedings{liu2027spar,
  title     = {{SPAR}: Learning {VLM} Risk from Structured Peer Agreement},
  author    = {Liu, Yuyang and Cao, Meng and Zhang, Jian and Zhao, Haoze},
  booktitle = {International Conference on Learning Representations},
  year      = {2027},
  url       = {https://openreview.net/forum?id=UXvjrUh7KS}
}
```
