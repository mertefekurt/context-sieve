# Context Sieve

Find duplicate and near-duplicate chunks before they waste an LLM context window. The repository is intentionally plain: a small command, a visible rule surface, and enough examples to make the behavior inspectable.

## A quick look

![Context Sieve cover](assets/readme-cover.svg)

## Start here

```bash
git clone https://github.com/mertefekurt/context-sieve.git
cd context-sieve
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
```

Run:

```bash
context-sieve examples/support-chunks.jsonl
```

## Files with the most context

```text
.github/        CI workflow
examples/       sample inputs
src/            package source
tests/          test coverage
.gitignore      project file
pyproject.toml  package metadata
```
