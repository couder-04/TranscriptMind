<p align="center"><img src=".github/banner.svg" width="100%" alt="TranscriptMind: Long videos into short summaries" /></p>

# TranscriptMind

A study of how to summarize long YouTube transcripts, from extractive TextRank to PEGASUS, BART and T5.

**Status: literature review done, pipeline not built.** Notebooks `01` to `11` are empty placeholders for the stages below.

```mermaid
flowchart LR
  A[Transcript] -.-> B[Clean and split]
  B -.-> C[TextRank]
  B -.-> D[BART, PEGASUS, T5]
  C -.-> E[Evaluate and compare]
  D -.-> E
```

## What is here

- [`Model/00_literature_review.ipynb`](Model/00_literature_review.ipynb): notes and small experiments on extractive and abstractive summarization, including TextRank in spaCy and a PEGASUS run with Hugging Face Transformers.
- [`docs/YouTube_Transcript_Summarizer_Roadmap_v2.pdf`](docs/YouTube_Transcript_Summarizer_Roadmap_v2.pdf): the plan for the remaining stages.

## Planned stages

| Notebook | Stage |
| --- | --- |
| `01` to `03` | Extract transcripts, clean them, explore the data |
| `04` to `07` | Summarize with TextRank, BART, PEGASUS and T5 |
| `08` | Split transcripts that exceed a model's context |
| `09` to `11` | Evaluate, compare and conclude |
