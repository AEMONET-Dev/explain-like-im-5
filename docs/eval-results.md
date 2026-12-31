# Skill-on / skill-off evaluation

**Status (2026-12-30): setup only.** No model outputs have been generated or
graded for this comparison. The validator and unit tests check repository
structure and packaging, not explanation quality. They cannot establish an
improvement in model responses.

## Freeze the experiment

Use the checked-in prompts and graders at revision
`412423418baf959317bcdb70dede0006bcd719e1` (2026-12-30).
There are three cases, with 13 equal-weight pass/fail criteria in total.
Do not revise a prompt or a grader after seeing responses.

Record the following in a run manifest **before** requesting any responses:

- Run date/time (UTC), repository revision, and hashes of the prompt,
  instructions, reference and grader files.
- Exact generation model snapshot (not a moving alias), provider or local
  weight revision, harness version, and exact shared system instructions.
- Generation temperature, top-p, maximum output tokens, reasoning settings
  (where available), context window, and seed support. A reproducible
  starting configuration is temperature 0, top-p 1, output limit 2048 tokens,
  reasoning at the model default, and seed 104729 if supported. Record
  unsupported settings as such rather than silently substituting them.
- Exact grading model snapshot and settings, if using a model judge;
  preferably use a different fixed model, temperature 0 and no tools.
  Record who/what graded and how disagreements were resolved.

No model/provider snapshot is named here because none has been run. Pick one
available to the experimenter, record its actual identifier, and keep it fixed
for both conditions. If it changes before the paired run ends, repeat the
pair with the same snapshot; don't compare different models. The sampling
and manual grading settings above apply to the explicit-context alternative;
for the native runner, record its actual configuration and note any settings
it does not expose.

## Run the native comparison (recommended)

Use Claude Code's [plugin eval runner](https://code.claude.com/docs/en/plugin-evals)
with a version that supports it (see the linked requirements). Each case runs
with the plugin loaded and again without it. The runner uses the checked-in
prompts and graders.

This checkout is a standalone skill, not a plugin with a manifest. If the
runner cannot resolve it as a plugin, prepare a temporary plugin wrapper in
the [documented plugin layout](https://code.claude.com/docs/en/plugins/create#plugin-layout)
from a clean, pinned checkout, without changing the source skill or eval inputs:

```bash
plugin_dir="$(mktemp -d)"
skill_dir="$plugin_dir/skills/explain-like-im-5"
mkdir -p "$plugin_dir/.claude-plugin" "$skill_dir"
printf '%s\n' '{"name":"explain-like-im-5"}' > "$plugin_dir/.claude-plugin/plugin.json"
cp -R SKILL.md LICENSE references assets "$skill_dir/"
cp -R evals "$plugin_dir/"
cd "$plugin_dir"
```

From the resolvable plugin root, check its layout with
`claude plugin validate .` before running evals. Set `EVAL_MODEL` and
`JUDGE_MODEL` to the chosen fixed model identifiers, and `EVAL_COST_LIMIT_USD` to an approved
list-price estimate ceiling. Run:

```bash
claude plugin eval . --ablation with-without \
    --model "${EVAL_MODEL:?set the fixed generation model ID}" --runs 5 \
    --judge-model "${JUDGE_MODEL:?set the fixed judge model ID}" \
    --max-cost-usd "${EVAL_COST_LIMIT_USD:?set an approved cost ceiling}" --no-publish
```

See the [CLI options](https://code.claude.com/docs/en/plugins/cli-reference#plugin-eval).
This is a paid model-and-judge run (30 planned generation runs plus judge
calls); the cost limit is checked between runs and is not a hard spending
cap. Review the plugin and suite before trusting the directory. This document
has not executed that command. Confirm the report has both WITH and W/OUT
for each case: if the plugin could not be resolved, a one-arm result is not
an ablation. Use the native runner's per-run verdicts and per-case scores,
record any failed, ungraded or partial runs explicitly, and keep its report
local. Do not pool these results with the explicit-context alternative,
which exposes the reference text directly instead of relying on native
skill discovery.

## Generate paired responses (explicit-context alternative)

Use the following controlled **explicit-context** comparison. This evaluates
the skill text, not an agent's automatic skill discovery or tool routing.
The case frontmatter allows Read and Skill, with up to 10 turns and 300 seconds.
For this comparison, neither arm needs external tools or project files; supply
the skill's own reference content in the skill-on arm and use one response
per fresh session (within the case's turn and time limits). Do not inspect the
example path from the error case: it is synthetic.

1. Make separate, clean sessions for every case, condition, and repeat.
   Disable history, memory, other skills, retrieval and external tools in both
   arms. Keep the same harness, shared system instructions, sampling
   configuration, and user prompt.
2. In **off**, send only the shared system instructions and the exact prompt
   body after its frontmatter. In **on**, append the instructions from the
   skill and its two reference files to the shared system instructions, then
   send exactly the same user prompt. Do not add a request to use the skill
   to the user message. Keep the instructions and user message separate.
3. Conduct five independent matched repeats per case, alternating or
   randomizing the condition order within each pair. Where the backend
   supports seeds, use the same seed in both arms for each repeat
   (104729 plus the zero-based repeat number). If seeds are unsupported,
   still match the settings and record that repeats are not seeded.
4. Save the response text privately, together with case, repeat, condition,
   request identifier, model snapshot, elapsed time and any transport or
   timeout error. Do not discard poor responses or rerun only the weaker
   condition. Report generation failures separately rather than treating a
   failed request as a passing answer. If a pair must be rerun after a
   transport failure, record the failure and rerun both arms.

The following offline input preparation command can be run from the pinned
checkout to inspect the exact case bodies and skill context. It writes no
files, makes no inference requests, and needs only Python 3. The terminal
output is input, not model output or a score.

```bash
python3 - <<'PY'
from pathlib import Path
import hashlib
import json

root = Path(".")
def body(path):
    return path.read_text(encoding="utf-8").split("---", 2)[2].strip()

paths = [root / "SKILL.md", *sorted((root / "references").glob("*.md"))]
context = "\n\n".join(f"### {p.as_posix()}\n{body(p) if p.name == 'SKILL.md' else p.read_text(encoding='utf-8')}" for p in paths)
for case in sorted((root / "evals").iterdir()):
    if not case.is_dir():
        continue
    prompt = case / "prompt.md"
    if not prompt.is_file():
        continue
    graders = sorted((case / "graders").glob("*.md"))
    inputs = [*paths, prompt, case / "case.yaml", *graders]
    print(json.dumps({
        "case": case.name,
        "user": body(prompt),
        "skill_on_system_append": context,
        "skill_off_system_append": "",
        "graders": [{"id": p.stem, "criterion": body(p)} for p in graders],
        "sha256": {p.as_posix(): hashlib.sha256(p.read_bytes()).hexdigest()
                   for p in inputs}
    }, ensure_ascii=False))
PY
```

Use the same output limit in both arms and enough context to fit the
skill-on inputs without truncation. Keep provider-side safety instructions
unchanged. The generated JSON lines are an input manifest for any runner
that accepts separate system and user messages, not a runner or an automated
scorer.

## Blind grading and aggregation (explicit-context alternative)

Give each completed answer an opaque random ID. Keep the condition/repeat
mapping separate until all criteria have been scored. Shuffle answers across
conditions. For each answer, give the judge the original user prompt, the
answer and **one** unchanged criterion from that case's grader files. Ask for
a binary pass/fail and a short reason supported by the answer. Do not show
the skill instructions, the model's condition, the paired answer, or other
scores. Grade the criteria independently, using the same judge settings.
Treat missing evidence as a fail. An invalid judge verdict is ungraded;
record it and resolve it before publishing a complete comparison. If possible,
have a second blind reviewer adjudicate ambiguous verdicts before unblinding.

Use the following result shape after unblinding. The entries below identify
the planned criteria, not observed counts. A complete run has five answers
per arm per case, so the planned denominator is the number of graders times
five. Report each criterion's pass and fail counts as well as case totals;
a case-level answer passes only when all its criteria pass. Report incomplete
answer or grading counts separately, and use the actual scored denominator.

| Case | Criteria per answer | Skill off: pass / fail | Skill on: pass / fail |
| --- | ---: | --- | --- |
| explains-build-error-without-inventing | 4 | Not run | Not run |
| explains-idempotent | 4 | Not run | Not run |
| rewrites-buzzwords-without-losing-facts | 5 | Not run | Not run |

For the build error, inspect exact quotation, relative-path resolution,
concrete checks, and honest uncertainty. For idempotency, inspect the
definition, duplicate effects on retries, the API example and plain language.
For the rewrite, inspect the payment threshold and UTC deadline, delivery
guarantee, retry count/backoff/cap, accuracy of the word substitutions and
rewrite-first format. Use the exact grader wording for decisions rather than
this index.

Publish the run manifest, per-case pass/fail totals for each arm, per-criterion
counts, and one or two short anonymized observed failure notes. Do not publish
private raw responses. No failure notes are available in this setup-only
document.

## Limitations

All three cases overlap the answers in the skill's own materials:

- **Build error:** `references/examples.md` includes the error prompt verbatim
  and a worked explanation and checks.
- **Idempotency:** `SKILL.md` supplies the definition, why retries matter, and
  concrete API examples that cover the answer.
- **Buzzword rewrite:** `references/examples.md` includes the source paragraph
  verbatim, a worked rewrite, and an explanation of the preserved constraints.

The explicit-context skill-on arm therefore receives the answers, and the
native with-plugin arm can access the same material if it opens the skill
and references. This is answer leakage: a gain may show recall or transfer
of worked answers rather than generalization to unfamiliar inputs. These
are smoke/regression cases, not an independent held-out evaluation or proof
of skill superiority. A separate held-out suite would be needed to test
generalization. A blinded judge can still infer a condition from answer
style, and model-based grading can be inconsistent. Temperature zero does
not guarantee determinism. Explicit reference injection does not measure
skill discovery or selective file reads; the native comparison measures a
different condition.
