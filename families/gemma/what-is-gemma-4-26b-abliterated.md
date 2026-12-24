# What is Gemma 4 26B Abliterated?

**Gemma 4 26B Abliterated describes refusal-reducing edits of Google’s Gemma 4 26B A4B model.** Heretic is the editing tool credited by several publishers. GGUF and MLX tell you how their results are packaged.

## Can I run it with 16 GB of VRAM?

The [SC117 Q4 text file](../../models/SC117-gemma-4-26B-A4B-it-qat-heretic-GGUF/README.md) is 14.2 GB. That leaves little room on a 16 GB GPU for context, runtime buffers and image support. Try text with a short context first. A4B describes how many parameters are active per token; it doesn’t shrink the download to 4B weights.

For fiction, try the same scene across several turns. Change one detail halfway through and see which version remembers it. A general reasoning score won’t tell you whether a character keeps a consistent voice.

[Gemma formats and API](README.md) · [All guides](../README.md)
