# rattle-tokenizer

Pure-Rattle **Byte-Level Byte-Pair Encoding (BPE)** tokenizer, `.tiktoken` vocabulary loader/serializer, `cl100k`/`o200k`-style Unicode pre-tokenizer, and deterministic BPE subword trainer for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`).

## Features

- **Exact Tiktoken Byte-Pair Merge (`BpeTokenizer`)** — Implements rank-priority adjacent byte-span merging over a complete 256-byte base alphabet plus multi-byte merge ranks, guaranteeing lossless round-trip decoding (`decode_bytes(encode(s)) == s.as_bytes()`) for arbitrary UTF-8 and binary inputs.
- **`.tiktoken` Base64 Vocabulary Codec** — Parses and serializes standard `<base64_bytes> <rank>` `.tiktoken` rank tables via `rattle-crypto`.
- **Special Token Splitting** — Greedy longest-match recognition for registered control tokens (e.g. `<|endoftext|>`, `<|im_start|>`, `<|im_end|>`) with explicit `allow_special` gating (`encode` vs `encode_ordinary`).
- **Linear-Time Unicode Pre-Tokenizer (`pre_tokenize_cl100k`)** — Deterministic state-machine splitter handling English contractions (`'s`, `'t`, `'re`, `'ve`, `'m`, `'ll`, `'d`), Unicode letter runs, 1–3 digit numeric chunks, punctuation runs, and newline-aware whitespace grouping without regex backtracking.
- **Deterministic BPE Trainer (`BpeTokenizer::train_bpe`) & Built-In English/Code Vocabulary (`default_english_bpe`)** — Trains custom subword vocabularies directly from raw text corpora or runs out-of-the-box without external model files.

## Bazel Usage

```python
bazel_dep(name = "rattle_tokenizer", version = "0.1.0")
git_override(
    module_name = "rattle_tokenizer",
    remote = "https://github.com/PraxisGrove/rattle-tokenizer.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
