# Conversation summary tokenizers

Both MIT-licensed artifacts are stored in this directory as gzip-compressed
JSON (`*.json.gz`) so they stay versioned and immediately available without
inflating GitHub line-change statistics. The runtime decompresses them on load
and checks the SHA-256 of the uncompressed JSON against the pins in
`conversation_summary_runtime.py`. They are loaded locally with the locked
`tokenizers` dependency; no model weights or network access are needed at
runtime.

To refresh an artifact, download the pinned `tokenizer.json`, confirm its
SHA-256, then write a gzip file with no original filename or timestamp:

```sh
python -c "import gzip, pathlib; src = pathlib.Path('tokenizer.json'); pathlib.Path('tokenizer.json.gz').write_bytes(gzip.compress(src.read_bytes(), compresslevel=9, mtime=0))"
```

- `glm_5_3_flash.json.gz`: [Z.ai GLM-5.3-Flash tokenizer](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/46a050bec13002ad29ee795c16e61cf4fa3c4a9c/tokenizer.json), revision `46a050bec13002ad29ee795c16e61cf4fa3c4a9c`; see `GLM-LICENSE`.
- `deepseek_v4_1_flash.json.gz`: [DeepSeek-V4.1-Flash tokenizer](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/314113f8a7dadb388215396ba5fbee2c610a04d6/tokenizer.json), revision `314113f8a7dadb388215396ba5fbee2c610a04d6`; see `DeepSeek-LICENSE`.
