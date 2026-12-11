# 500xCompressor, visualized (unofficial)

I am not an author of the paper and not connected to its authors. I read "500xCompressor: Generalized Prompt Compression for Large Language Models" and drew it to understand it.

## What is inside

- [index.html](index.html): my 3D (three-dimensional) page of one model layer in a single file, also live at [posttoska.github.io/500xcompressor-visualization](https://posttoska.github.io/500xcompressor-visualization/)
- [guide.ipynb](guide.ipynb): an English guide made of cut-outs from my slides and clips from the page, each with a short explanation
- [slides/](slides/): my slides 5 to 8 as images
- [paper/](paper/): the paper as published at ACL (Association for Computational Linguistics) 2025
- [media/](media/): the clips, cut-outs and stills the guide uses

![All 32 score products of one layer at q = 4](media/clips/c07_scores_all_500x.gif)

## The paper

Zongqian Li, Yixuan Su, Nigel Collier (University of Cambridge). 2025. 500xCompressor: Generalized Prompt Compression for Large Language Models. In Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 25081-25091, Vienna, Austria. Association for Computational Linguistics.

- [ACL Anthology page](https://aclanthology.org/2025.acl-long.1219/)
- [Paper file](https://aclanthology.org/2025.acl-long.1219.pdf)
- [DOI (Digital Object Identifier)](https://doi.org/10.18653/v1/2025.acl-long.1219)
- [Talk video on the ACL Anthology](https://aclanthology.org/2025.acl-long.1219.mp4)
- [arXiv](https://arxiv.org/abs/2408.03094)
- [Official code](https://github.com/ZongqianLi/500xCompressor)
- [Models (Hugging Face collection)](https://huggingface.co/collections/ZongqianLi/500xcompressor-66b24b2db2efe5732539a3d3), linked from the official code; it listed no models on 2026-12-11
- [ArxivQA dataset](https://huggingface.co/datasets/ZongqianLi/ArxivQA), linked from the official code; not publicly reachable on 2026-12-11
- [ICAE (In-context Autoencoder) paper](https://arxiv.org/abs/2307.06945) and [ICAE code](https://github.com/getao/icae)
- [LLaMA-3-8B-Instruct model card](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct) (Meta's Llama 3 model with 8 billion parameters); the layer and head numbers are in the model's configuration file, config.json

The copy in paper/ is unchanged. ACL materials from 2016 on are under the [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) license.

## Credits

The attention diagram on slide 5, under my hand-drawn notes, is not from the paper: it comes from an older course I took in Germany, and I also used it in [language-model-prototype](https://github.com/posttoska/language-model-prototype). Everything else on the slides and the 3D page was made for this visualization.

## Two notes

MY-ICAE MIX on the slides and the page is my own variant in the ICAE style: the memory enters once, as 16 input vectors, instead of as stored K (key) and V (value) rows in every layer.

Slide 8 still has a few 16+q labels where 500xCompressor has q, the number of question tokens; the guide points them out.

## Open the 3D page

Open the [live page](https://posttoska.github.io/500xcompressor-visualization/), or download index.html and open it in a browser: it is one file and works offline. The guide lists the keys in its section "Try the 3D page".
