# Habit Loop Review

A skill for AI coding agents that support SKILL.md. It reviews how a web or iOS product earns repeat use. It maps the habit loop, finds where it breaks, and checks every mechanic against an ethics gate.

Suppose a budgeting app sends "We miss you!" after a week of silence, logging an expense takes five taps, and the search screen ends in "No results". The skill rewrites the reminder around the user's real situation, cuts the core action to the fewest steps, gives the empty search a useful next step, and rejects ideas such as confetti for spending or random rewards tied to money.

## The loop

1. **Trigger:** the user's real need and the cues that bring them back.
2. **Core action:** steps to the first useful result.
3. **Default:** what happens when the user decides nothing.
4. **Feedback:** what the user learns or gets after acting.
5. **Next step:** no dead ends, but honest stopping points.
6. **Stored value:** what the user builds and can take with them.

The goal is habit, not compulsion. A mechanic that raises usage but fails the regret test or removes user control is reported as a defect.

## Install

On macOS or Linux, clone the repository and link the skill folder into the skills directory of your agent. The examples below are for Codex and Claude Code; other agents that read SKILL.md work the same way. These commands assume you have no existing skill with the same name.

```sh
git clone https://github.com/luzanovdm/habit-loop-review.git
cd habit-loop-review

# Codex
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
ln -s "$PWD/skills/habit-loop-review" "${CODEX_HOME:-$HOME/.codex}/skills/habit-loop-review"

# Claude Code
mkdir -p "$HOME/.claude/skills"
ln -s "$PWD/skills/habit-loop-review" "$HOME/.claude/skills/habit-loop-review"
```

Start a new session in your project. Call the skill by name, for example `$habit-loop-review` in Codex or `/habit-loop-review` in Claude Code. To update the skill, run `git pull --ff-only` in this repository.

## Example prompts

**Audit**

> $habit-loop-review Audit how the app earns repeat use on iOS and web. Map the loop for new and returning users, list dead ends, review every notification and email, and give me up to 10 recommendations with a metric and a guardrail each. Leave the code unchanged.

**Single mechanic**

> $habit-loop-review We want to add a daily streak. Check it against the ethics gate and propose a version that helps users without punishing rest days.

**Notification plan**

> $habit-loop-review Write a cue plan for reminders: trigger condition, copy, timing, frequency cap, and opt-out path for each.

## Related skills

Use [ios-design-awards](https://github.com/luzanovdm/ios-design-awards) or [web-design-review](https://github.com/luzanovdm/web-design-review) for visual design, layout, and implementation review. This skill covers the behavior loop around those screens.

Keep analytics exports, test accounts, and reports outside this public skill repository.
