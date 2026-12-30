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
pair with the same snapshot; don't compare different models.

## Generate paired responses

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

## Blind grading and aggregation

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

Three narrowly scoped cases are a useful smoke test, not a representative
sample of technical writing or proof of skill superiority. The idempotency
case is close to an example in the skill itself, so its result may measure
transfer of that example. A blinded judge can still infer a condition from
answer style, and model-based grading can be inconsistent. Temperature zero
does not guarantee determinism. Explicit reference injection tests exposure
to skill material; it does not measure discovery, selective file reads, or
the performance of Claude's native Skill tool. A native-harness comparison
would be a separate experiment with fresh, matched profiles differing only
in the installed skill.
