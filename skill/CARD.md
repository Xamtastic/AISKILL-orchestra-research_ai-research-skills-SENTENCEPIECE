# SentencePiece - Language-Independent Tokenization

Language-independent tokenizer treating text as raw Unicode. Upgraded from a skill originally authored by @Orchestra-Research on GitHub.

Covers SentencePiece, Google's language-independent unsupervised tokenizer that trains
directly on raw text with no language-specific pre-tokenization rules -- installation (Python
and from-source C++), training a model from the command line or Python API, and
encode/decode usage. Positioned specifically for multilingual models and CJK (Chinese,
Japanese, Korean) text, where language-specific tokenization rules don't generalize, and
for deployments where its ~6MB footprint and deterministic vocabulary matter.

Reach for this whenever a task needs multilingual or CJK-aware tokenization, reproducible
deterministic vocabularies, or a lightweight tokenizer with no pre-tokenization step.

Converted from Orchestra-Research's AI-Research-SKILLs collection under an MIT license,
verified against the Cup and Ring Registry -- its content is unmodified from the original
author's instructions beyond the mechanical .aiskill packaging conversion.

**Version:** 1.0.0
**Author:** Xamtastic
**License:** MIT
**Package ID:** `com.xamtastic.ai-research-skills.sentencepiece`
**Package UUID:** `831a7c4d-37e0-43c9-bde9-019f2997d14b`
**Homepage:** https://openaiskillpackage.com/

---

## Capabilities

- `filesystem.read`
- `filesystem.write`
- `process.exec`

## Permissions

- **`filesystem.read`** — paths: `**/*.py`, `**/*.txt`
- **`filesystem.write`** — paths: `**/*.model`, `**/*.vocab`
- **`process.exec`** — commands: `pip install *`, `spm_train *`, `python *.py *`

---

*Generated deterministically by `build_card.py` from `manifest.yaml` — do not hand-edit.
Re-run `build_card.py` after any `manifest.yaml` change, before packaging.*
