# What is Qwen3.6 35B A3B Abliterated?

**This is a refusal-reducing edit of Qwen3.6 35B A3B.** The model name describes 35 billion total parameters with about 3 billion active per token. You still need to store the weights for the other experts.

## What does MTP mean in the filename?

MTP stands for multi-token prediction. [Huihui’s GGUF listing](../../models/huihui-ai-Huihui-Qwen3.6-35B-A3B-abliterated-MTP-GGUF/README.md) includes MTP in the name. Whether it speeds up generation depends on the runner, its configuration and how many proposed tokens the model accepts.

To compare speeds, use the same file, prompt length and GPU settings with MTP enabled and disabled. Time the first token separately from the rest of the answer.

[Qwen releases](README.md) · [All guides](../README.md)
