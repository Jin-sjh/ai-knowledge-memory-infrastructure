# AI Knowledge & Memory Infrastructure

**AI 知识与记忆基础设施**

English · [简体中文](README.zh-CN.md)

A technical monograph, written in Chinese, that follows external information from theory, formation and lifecycle through retrieval, context, system architecture and evaluation.

**[Read online](https://jin-sjh.github.io/ai-knowledge-memory-infrastructure/)** · Chinese full-text search · eight-chapter navigation · light/dark themes

> The book itself is written in Chinese. This English README is an overview of the project; chapter titles below are translated for orientation, and the links open the Chinese originals.

## Reading path

The book is for developers who already know LLM basics and want to understand external knowledge systems and agent memory. On a first read, go through chapters 01–08 in order. If you care most about engineering, start with 01, 02, 06 and 07, then come back to the mechanisms and evaluation.

| Chapter | Key question |
| --- | --- |
| [01 Foundations, theoretical models and scope](docs/01-foundations/README.md) | Models already know a lot, so why do they need external systems? |
| [02 Information taxonomy and knowledge representation](docs/02-representation/README.md) | Along which dimensions should information be classified? |
| [03 How knowledge and memory are formed](docs/03-formation/README.md) | How does ingestion preserve provenance and permissions? |
| [04 Lifecycle and evolution of knowledge and memory](docs/04-lifecycle/README.md) | How far can a piece of information be trusted? |
| [05 Retrieval, memory recall and context engineering](docs/05-retrieval-context/README.md) | Which access path should each kind of query take? |
| [06 Architecture of a unified knowledge and memory infrastructure](docs/06-architecture/README.md) | Does the logical architecture need microservices from day one? |
| [07 Technology selection, implementation principles and evolution](docs/07-engineering/README.md) | What is each kind of storage good for? |
| [08 Evaluation methods, experiment design and typical applications](docs/08-evaluation/README.md) | How is knowledge quality measured? |

## Core idea

Knowledge and memory share one foundation of sources, evidence, time, permissions and versions, and each uses its own strategies for formation, update and recall. State supports exact recovery; context is the information a given model call actually sees. RAG, wikis, graphs and memory can be combined.

## First edition contents

- Eight chapters: 48 topics and 271 sub-topics.
- Chapter 3 comes with the [Atlas case and a Node.js lab](labs/formation/README.md). You can inspect intermediate data, run failure scenarios, and optionally connect a real model.
- Chapter 3 analyses information formation with LlamaIndex, Mem0 and Letta Code. Chapters 5–7 analyse context, state and storage with Letta and LangGraph; the relevant source code and run results are explained in the sections that use them.
- [Glossary](docs/appendices/glossary.md), [running case](docs/appendices/atlas-case.md) and [technology selection matrix](docs/appendices/technology-matrix.md).
- [Data model](examples/README.md), [reference API contract](docs/appendices/api-contract.md) and [evaluation protocol](docs/appendices/evaluation-protocol.md).
- [Primary references](docs/references/README.md), [original outline](sources/outline-v2.md) and [coverage map](sources/coverage.md).

**About the experiments:** the companion code runs locally and demonstrates the information-processing flow. It is not an online service or an SDK. Atlas is a synthetic case; offline tests do not prove model quality or architectural benefit. External sources were verified on 2026-11-13.

## Local checks

Requires Node.js 22 or later.

```sh
npm ci
npm run check
node scripts/score.mjs examples/evaluation/gold.json examples/evaluation/sample-predictions.json
```

The checks cover internal links and anchors, the chapter-to-outline mapping, Mermaid syntax, JSON and Schema. They do not replace fact review, visual review of diagrams, or experiments on real systems.

## Building and publishing the site

Run `npm run site:build` to generate the static documentation site and `npm run site:preview` to preview it locally. The site is built from the existing Markdown, with chapter links rewritten and Mermaid rendered automatically, so there is no second copy of the text to maintain. The site's home page is the Chinese README. After each update to the main branch, the Pages workflow runs the checks first, then builds and publishes to the URL above.

## Contributing

See the [contribution guide](CONTRIBUTING.md), [writing guide](docs/appendices/writing-guide.md), [roadmap](ROADMAP.md) and [changelog](CHANGELOG.md) (all in Chinese).

## License

Original text and figures are licensed under [CC BY 4.0](LICENSE-CONTENT.md); code, schemas and synthetic data are licensed under [MIT](LICENSE-CODE). Third-party material remains the property of its authors.
