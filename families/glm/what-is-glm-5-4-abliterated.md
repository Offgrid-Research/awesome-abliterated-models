# What is GLM 5.4 Abliterated?

**GLM 5.4 Abliterated is a weight-edited version of [Z.ai’s GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) intended to reduce refusals.** You’ll also see the term “GLM 5.4 Uncensored.” If you’re choosing an API, the distinction matters as soon as you attach a screenshot.

## Which GLM 5.4 API accepts images?

RouterHub lists text and image input for [`glm-5.4-abliterated`](https://routerhub.si/models/glm-5.4-abliterated). The separate [`glm-5.4-uncensored`](https://routerhub.si/models/glm-5.4-uncensored) listing specifies text input. For a UI bug report with a screenshot, choose the former. For text-only jobs, compare the current rates before picking one.

## Can I run GLM 5.4 locally?

[AtomicChat’s uncensored GGUF](../../models/AtomicChat-GLM-5.4-Uncensored-GSQ-RCO-GGUF/README.md#verified-file-sizes) comes in two complete sets. Choose **five files totaling 185.0 GB** or **six totaling 211.4 GB**. Downloading all eleven gives you two versions. Check your runner’s architecture support and available memory first.

The [RouterHub Hugging Face listing](../../models/routerhub-GLM-5.4-Abliterated/README.md) contains configuration and tokenizer files at the linked revision. Those files alone won’t load a model.

[GLM 5.4 prices and benchmarks](../../models/glm-5.4-abliterated/README.md) · [GLM family](README.md) · [All guides](../README.md)
