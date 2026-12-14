[← Model index](../../MODELS.md) · [Comparisons](../../comparisons/README.md)

# DeepSeek V4.1 Flash 1214 Uncensored

DeepSeek V4.1 Flash 1214 is the December 14, 2026 update to Flash 1017. RouterHub lists a hosted 1214 Uncensored preview and a Hugging Face repository for its abliterated variant. The repository contains configuration and documentation.

[What it’s good for](#what-its-good-for) · [Downloads](#downloads) · [Benchmarks](#original-release-baseline) · [FAQ](#faq)

**Original model:** [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)

## What it’s good for

- **Multi-step coding:** Try 1214 on work with several build, test or tool steps. DeepSeek reports fewer waits with parallel tool calls and 61.1 versus 39.2 on Terminal-Bench 4.1 for the original releases.
- **Comparing Flash revisions:** Keep the exact API model IDs or pinned weight revisions in your results. The [1214 vs 1017 comparison](../../comparisons/deepseek-1214-vs-1017.md) separates the official scores, hosted listings and local files.

**Tradeoff:** DeepSeek's release scores apply to the original weights. Use your own tasks to compare the hosted preview with 1017 or with a local edit.

**Start with:** Try the hosted preview for coding or batch work. The Hugging Face listing below gives the model's configuration; it has no downloadable weights at the pinned revision.

## Downloads

Community releases related to this model. They are separate from the hosted weights.

| Checkpoint | Format / precision | Weight size | Files |
|:--|:--|--:|:--|
| [routerhub/DeepSeek-V4.1-Flash-1214-abliterated](../../models/routerhub-DeepSeek-V4.1-Flash-1214-abliterated/README.md) | Config only | No weights | [View files](https://huggingface.co/routerhub/DeepSeek-V4.1-Flash-1214-abliterated/tree/38e29cdc73ed5055892ab1bc0aae7f87fe8d5e55) |

[Compare file sizes and formats](../../CHECKPOINTS.md). Weight size is not runtime memory.

## Hosted API

`deepseek-v4.1-flash-1214-uncensored` · Preview

| Input / 1M | Output / 1M | Listed context |
|---:|---:|---:|
| $0.15 | $0.60 | 1,000,000 |

[View this model on RouterHub](https://routerhub.si/models/deepseek-v4.1-flash-1214-uncensored) · [curl and Python quickstart](../../docs/05-api-access.md) · [Catalogue source](https://routerhub.si/models.json)

[Compare the two listings](../../comparisons/deepseek-1214-vs-1017.md)

## Original release baseline

Scores for **DeepSeek V4.1 Flash 1214**, not the community edits or hosted listing above.

| Benchmark | Score | Source |
|:--|--:|:--|
| Terminal-Bench 4.1 | 61.1 | [DeepSeek](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/8108c1f477ea07125394e8be834696f6f9b13cfe/README.md) |
| Terminal-Bench Science 0.1 | 46.5 | [DeepSeek](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/8108c1f477ea07125394e8be834696f6f9b13cfe/README.md) |
| SWE-sweep | 13.1 | [DeepSeek](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/8108c1f477ea07125394e8be834696f6f9b13cfe/README.md) |
| OSWorld V2.1 | 83.3 | [DeepSeek](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/8108c1f477ea07125394e8be834696f6f9b13cfe/README.md) |
| THU-ResearchMath | 65.7 | [DeepSeek](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/8108c1f477ea07125394e8be834696f6f9b13cfe/README.md) |

## FAQ

### What is the DeepSeek 1214 API model ID?

DeepSeek's official API still uses [`deepseek-flash`](https://api-docs.deepseek.com/updates/#deepseek-v41-flash-1214-update) for the original release. RouterHub lists `deepseek-v4.1-flash-1214-uncensored` as a separate hosted preview.

### Where are the DeepSeek 1214 Abliterated files?

[RouterHub on Hugging Face](https://huggingface.co/routerhub/DeepSeek-V4.1-Flash-1214-abliterated) is the listing for the abliterated variant. Its pinned revision has configuration and documentation without weight shards.

### Is the 1214 build FP8, and how large are the weights?

RouterHub's config lists FP8 quantization with FP4 experts. The original DeepSeek 1214 weights total 510.3 GB across 48 shards. RouterHub's Hugging Face listing does not contain those weight files, so 510.3 GB is an original-release reference size.

[Full index](../../MODELS.md) · [Rankings](../../RANKINGS.md)
