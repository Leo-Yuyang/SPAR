# SPAR: Learning VLM Risk from Structured Peer Agreement

**ICLR 2027** · [Paper (PDF)](https://openreview.net/pdf?id=UXvjrUh7KS) · [OpenReview](https://openreview.net/forum?id=UXvjrUh7KS)

Yuyang Liu, Meng Cao, Jian Zhang, Haoze Zhao  
Mohamed bin Zayed University of Artificial Intelligence

> [!NOTE]
> **Code release planned for mid-January 2027.** We are preparing the SPAR implementation for public release and will post it in this repository.

## How SPAR works

When three vision-language models disagree with a fourth, do they all give the same alternative answer, or does each give a different one? Counting disagreements alone treats these two cases alike.

SPAR uses both the pattern of agreement among models and their relative confidence to estimate how likely a designated model's answer is to be wrong. The answer stays fixed. The risk score helps decide whether to accept it or abstain.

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
