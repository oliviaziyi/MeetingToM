
<h1 align="center">MeetingToM</h1>

<p align="center">
  <strong>Evaluating Multimodal LLMs on Theory-of-Mind Reasoning in Multi-Party Meetings</strong>
</p>

<p align="center">
  Ziyi Wang · Yuhang Wu · Dongxu Piao · Xingyu Liu · Tianhui Zhou · Miao Liu
</p>

<p align="center">
  <a href="https://oliviaziyi.github.io/MeetingToM-Project-Page/">🌐 Project Page</a> &nbsp;|&nbsp;
  <a href="https://aclanthology.org/2026.emnlp-main.586/">📄 Paper</a> &nbsp;|&nbsp;
  <a href="https://arxiv.org/abs/2607.19235">📖 arXiv</a> &nbsp;|&nbsp;
  <a href="https://huggingface.co/datasets/OliviaWang1101/MeetingToM">🤗 Dataset</a>
</p>

<p align="center">
  <img src="./assets/teaser.png" width="92%" alt="Pseudo-consensus and the three levels of Theory-of-Mind reasoning">
</p>

---

## 🔥 News

- **2026.10** 🎉 Published at EMNLP 2026 (Main Conference, Oral).
- **2026.08.28** 🚀 Released benchmark annotations, reconstruction scripts, evaluation code and documentation.
- **2026.07.21** 🌟 Released the paper on [arXiv](https://arxiv.org/abs/2607.19235).

## 👀 Overview

**MeetingToM** is a multimodal benchmark for evaluating Theory-of-Mind (ToM) reasoning in multi-party meetings. Drawing on verbal and non-verbal cues from the [AMI Meeting Corpus](https://groups.inf.ed.ac.uk/ami/corpus/), it examines social reasoning across three levels: individual mental states, interpersonal interactions, and group consensus.

The benchmark comprises **900 source bundles**, yielding **1,200 evaluation records** and **1,800 gold answers**.

<p align="center">
  <img src="./assets/task-overview.png" width="92%" alt="MeetingToM task definitions">
</p>

## 📈 Results

<p align="center">
  <img src="./assets/leaderboard.svg" width="100%" alt="MeetingToM main benchmark results">
</p>

<p align="center">
  <sub>Task 3.2 accuracy is conditional on a correct Task 3.1 prediction.</sub>
</p>

For further analysis, please refer to our [paper](https://aclanthology.org/2026.emnlp-main.586/).

<details>
<summary><b>Evaluation metrics</b></summary>

The protocol-informed human reference is not an estimate of average human performance.

| Task | Evaluation metrics |
| :--- | :--- |
| **STATE** | Accuracy, Macro-F1 |
| **YOU** | Accuracy and Macro-F1 for Q1 and Q2 separately |
| **CONSENSUS** | Q1 accuracy, conditional Q2 accuracy, two-step points accuracy |

For CONSENSUS, Q2 is evaluated conditionally on a correct Q1 prediction. The two-step score awards **0** points if Q1 is incorrect, **1** if only Q1 is correct, and **2** if both are correct.

The released evaluator reproduces the original core metrics across 52 validated model/variant runs.

</details>

## 📦 Dataset

The benchmark annotations are available on [Hugging Face](https://huggingface.co/datasets/OliviaWang1101/MeetingToM) and in this repository:

- [**STATE**](data/state.jsonl): 600 evaluation records.
- [**YOU**](data/you.jsonl): 300 evaluation records.
- [**CONSENSUS**](data/consensus.jsonl): 300 evaluation records.

Each task contains 300 source bundles. STATE contributes two independently evaluated 5-second clips per bundle, while YOU and CONSENSUS each contain two questions per record.

Each JSONL record contains benchmark identifiers, questions and answer options (`questions`), and adjudicated reference labels (`answers`). The [reconstruction metadata](metadata/reconstruction.jsonl) provides one corresponding media specification per evaluation record, without gold answers.

> [!IMPORTANT]
> MeetingToM does not redistribute AMI-derived video, audio, or standalone transcripts. Obtain authorised access to AMI separately and reconstruct the benchmark inputs locally. See [License](#license) for details.

## 💻 Quick Start

### Step 1. Get the benchmark

```bash
git clone https://github.com/oliviaziyi/MeetingToM.git
cd MeetingToM
```

Obtain the required video, `Mix-Headset` audio and, for transcript-conditioned experiments, the official manual annotations from the [AMI Meeting Corpus](https://groups.inf.ed.ac.uk/ami/corpus/).

Media reconstruction requires Python 3 and FFmpeg (available on your PATH). The evaluator uses only the Python standard library.

### Step 2. Reconstruct the media

```bash
python scripts/reconstruct.py \
  --ami_root /path/to/AMI \
  --audio_root /path/to/audio \
  --metadata metadata/reconstruction.jsonl \
  --output_dir /path/to/reconstructed_media \
  --all
```

Use `--id <evaluation_id>` instead of `--all` to reconstruct a single record.

The expected AMI directory layout and additional options are described in the [reconstruction guide](#reconstruction-notes).

### Step 3. Run inference

Run your model on the reconstructed inputs with the [evaluation prompts](prompts/evaluation.md). For transcript-conditioned experiments, align the official AMI annotations using `session_id` and `source_window`.

Save predictions as `<model>_<task>_<variant>.jsonl`, where the task is `state`, `you`, or `consensus` and the variant is `noprompt`, `cot`, or `eot`. For example:

```text
predictions/
├── mymodel_state_noprompt.jsonl
├── mymodel_you_noprompt.jsonl
└── mymodel_consensus_noprompt.jsonl
```

Example prediction records (illustrative model outputs, not reference labels):

```jsonl
{"metadata":{"bundle_name":"ES2002a_state0004","window_index":0},"Q1":"HESITATION"}
{"bundle_name":"ES2002a_you0002","Q1":"A","Q2":"SUPPORT"}
{"bundle_name":"ES2002a_consensus0009","Q1":"PSEUDO_CONSENSUS","Q2":"B"}
```

Place each example in its corresponding task file. For STATE, retain the **original source-bundle name** and `window_index` (0 or 1) in `metadata`; both windows use `Q1` as the prediction key. Do not pass gold answers or input-only prompts as model outputs.

### Step 4. Evaluate

```bash
python evaluation/evaluate.py \
  --gt data/state.jsonl \
  --gt data/you.jsonl \
  --gt data/consensus.jsonl \
  --pred_dir predictions \
  --out_dir results
```

The evaluator writes `results/overall_summary.csv`, with one row per model and prompting variant. Provide predictions for the full benchmark and inspect the reported coverage before comparing results.

## 📚 Documentation

| Resource | Description |
| :--- | :--- |
| [Annotation Guidelines](docs/annotation_guidelines.md) | Label definitions and annotation criteria |
| [Generation Protocol](docs/generation_protocol.md) | Benchmark construction and quality control |
| [Question Generation Prompts](prompts/question_generation.md) | Prompts used for question construction |
| [Evaluation Prompts](prompts/evaluation.md) | Prompts used in model evaluation |
| [Reconstruction Summary](metadata/reconstruction_summary.json) | Media specifications and layout |

<details>
<summary><b>Repository structure</b></summary>

```text
MeetingToM/
├── assets/        # README figures
├── data/          # Benchmark annotations
├── metadata/      # Media reconstruction specifications
├── scripts/       # Media reconstruction and mosaic utilities
├── evaluation/    # Official evaluator
├── docs/          # Annotation and generation documentation
├── prompts/       # Question generation and evaluation prompts
├── LICENSE-CODE
└── LICENSE-DATA
```

</details>

<a id="reconstruction-notes"></a>
<details>
<summary><b>Reconstruction notes</b></summary>

The scripts expect an authorised local copy of AMI with a layout such as:

```text
AMI_ROOT/
└── ES2002a/
    └── video/
        ├── ES2002a.Closeup1.avi
        ├── ES2002a.Closeup2.avi
        ├── ES2002a.Closeup3.avi
        ├── ES2002a.Closeup4.avi
        └── ES2002a.Corner.avi

AUDIO_ROOT/
└── ES2002a.Mix-Headset.wav
```

| Task | Visual input |
| :--- | :--- |
| STATE | Target participant close-up (first or last 5 seconds of the source window) |
| YOU-Q1 | Corner camera view |
| YOU-Q2 | 2×2 close-up mosaic |
| CONSENSUS-Q1/Q2 | Same 2×2 close-up mosaic |

The mosaic places Closeup1 and Closeup2 in the top row, and Closeup3 and Closeup4 in the bottom row. Session-specific participant mappings are provided in the metadata. YOU and CONSENSUS questions within a record share a temporal window.

Audio is taken from the corresponding `Mix-Headset` recording. Standard camera files are preferred over `_orig` variants when both exist.

All 1,200 evaluation records have unique IDs and matching reconstruction specifications. Representative reconstructed videos and audio were checked against the original benchmark media, subject to video re-encoding tolerance.

For additional options:

```bash
python scripts/reconstruct.py --help
python scripts/build_mosaic.py --help
```

Keep reconstructed AMI-derived media local.

</details>

## License

- **Code:** [MIT License](LICENSE-CODE).
- **Benchmark annotations and reconstruction metadata:** [CC BY 4.0](LICENSE-DATA).

These licenses apply only to materials released by the MeetingToM authors. AMI source media and annotations remain subject to the [AMI Meeting Corpus](https://groups.inf.ed.ac.uk/ami/corpus/) terms and are not covered by the MeetingToM licenses.

We thank the creators and maintainers of the AMI Meeting Corpus.

For questions or issues, please use the [GitHub issue tracker](https://github.com/oliviaziyi/MeetingToM/issues).

## Citation

If you find our work helpful, please consider citing our paper:

```bibtex
@inproceedings{wang-etal-2026-meetingtom,
  title     = {{MeetingToM}: Evaluating Multimodal {LLM}s on Theory-of-Mind Reasoning in Multi-Party Meetings},
  author    = {Wang, Ziyi and Wu, Yuhang and Piao, Dongxu and Liu, Xingyu and Zhou, Tianhui and Liu, Miao},
  booktitle = {Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing},
  year      = {2026},
  month     = oct,
  address   = {Budapest, Hungary},
  publisher = {Association for Computational Linguistics},
  pages     = {13396--13422},
  url       = {https://aclanthology.org/2026.emnlp-main.586/}
}
```
