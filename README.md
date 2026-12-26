# LLM Eval Harness

Test your prompts like code. LLM Eval Harness runs a set of prompts against a test set, scores the answers, and blocks a pull request when quality really drops, not when the model just had an unlucky run.

**Status:** in progress. Design phase; nothing to install yet. Follow along in the commits.

## Why another eval tool?

Tools like [promptfoo](https://github.com/promptfoo/promptfoo), DeepEval, Ragas and Braintrust already run evals. This project is a TypeScript-native learning build that focuses on the part those leave to you: deciding, with statistics, whether a change made things worse.

- **Noise-aware merge gate:** every case runs several times and scores come with confidence intervals, so CI fails only on a real drop.
- **Cost and latency budgets:** a change that blows the budget fails too.
- **A PR comment you can act on:** score before and after, the cases that got worse, and the cost change.
- **RAG built in as the worked example:** a small retrieval pipeline (pgvector) scored on recall@k, MRR, faithfulness and citation accuracy.

## Planned stack

TypeScript, Node, PostgreSQL with pgvector, OpenAI and Anthropic APIs, GitHub Actions.

## Roadmap

- [ ] Design doc and decision records (`docs/`)
- [ ] Test sets as versioned YAML or JSON; runs stored in Postgres
- [ ] Repeated runs with confidence intervals; calibrated model-as-judge
- [ ] Cost and latency budgets
- [ ] GitHub Action with a PR comment
- [ ] Tool-call and structured-output checks
- [ ] RAG example with retrieval and answer metrics, plus chunk-size, top-k, hybrid-search and reranking experiments
- [ ] Dashboard of runs over time
- [ ] Architecture, flows and trade-offs docs

## Contributing

Ideas and issues are welcome. Open an issue to discuss before a large pull request.

## License

MIT
