# LumynaX × Gemma E4B

> **Legacy release · Outdated research artifact**

This repository documents an early LumynaX experiment. It is no longer maintained, is not recommended for production, and does not represent the current capabilities, architecture, or safety standards of AbteeX AI Labs.

## One controlled path

LumynaX is designed as an intelligence layer between human intent and open-source models.

```text
Prompt  →  LumynaX Core  →  Open-source model  →  LumynaX Core  →  Response
```

The prompt first passes through **LumynaX Core**, where sovereignty controls, context, agentic orchestration, and inference optimisation can be applied. The selected open-source model then performs model-specific generation before the result returns through the LumynaX layer.

That system-level integration is what **LumynaX infusion** means. It should not be interpreted as a claim that the underlying model weights were merged or retrained.

## This release

| | |
|---|---|
| **Upstream model** | [`google/gemma-4-E4B-it`](https://huggingface.co/google/gemma-4-E4B-it) |
| **Role** | Legacy downstream model package |
| **Weight adaptation** | None — upstream base weights are preserved |
| **Runtime** | Transformers multimodal |
| **Status** | Outdated and retained for research provenance only |

This package predates the current LumynaX Core implementation. Its included identity and runtime wrappers are historical release components, not the complete modern LumynaX pipeline.

## Archive access

The code and artifacts remain available for reproducibility. If you evaluate them, verify [`checksums.sha256`](checksums.sha256), inspect [`release_export_manifest.json`](release_export_manifest.json), and review the upstream Gemma licence in [`LICENSE.txt`](LICENSE.txt).

- [Model card and artifacts on Hugging Face](https://huggingface.co/AbteeXAILab/lumynax-infused-gemma-e4b)
- [AbteeX AI Labs](https://abteex.com)
- [LumynaX](https://lumynax.com)
- [Contact](mailto:aimaghsoodi@abteex.com)

---

**AbteeX AI Labs · Aotearoa New Zealand**
