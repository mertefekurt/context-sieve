# context-sieve

Finds duplicate and near-duplicate text chunks before they take up space in an LLM context window.

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/context-sieve.git
cd context-sieve
python -m pip install .
```

## Example

```bash
context-sieve examples/support-chunks.jsonl
```

```text
context-sieve scan
5 chunks · ~97 tokens · 2 redundant chunks
estimated waste: ~40 tokens (41.2% of input)

[1] near cluster · keep support-chunks.jsonl:auth-1 · save ~40 tokens
    remove support-chunks.jsonl:auth-2 (similarity 100.0%, ~20 tokens)
    remove support-chunks.jsonl:auth-3 (similarity 75.0%, ~20 tokens)
```

## Details

- Input is JSONL by default. Use `--input-format text` with `--delimiter` for plain text.
- `--text-field` and `--id-field` name the JSONL fields to read.
- `--threshold` controls how similar two chunks must be (default: 0.74).
- `--fail-over PERCENT` exits with `2` when estimated waste is above the limit.
- Token counts are estimates, not output from a specific model's tokenizer.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
```

## License

[MIT](LICENSE)
