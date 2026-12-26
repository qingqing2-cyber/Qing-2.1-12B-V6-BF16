# Qing 2.1 12B V6 BF16

Complete BF16 merged weights for **Qing 2.1 12B V6** (Gemma 4 12B derivative).

## Download

The weights are published in the [v6-bf16 Release](https://github.com/qingqing2-cyber/Qing-2.1-12B-V6-BF16/releases/tag/v6-bf16), because GitHub Release assets have a 2 GiB per-file limit.

- Original model: 15 files, 22.31 GB (23,951,801,152 bytes).
- The 7 safetensors shards are split into `.part001` / `.part002` release assets.
- Download all release assets into one folder, then run `python join_parts.py`. It reconstructs the original 15 files and verifies SHA-256 checksums.
- `progress.json` is not part of the model and is not uploaded.

## Contents

- 7 safetensors shards (reconstructed from 14 parts)
- `config.json`, `generation_config.json`, `model.safetensors.index.json`, `processor_config.json`
- `tokenizer.json`, `tokenizer_config.json`, `chat_template.jinja`, `merge.log`
- `SHA256SUMS.txt`, `join_parts.py`

## License

This is a derivative of Gemma 4 12B and is subject to the Gemma Terms of Use.
