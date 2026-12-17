

<div align="center">


# Beyond Exact Match: Semantically Reassessing Event Extraction by Large Language Models

</div>

<h5 align=center>

[![arXiv](https://img.shields.io/badge/arXiv-2410.09418v2-b31b1b.svg)](https://arxiv.org/abs/2410.09418)
[![hf](https://img.shields.io/badge/🤗-Hugging%20Face-blue.svg)](https://huggingface.co/datasets/Ralston/RAEE_reproduction_data)
[![License](https://img.shields.io/badge/Code%20License-Apache%202.0-yellow)](https://github.com/Lyfralston/RAEE?tab=Apache-2.0-1-ov-file#readme)
[![GitHub stars](https://img.shields.io/github/stars/Lyfralston/RAEE.svg?colorA=orange&colorB=orange&logo=github)](https://github.com/Lyfralston/RAEE)

</h5>

This is the repository for the paper [**Beyond Exact Match: Semantically Reassessing Event Extraction by Large Language Models**](https://arxiv.org/abs/2410.09418).

## 🔥 News

- **2026 Nov 28**: Paper is accepted by [TKDE](https://www.computer.org/csdl/journal/tk).
- **2025 Mar 4:** Paper is updated on [arXiv](https://arxiv.org/abs/2410.09418v2). Code and other resources are released.
- **2024 Oct 12:** Paper is available on [arXiv](https://arxiv.org/abs/2410.09418).

## 🔁 Reproduction of Reassessment Experiments in the Paper

1. Get predicted results of evaluated models and corresponding golden annotations. 

You can follow a unified event extraction training and testing framework [TextEE](https://github.com/ej0cl6/TextEE), applying its default settings to get these results and annotations. We provide these results and annotations in `test_data.tar` of [this huggingface repository](https://huggingface.co/datasets/Ralston/RAEE_reproduction_data/tree/main).

2. Generate reassessment data:

```
. scripts/gen_all_reassessment.sh
```

3. Let LLM to reassess. You need to provide your agent LLM's `BASE_URL` and `API_KEY` in `llm.py`, and then run:

```
. scripts/llm.sh
```

We provide the reassessing results in `gpt-4o-2024-05-13.tar` of [this huggingface repository](https://huggingface.co/datasets/Ralston/RAEE_reproduction_data/tree/main).

4. Reassess according to the evaluation results from LLMs:

```
. evaluate.sh
```

In this step, you may find that some results (~<1%) have formatting irregularities or cannot be parsed. This is caused by LLMs not always following the python format to generate outputs or other unexpected errors. To solve this problem, you can run `wrong_file.py`  to delete these results and reassess again.

## 🚀 Apply RAEE to Evaluate

RAEE can be easily applied to semantically evaluate other models in other datasets. You can follow several steps to do evaluation:

1. Format model's predictions and golden annotations. 

We follow the data format of [TextEE](https://github.com/ej0cl6/TextEE). You can find this format in [TextEE](https://github.com/ej0cl6/TextEE) or in `test_data.tar` file of [this huggingface repository](https://huggingface.co/datasets/Ralston/RAEE_reproduction_data/tree/main). The ideal file tree would be:

```
test_data/
--<model_name>/
----<dataset_1_name>/
------golds.json
------preds.json
```

2. Provide agent LLM's `BASE_URL` and `API_KEY` in `llm.py`. gpt-4o and deepseek-r1 series LLMs are recommended to do evaluation.
3. Run following command:

```
. scripts/raee.sh <model_name> <dataset_name> <task_name: ed/eae> <llm_agent>
```

For example:

```
. scripts/raee.sh oneie ace05 ed gpt-4o-2024-05-13
```

After that, you can get evaluation results in `reassessment_results.json` file.

## 📎 Citation

If you find this repository useful for your research, please cite our paper:


```bibtex
@ARTICLE{11820941,
  author={Lu, Yi-Fan and Mao, Xian-Ling and Lan, Tian and Wu, Zhijing and Xu, Chen and Gao, Xiaoyan and Huang, Heyan},
  journal={IEEE Transactions on Knowledge and Data Engineering}, 
  title={Beyond Exact Match: Semantically Reassessing Event Extraction by Large Language Models}, 
  year={2026},
  volume={},
  number={},
  pages={1-15},
  keywords={Modeling;Large language models;Computational linguistics;Conferences;Correlation;Generative Pre-trained transformer;Technology;Annotations;Labeling;Ranking (statistics);Event extraction;semantic similarity;semantic evaluation;llm-as-a-judge},
  doi={10.1109/TKDE.2026.3759190}
}
```

