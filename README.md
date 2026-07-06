# Context Sieve

<p align="center">
  <img src="assets/readme-cover.svg" alt="Context Sieve cover" width="100%" />
</p>

Find duplicate and near-duplicate chunks before they waste an LLM context window.

## Working notes

- quick local checks around context engineering
- small CI jobs where a readable report is enough
- review workflows that need deterministic output
- examples based on `examples/support-chunks.jsonl`

## Install

```bash
git clone https://github.com/mertefekurt/context-sieve.git
cd context-sieve
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
```

## Use

```bash
context-sieve examples/support-chunks.jsonl
```

## Files

```text
.github/        CI workflow
examples/       sample inputs
src/            package source
tests/          test coverage
.gitignore      project file
pyproject.toml  package metadata
```
