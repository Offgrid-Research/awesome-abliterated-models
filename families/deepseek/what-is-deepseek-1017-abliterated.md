# What is DeepSeek V4.1 Flash 1017 Abliterated?

**DeepSeek 1017 Abliterated is an edited version of the October 17 Flash checkpoint.** The revision matters when you pick a quantization or apply a patch. A file made for 1017 can depend on parts of that specific release.

## Why is one GGUF download so small?

Some folders in [Huihui’s 1017 release](../../models/huihui-ai-Huihui-DeepSeek-V4.1-Flash-1017-abliterated-GGUF/README.md) contain patches. Check the required upstream files before treating the patch size as your total download. For comparison, the [native build](../../models/mrfakename-DeepSeek-V4.1-Flash-1017-abliterated/README.md) has 48 main shards totaling 510.3 GB.

## How can a 422.6 GB MLX build run on a 256 GiB Mac?

The [MLX publisher](../../models/apetersson-DeepSeek-V4.1-Flash-1017-Abliterated-MLX/README.md) documents keeping large lookup tables on SSD. Disk space, resident weights and total working memory are three separate measurements.

[1017 API and benchmarks](../../models/deepseek-v4.1-flash-1017-abliterated/README.md) · [All guides](../README.md)
