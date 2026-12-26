# ai-dev-guidelines

[English](README.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

A collection of reusable design principles and implementation guidelines for AI-assisted software development.

The guidelines are maintained in Markdown so that the same design approach can be applied across different projects and AI tools. The goal is to reduce repetitive prompting and maintain consistent implementation quality.

I created this repository primarily for my own development workflow. I currently use Codex, so references and examples may mention it. If you use Claude Code or another AI agent, adapt the agent names and instructions to your own tool as appropriate.

## Guidelines

| File | Description |
| --- | --- |
| [Apple UI Design Guidelines](guidelines/apple-ui-design/README.md) | Independent UI design guidance inspired by Apple's Human Interface Guidelines, including Liquid Glass-inspired materials, typography, layout, and motion. |
| [Anti-AI-Looking UI Design Guidelines](guidelines/anti-ai-ui-design/README.md) | Ten principles for avoiding needless decoration, redundant wording, and usability problems commonly found in AI-generated UIs. |

## Usage

Select the guidelines relevant to your implementation and ask your AI agent to read them before starting work. Clone this repository and specify the local file paths, or provide the GitHub file links if your agent can access them.

### Example prompt

```text
Read the following guidelines and implement the UI accordingly.

- guidelines/apple-ui-design/README.md
- guidelines/anti-ai-ui-design/README.md

Preserve existing business requirements and project-specific design conventions.
Consult linked reference materials only when needed and only for the relevant sections.
```

For repeated use, you can also specify the document paths and conditions for using them in your project's `AGENTS.md` or equivalent file. Make sure your agent can access the referenced files.

### Using guidelines as Skills

If you repeatedly use these guidelines with a tool that supports Skills, such as Codex or Claude Code, you can turn them into a Skill.

Define the purpose, activation conditions, and workflow in a `SKILL.md` file, and associate the necessary guidelines as reference materials. Invoking the Skill for relevant work, such as UI implementation or design reviews, reduces repetitive instructions. Structuring the Skill so that detailed reference material is loaded only when needed can also reduce context consumption.

## License

Original documentation in this repository is made available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use and adapt it with attribution and in accordance with the license terms. See [LICENSE](LICENSE) for details.

External references, trademarks, and third-party materials are subject to their respective rights and terms. This repository is not an official Apple guideline and does not imply affiliation with or endorsement by Apple.
