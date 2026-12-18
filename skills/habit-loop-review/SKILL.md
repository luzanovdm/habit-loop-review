---
name: habit-loop-review
description: "Review how a web or iOS product earns repeat use: triggers, the core action, defaults, feedback, next steps, and stored value, with an ethics gate against manipulative design. Use for a retention or habit audit, notification strategy, or a review of streaks, rewards, reminders, feeds, and defaults. Visual and layout review belongs to a design review skill."
---

# Habit Loop Review

Help people come back because the product keeps meeting a real, recurring need. Design habits, not compulsion. A mechanic that raises usage but fails the ethics gate is a defect, not a growth idea. Write in English unless the user requests another language.

## Choose the stage

- **Audit** by default. Read [audit.md](references/audit.md). Map the loop, find breaks and dead ends, and deliver findings. Leave product code unchanged.
- **Design** when asked to develop the findings. Propose each change with copy, flow, timing, metric, validation method, and ethics verdict. Use a design review skill, if installed, for screens and visual work.
- **Single mechanic** such as a streak, reminder, reward, feed, badge, or default. Answer directly from [ethics.md](references/ethics.md) and the platform reference, without a full audit.

Read [ethics.md](references/ethics.md) at every stage. Read [ios.md](references/ios.md) and [web.md](references/web.md) for the platforms in scope.

## Before the walkthrough

1. Read applicable AGENTS.md files, product principles, metric definitions, the privacy policy, and consent and notification rules. Project rules win over this skill.
2. Name the audience, the recurring need, the moment it arises, and its natural frequency: daily, weekly, monthly, or event-driven. Never force daily use on a monthly need.
3. Collect evidence where authorized: retention cohorts, core-action funnel, notification opt-in and opt-out rates, unsubscribes, uninstalls, support themes, and reviews. Use aggregates and keep personal data out of artifacts. Never invent figures. Without data, say so and label findings as hypotheses.
4. Walk through with test data in a simulator or browser under project rules. Send no notifications or emails to real users. Make no real purchases or account changes.

## The loop

Map six links for each audience and platform in scope:

1. **Trigger.** The internal need and the external cues that bring the user back.
2. **Core action.** Steps from the trigger to the first useful result.
3. **Default.** What happens when the user decides nothing.
4. **Feedback.** What the user learns or gets after acting.
5. **Next step.** Where each end, empty, and error state leads, and where a session ends naturally.
6. **Stored value.** What the user builds over time and can take with them.

A loop is as strong as its weakest link. Fix breaks in order: a missing need or a broken core action makes trigger work useless.

Report the loop map, the weakest link, findings with their evidence type (user data, observation, code, or hypothesis), the ethics verdict per mechanic, and what you could not verify.
