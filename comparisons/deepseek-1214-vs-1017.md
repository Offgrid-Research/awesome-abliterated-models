[Comparisons](README.md) · [DeepSeek family guide](../families/deepseek/README.md)

# DeepSeek V4.1 Flash 1214 vs 1017: Benchmarks, downloads and API

**DeepSeek V4.1 Flash 1214 scored 61.1 vs 39.2 for 1017 on Terminal-Bench 4.1 in DeepSeek's release table.** The December 14, 2026 update also adds parallel tool calls, so independent calls can run together instead of waiting in sequence. The scores below are for the original releases.

## How much better is DeepSeek 1214 than 1017?

| Benchmark | Flash 1214 | Flash 1017 |
|:--|--:|--:|
| Terminal-Bench 4.1 | **61.1** | 39.2 |
| Terminal-Bench Science 0.1 | **46.5** | 11.3 |
| SWE-sweep | **13.1** | 4.9 |
| OSWorld V2.1 | **83.3** | 74.9 |
| THU-ResearchMath | **65.7** | 42.7 |

[Source: DeepSeek's pinned 1214 model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/8108c1f477ea07125394e8be834696f6f9b13cfe/README.md). DeepSeek identifies Claude Code as the harness for its 1214 coding-agent scores. THU-ResearchMath is a private benchmark. The 1017 numbers in this table come from the 1214 release comparison; don't mix them with the older 1017 card's Terminal-Bench 4.0 results.

## Where are the DeepSeek 1214 Abliterated files?

**[RouterHub's DeepSeek V4.1 Flash 1214 Abliterated listing](https://huggingface.co/routerhub/DeepSeek-V4.1-Flash-1214-abliterated)** contains configuration and documentation at the [pinned revision](../models/routerhub-DeepSeek-V4.1-Flash-1214-abliterated/README.md). The config specifies FP8 with FP4 experts. The original model's 48 weight shards total **510.3 GB**. That's a disk figure for the original release; RouterHub's listing has no weight shards at the pinned revision.

## What is the DeepSeek 1214 API model ID?

On DeepSeek's own API, keep using [`deepseek-flash`](https://api-docs.deepseek.com/updates/#deepseek-v41-flash-1214-update) for the original release. RouterHub lists [`deepseek-v4.1-flash-1214-uncensored`](../models/deepseek-v4.1-flash-1214-uncensored/README.md#hosted-api) as a separate preview.

### Hosted price comparison

Prices are USD per million tokens from the RouterHub catalogue. Check the linked profiles for current availability.

<!-- specs:start -->

| Listed spec | DeepSeek V4.1 Flash 1214 Uncensored | DeepSeek V4.1 Flash 1017 Abliterated |
|---|---:|---:|
| Input per million tokens | $0.15 | $0.30 |
| Output per million tokens | $0.60 | $1.25 |
| Context window (tokens) | 1,000,000 | 1,000,000 |

<!-- specs:end -->
