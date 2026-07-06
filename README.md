# Context Sieve

Find duplicate and near-duplicate chunks before they waste an LLM context window.

![Context Sieve cover](assets/readme-cover.svg)

## Files worth opening

```text
.github/        CI workflow
examples/       sample inputs
src/            package source
tests/          test coverage
.gitignore      project file
```

## Shape of the tool

![Workflow diagram](assets/readme-diagram.svg)

## First run

```bash
git clone https://github.com/mertefekurt/context-sieve.git
cd context-sieve
python -m pip install -e ".[dev]"
context-sieve examples/support-chunks.jsonl
```

## Design choices

- Designed as a focused model evaluation repo.
- Keeps setup short.
- Prioritizes readable output over infrastructure.
