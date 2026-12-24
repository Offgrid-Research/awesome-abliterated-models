# What is SuperGemma 4 26B Abliterated?

**SuperGemma is a community Gemma derivative.** The [AEON-7 package](../../models/AEON-7-supergemma4-26b-abliterated-multimodal-nvfp4/README.md) in this index traces back to [Jiunsong’s multimodal release](https://huggingface.co/Jiunsong/supergemma4-26b-abliterated-multimodal). Check that lineage before applying results from another Gemma Heretic build.

## Can I open the NVFP4 file in a GGUF runner?

The 16.4 GB SuperGemma package uses NVFP4 safetensors. A runner that loads four-bit GGUF files won’t necessarily support that precision and storage format. Check GPU and runtime support for NVFP4 first. For a GGUF setup, compare the [Gemma Heretic alternative](what-is-gemma-4-26b-abliterated.md).

[Compare Gemma builds](README.md) · [All guides](../README.md)
