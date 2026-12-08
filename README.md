
<h1 align="center">MeetingToM: Evaluating Multimodal LLMs on Theory-of-Mind Reasoning in Multi-Party Meetings</h1>

<p align="center">
  <strong>EMNLP 2026 · Main Conference · Oral</strong>
</p>

<p align="center">
  Ziyi Wang, Yuhang Wu, Dongxu Piao, Xingyu Liu, Tianhui Zhou, Miao Liu
</p>

<p align="center">
  <a href="https://oliviaziyi.github.io/MeetingToM-Project-Page/">🌐 Project Page</a> &nbsp;·&nbsp;
  <a href="https://aclanthology.org/2026.emnlp-main.586/">📄 Paper</a> &nbsp;·&nbsp;
  <a href="https://arxiv.org/abs/2607.19235">📖 arXiv</a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/datasets/OliviaWang1101/MeetingToM">🤗 Dataset</a>
</p>

<p align="center">
  <img src="./assets/teaser.png" width="95%" alt="MeetingToM">
</p>

<p align="center">
  <b>900</b> Source Bundles &nbsp;|&nbsp;
  <b>1,200</b> Evaluation Records &nbsp;|&nbsp;
  <b>1,800</b> Gold Answers
</p>

---

## 🔥 News

- **[2026.10]** 🎉 MeetingToM has been published at EMNLP 2026 (Main Conference, Oral). [Paper](https://aclanthology.org/2026.emnlp-main.586/)
- **[2026.08.28]** 🚀 We released the MeetingToM benchmark, including annotations, media reconstruction scripts, evaluation code, and documentation.
- **[2026.07.21]** 🌟 Our paper is now available on [arXiv](https://arxiv.org/abs/2607.19235).

## 👀 About MeetingToM

**MeetingToM** is a multimodal benchmark for evaluating Theory-of-Mind (ToM) reasoning in naturalistic multi-party meetings. It goes beyond visual recognition and dialogue understanding to examine whether multimodal large language models (MLLMs) can reason about participants' mental states, interpersonal relationships, and group dynamics.

A central challenge is **pseudo-consensus**: apparent agreement accompanied by subtle cues of dissent. MeetingToM examines such social phenomena through a three-level task hierarchy, drawing on verbal and non-verbal cues from the [AMI Meeting Corpus](https://groups.inf.ed.ac.uk/ami/corpus/).

<p align="center">
  <img src="./assets/task-overview.png" width="100%" alt="Overview of the three MeetingToM tasks">
</p>

| Level | Task | Questions | Records | Gold Answers |
| :--- | :--- | :--- | ---: | ---: |
| Subject | **STATE** | Mental state | 600 | 600 |
| Dyadic | **YOU** | Addressee; conversational stance | 300 | 600 |
| Group | **CONSENSUS** | Consensus quality; dissenter | 300 | 600 |
| | **Total** | | **1,200** | **1,800** |

Each task contains 300 source bundles. STATE contributes two independently evaluated 5-second clips per bundle, while YOU and CONSENSUS each contribute two questions per record.

## 📦 Dataset

The benchmark annotations are available on [Hugging Face](https://huggingface.co/datasets/OliviaWang1101/MeetingToM) and in this repository:

- [STATE](data/state.jsonl)
- [YOU](data/you.jsonl)
- [CONSENSUS](data/consensus.jsonl)

Each JSONL record contains benchmark identifiers, questions and answer options (`questions`), and adjudicated reference labels (`answers`).

The [reconstruction metadata](metadata/reconstruction.jsonl) provides one corresponding media specification per evaluation record, without gold answers.

> [!IMPORTANT]
> MeetingToM does not redistribute AMI-derived video, audio, or standalone transcripts. Users must obtain authorised access to AMI separately and reconstruct the benchmark inputs locally. See [License](#license) for details.

## 💻 Evaluate Your Model

### Step 1. Get the Benchmark

Clone this repository:

```bash
git clone https://github.com/oliviaziyi/MeetingToM.git
cd MeetingToM
```

Obtain the required video and `Mix-Headset` audio files from the [AMI Meeting Corpus](https://groups.inf.ed.ac.uk/ami/corpus/).

For transcript-conditioned experiments, obtain the official AMI manual annotations.

Media reconstruction requires Python 3 and FFmpeg. The evaluator uses only the Python standard library.

### Step 2. Reconstruct the Media

```bash
python scripts/reconstruct.py \
  --ami_root /path/to/AMI \
  --audio_root /path/to/audio \
  --metadata metadata/reconstruction.jsonl \
  --output_dir /path/to/reconstructed_media \
  --all
```

Use `--id <evaluation_id>` instead of `--all` to reconstruct a single record.

See the [reconstruction notes](#reconstruction-notes) for the expected AMI directory layout and media specifications.

### Step 3. Run Inference

Run your model on the reconstructed inputs using the [evaluation prompts](prompts/evaluation.md).

For transcript-conditioned experiments, align the official AMI annotations using `session_id` and `source_window`.

Save model predictions in JSONL files using the following naming convention:

```text
<model>_<task>_<variant>.jsonl
```

Supported task names are `state`, `you`, and `consensus`. Prompting variants include `noprompt`, `cot`, and `eot`.

For example:

```text
predictions/
├── mymodel_state_noprompt.jsonl
├── mymodel_you_noprompt.jsonl
└── mymodel_consensus_noprompt.jsonl
```

Example prediction records:

**STATE**

```json
{"metadata":{"bundle_name":"ES2002a_state0004","window_index":0},"Q1":"HESITATION"}
```

**YOU**

```json
{"bundle_name":"ES2002a_you0002","Q1":"A","Q2":"SUPPORT"}
```

**CONSENSUS**

```json
{"bundle_name":"ES2002a_consensus0009","Q1":"PSEUDO_CONSENSUS","Q2":"B"}
```

These are illustrative model predictions, not reference labels.

For STATE, retain the original source-bundle name and `window_index` (0 or 1) in `metadata`. Both windows use `Q1` as the prediction key.

### Step 4. Evaluate

Run the official evaluator:

```bash
python evaluation/evaluate.py \
  --gt data/state.jsonl \
  --gt data/you.jsonl \
  --gt data/consensus.jsonl \
  --pred_dir predictions \
  --out_dir results
```

The evaluator generates:

```text
results/overall_summary.csv
```

Each row corresponds to a model and prompting variant. For fair comparison, provide predictions for the complete benchmark and check the reported evaluation coverage.

## 📈 Results

<p align="center">
  <img src="./assets/leaderboard.svg" width="100%" alt="MeetingToM main benchmark results">
</p>

*Task 3.2 accuracy is conditional on a correct Task 3.1 prediction. The human reference is protocol-informed and does not represent average human performance.*

For detailed experimental results and further analyses, please refer to our [paper](https://aclanthology.org/2026.emnlp-main.586/).

<details>
<summary><b>Evaluation metrics</b></summary>

| Task | Metrics |
| :--- | :--- |
| **STATE** | Accuracy, Macro-F1 |
| **YOU** | Accuracy and Macro-F1 for Q1 and Q2 separately |
| **CONSENSUS** | Q1 accuracy, conditional Q2 accuracy, two-step points accuracy |

For CONSENSUS, the two-step scoring protocol awards:

- **0 points:** Q1 is incorrect.
- **1 point:** Q1 is correct, but Q2 is incorrect.
- **2 points:** Both Q1 and Q2 are correct.

The public evaluator was regression-tested against the original implementation across 52 common model/variant runs, with no differences in the public core metrics.

</details>

## 📚 Documentation

| Resource | Description |
| :--- | :--- |
| [Annotation Guidelines](docs/annotation_guidelines.md) | Label definitions and annotation criteria |
| [Generation Protocol](docs/generation_protocol.md) | Benchmark construction and quality control |
| [Question Generation Prompts](prompts/question_generation.md) | Prompts used for question construction |
| [Evaluation Prompts](prompts/evaluation.md) | Prompts used for model evaluation |
| [Reconstruction Summary](metadata/reconstruction_summary.json) | Media specifications and layout |

<details>
<summary><b>Repository structure</b></summary>

```text
MeetingToM/
├── assets/
│   ├── teaser.png
│   ├── task-overview.png
│   └── leaderboard.svg
├── data/
│   ├── state.jsonl
│   ├── you.jsonl
│   └── consensus.jsonl
├── metadata/
│   ├── reconstruction.jsonl
│   └── reconstruction_summary.json
├── scripts/
│   ├── reconstruct.py
│   └── build_mosaic.py
├── evaluation/
│   └── evaluate.py
├── docs/
│   ├── annotation_guidelines.md
│   └── generation_protocol.md
├── prompts/
│   ├── question_generation.md
│   └── evaluation.md
├── LICENSE-CODE
├── LICENSE-DATA
└── README.md
```

</details>

<a id="reconstruction-notes"></a>
<details>
<summary><b>Reconstruction notes</b></summary>

The reconstruction scripts expect an authorised local copy of AMI with a directory layout such as:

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

| Task | Visual Input |
| :--- | :--- |
| STATE | Target participant close-up (first or last 5 seconds of the source window) |
| YOU-Q1 | Corner camera view |
| YOU-Q2 | 2×2 close-up mosaic |
| CONSENSUS-Q1/Q2 | Same 2×2 close-up mosaic |

The mosaic places Closeup1 and Closeup2 in the top row, and Closeup3 and Closeup4 in the bottom row.

Session-specific participant mappings are provided in the reconstruction metadata. YOU and CONSENSUS questions within each record share the same temporal window.

Audio is taken from the corresponding `Mix-Headset` recording. Standard camera files are preferred over `_orig` variants when both exist.

All 1,200 evaluation records have unique IDs and matching reconstruction specifications. Representative reconstructed videos and audio were checked against the original benchmark media, subject to video re-encoding tolerance.

For additional options:

```bash
python scripts/reconstruct.py --help
python scripts/build_mosaic.py --help
```

Reconstructed AMI-derived media should remain local.

</details>

## License

- **Code:** [MIT License](LICENSE-CODE).
- **Benchmark annotations and reconstruction metadata:** [CC BY 4.0](LICENSE-DATA).

These licenses apply only to materials released by the MeetingToM authors. AMI source media and annotations remain subject to the [AMI Meeting Corpus](https://groups.inf.ed.ac.uk/ami/corpus/) terms and are not covered by the MeetingToM licenses.

We thank the creators and maintainers of the AMI Meeting Corpus.

For questions or issues, please use the [GitHub issue tracker](https://github.com/oliviaziyi/MeetingToM/issues).

## Citation

If you find MeetingToM useful in your research, please consider citing our work.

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
