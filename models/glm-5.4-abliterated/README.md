[← Model index](../../MODELS.md) · [Comparisons](../../comparisons/README.md)

# GLM 5.4 Abliterated

GLM 5.4 Abliterated is a hosted weight edit of Z.ai's [GLM-5.4 Loop Transformer](https://huggingface.co/zai-org/GLM-5.4). RouterHub lists `glm-5.4-abliterated` for Chat Completions. For a local alternative, AtomicChat publishes separate uncensored GGUF files.

[What it’s good for](#what-its-good-for) · [Downloads](#downloads) · [Benchmarks](#original-release-baseline) · [FAQ](#faq)

**Original model:** [zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4)

## What it’s good for

- **Coding across files:** Try it on changes that require reading tests, source files and a specification together. Check the result with the project's own tests.
- **Visual debugging:** RouterHub lists text and image inputs for the abliterated ID. Send a screenshot alongside a UI issue to compare the rendered layout with the intended behavior.

**Tradeoff:** The hosted listing and the downloadable GGUF come from different publishers. Check the [GLM-5.4 license](https://huggingface.co/zai-org/GLM-5.4/blob/e123c583d8cea643b7fec941d9b4b925a4ca4c2b/LICENSE) and the build's terms before deployment.

**Start with:** For API access, check the [hosted listing](#hosted-api). For local use, pick one complete GGUF set and check your runner's GLM-5.4 support. [Compare GLM 5.4 and 5.3](../../families/glm/README.md).

## Downloads

Community releases related to this model. They are separate from the hosted weights.

| Checkpoint | Format / precision | Weight size | Files |
|:--|:--|--:|:--|
| [routerhub/GLM-5.4-Abliterated](../../models/routerhub-GLM-5.4-Abliterated/README.md) | Config only | No weights | [View files](https://huggingface.co/routerhub/GLM-5.4-Abliterated/tree/4d66168ff227d18a96395144b7690604562487fa) |
| [AtomicChat/GLM-5.4-Uncensored-GSQ-RCO-GGUF](../../models/AtomicChat-GLM-5.4-Uncensored-GSQ-RCO-GGUF/README.md) | GGUF IQ1_M<br>GGUF IQ2_XXS | 185.0 GB<br>211.4 GB | [View files](https://huggingface.co/AtomicChat/GLM-5.4-Uncensored-GSQ-RCO-GGUF/tree/b04203c9b2245db6932e1792c597ae6b2e25a4b6) |

[Compare file sizes and formats](../../CHECKPOINTS.md). Weight size is not runtime memory.

## Hosted API

`glm-5.4-abliterated` · Available

| Input / 1M | Output / 1M | Listed context |
|---:|---:|---:|
| $1.00 | $2.00 | 1,048,576 |

[View this model on RouterHub](https://routerhub.si/models/glm-5.4-abliterated) · [curl and Python quickstart](../../docs/05-api-access.md) · [Catalogue source](https://routerhub.si/models.json)

## Original release baseline

Scores for **GLM-5.4 (Max)**, not the community edits or hosted listing above.

| Benchmark | Score | Source |
|:--|--:|:--|
| Intelligence Index v5.1.1 | 37.0 | [Artificial Analysis](https://artificialanalysis.ai/models/glm-5-4) |

## FAQ

### Is GLM 5.4 Uncensored the same API model as GLM 5.4 Abliterated?

RouterHub lists two IDs. `glm-5.4-abliterated` supports text and image inputs. The [glm-5.4-uncensored listing](https://routerhub.si/models/glm-5.4-uncensored) advertises text input. Check the exact ID when comparing prices.

### Where can I download GLM 5.4 GGUF?

[AtomicChat's pinned release](../AtomicChat-GLM-5.4-Uncensored-GSQ-RCO-GGUF/README.md#verified-file-sizes) has a 185.0 GB set in five parts and a 211.4 GB set in six parts. Keep all parts of your chosen set together. RouterHub's Hugging Face listing provides configuration and tokenizer files only.

### How does GLM 5.4 score on Artificial Analysis?

The original GLM-5.4 at Max effort scored 37 on Intelligence Index v5.1.1. The homepage chart uses the older v5.0.2 snapshot, so these results are shown separately.

[Full index](../../MODELS.md) · [Rankings](../../RANKINGS.md)
