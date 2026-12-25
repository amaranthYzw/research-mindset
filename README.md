# Research Mindset

**Six principles of scientific thinking for AI agents.**

Research Mindset is an Agent Skill inspired by Professor Yue Li's [course on research fundamentals at Nanjing University](https://www.bilibili.com/video/BV14FGc6LEVb/). It helps AI agents exercise independent judgment throughout research, from formulating a question to interpreting evidence.

Reading papers, writing code, and running experiments are only part of research. Good research also requires knowing which questions matter, questioning established assumptions, learning through practice, and recognizing the limits of one's conclusions.

## The six principles

The principles retain their numbering from the original course.

| Principle | How it guides the agent |
| --- | --- |
| **1. The research question matters more than the method** | Examine how the problem is defined. Look for overlooked phenomena and develop new formulations that may lead to new solutions. |
| **2. Question what seems obvious** | Challenge assumptions inherited from convention. Explore unconventional possibilities while respecting scientific constraints. |
| **3. Learn through practice** | Engage with representative work, reproduce key results, and let the difficulties encountered guide further study. |
| **5. Identify what matters most** | Understand the purpose of a task and prioritize what is decisive given the available time and resources. |
| **6. Find a way to start** | Begin with a small, accessible part of a complex problem. Let direct experience reveal how to proceed. |
| **10. Uphold research integrity** | Let evidence determine conclusions, account for conflicting results, and make research verifiable. |

## How it works

The skill applies these principles both to the agent's own research actions and to the advice it gives a researcher.

- **Principle-driven:** The agent selects the relevant principles according to the situation.
- **Independent judgment:** The agent explains its reasoning and challenges unsupported assumptions, including the user's.
- **Action-oriented:** The agent connects its analysis to practical next steps whenever appropriate.
- **Domain-agnostic:** The same principles apply across research disciplines.

The skill uses the current conversation and available research materials. It has no mandatory workflow, external service dependencies, or persistent memory of its own.

## Installation

Research Mindset follows the open [Agent Skills](https://agentskills.io/) format. Its core instructions require no agent-specific tools.

Install globally using the [skills CLI](https://github.com/vercel-labs/skills), then select your agent (e.g., Claude Code, Codex, Cursor, or OpenCode):

```bash
npx skills add amaranthYzw/research-mindset -g
```

For manual installation, place `SKILL.md` and the `references/` directory together in your agent's skills directory under `research-mindset/`. The optional `agents/openai.yaml` file supplies Codex interface metadata.

For an agent without native skill support, provide `SKILL.md` as instructions and supply the referenced examples when needed.

## Usage

Invoke the skill using your agent’s skill mechanism, or let a compatible agent select it automatically. For example:

```text
Use research-mindset. I have a proposed research method.
Help me examine the underlying problem and whether my approach is justified.
```

Other suitable requests include:

- "Which experiment would help me understand why the current approach fails?"
- "I've read extensively but still don't know how to begin. What should I do?"
- "Do these results actually support the conclusion I'm drawing?"

The skill is written in English and responds in the user's language by default.

## Project files

- [SKILL.md](SKILL.md) — the six principles as agent instructions.
- [Course examples](references/original-cases.md) — examples that illustrate the original ideas.
- [Evaluation scenarios](evals/scenarios.md) — ten cases for testing research judgment and skill selection. Systematic performance gains have yet to be established.

## Acknowledgements

This independent project is based on six principles from [Professor Yue Li's lectures on research fundamentals](https://www.bilibili.com/video/BV14FGc6LEVb/) at Nanjing University. The lectures are in Mandarin. The English agent instructions are an independent adaptation of course notes. The project is not affiliated with or endorsed by the lecturer or university.

## License

[MIT](LICENSE) for the original work in this repository. The linked lectures and other third-party materials retain their respective rights.
