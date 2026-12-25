# Research Mindset

An Agent Skill for deciding **what to try next** in research. It helps you question a familiar problem formulation, choose between reading and experimenting, and judge how much your evidence supports.

The skill draws on six principles from [Yue Li's research course at Nanjing University](https://www.bilibili.com/video/BV14FGc6LEVb/). The instructions are in English. The agent replies in your language by default.

## Should I keep reading?

> I've read thirty papers and have the raw data. I still can't tell how the authors got Figure 2. What should I read next?

Pick one point in Figure 2 and try to reconstruct it. Keep the intermediate numbers as you filter, group, and aggregate the rows. Where you first have to guess, go back to the paper with that specific question.

> I tried that. My arithmetic mean doesn't match. The authors mention sampling weights, which I've never used. Should I keep reading?

Yes. Start with the entry for the weight variable in the data dictionary. Check which population the figure represents and what belongs in the denominator. Recalculate the same point and compare both estimates.

These illustrative answers differ because the researcher now knows exactly what the next reading needs to explain.

## Install in Codex

On macOS or Linux, clone the repository or open an existing checkout.

```sh
git clone https://github.com/amaranthYzw/research-mindset.git
cd research-mindset
```

Run this from the repository root. It links the checkout into your personal skills directory and stops if it detects an existing installation. Keep the checkout in place so the link stays valid.

```sh
target="$HOME/.agents/skills/research-mindset"
legacy="${CODEX_HOME:-$HOME/.codex}/skills/research-mindset"
if [ ! -f SKILL.md ] || [ ! -f references/original-cases.md ] || ! grep -q '^name: research-mindset$' SKILL.md; then
  echo "Run this from the research-mindset repository root." >&2
elif [ -e "$target" ] || [ -L "$target" ] || [ -e "$legacy" ] || [ -L "$legacy" ]; then
  echo "Check the existing research-mindset installation before continuing." >&2
else
  mkdir -p "$HOME/.agents/skills" && ln -s "$PWD" "$target"
fi
```

If you prefer a standalone copy, put `SKILL.md`, `references/`, and `agents/` together under `~/.agents/skills/research-mindset/` after checking for an existing installation. See the [Codex skills guide](https://developers.openai.com/codex/skills/) for discovery and configuration.

## Try it

In Codex, type `$` and select `research-mindset`, or try this prompt.

```text
$research-mindset I have 400 archival records on merchants.
I want to study changes of residence. Tomorrow I need to decide
whether to spend a month transcribing everything. I can inspect
ten records today. Which ten should I pick and what should I look for?
```

Look for advice that distinguishes a business address from a home address and helps you decide whether full transcription is worth the time. Then remove the deadline and ask how to approach the first unfamiliar record. What changes?

Codex can also select the skill automatically. Use an explicit mention when you want to be sure. Routine translation, formatting, explanations, and debugging fall outside the intended scope.

## Six principles

The numbers follow the original course. The agent uses whichever principles matter for the decision at hand.

| Principle | A question it brings to the work |
| --- | --- |
| 1. Revisit the research question | If we leave out the method, what phenomenon still needs explaining? |
| 2. Challenge convention | Which apparent constraint is a habit we could reconsider? |
| 3. Learn through practice | What could we reproduce to find out what we need to learn? |
| 5. Set priorities | Which uncertainty matters most for the decision we face? |
| 6. Find a way to start | What can we examine before we understand the whole task? |
| 10. Protect research integrity | What can we still claim when we account for conflicting results? |

[Full instructions](SKILL.md) · [Course examples](references/original-cases.md) · [Ten evaluation scenarios](evals/scenarios.md)

## Evaluation and contributions

The skill consists of written instructions. It has no background process, external service dependency, or persistent user profile of its own. The evaluation scenarios support manual comparisons. We have not established a systematic performance improvement.

To report a failure, share a sanitized prompt, the client and model version, how you invoked the skill, and a short excerpt showing the decision you would change. Remove private data, identifying details, and credentials. For proposed changes, a similar case that should lead to different advice is especially useful.

## Attribution

This independent project adapts study notes from [Professor Yue Li's course on research fundamentals](https://www.bilibili.com/video/BV14FGc6LEVb/) at Nanjing University. The linked lectures are in Mandarin. The English instructions, examples, and evaluations reflect the project authors' interpretation. Neither the lecturer nor the university is affiliated with this project. The course videos and slides are not distributed here.

## License

The [MIT License](LICENSE) covers the original work in this repository. It does not grant rights to the linked course videos, slides, or other third-party materials.
