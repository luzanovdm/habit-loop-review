# Habit loop audit

## Define the need and the metrics

State the recurring need in the user's words, the situation that triggers it, and its natural frequency. Pick one value metric that rises only when users get real value, such as tasks completed correctly or decisions resolved. Use retention (D1, D7, D30, or cohorts matched to the natural frequency), core-action completion, and notification opt-out as diagnostics. Add guardrails that must not worsen: opt-outs, unsubscribes, uninstalls, complaints, refunds, and reported regret. A retention gain that moves a guardrail the wrong way is not a win.

## Walk each link

1. **Trigger.** List every external cue: notification, email, badge, widget, reminder, and in-product prompt. For each, record the condition, copy, timing, weekly frequency per user type, and how to tune or turn it off. Does the copy speak to the user's situation, such as a bill due tomorrow, rather than to the product, such as "We miss you"? Does it arrive when the need arises? Which internal need should bring the user back without a cue, and does onboarding and copy connect the product to it?
2. **Core action.** Name it. Count steps from a cold start and from each cue to the first useful result. Measure input effort and, on phones, one-handed reach. Check that a new user gets value in the first session. Lower the bar for "done" when partial progress still helps the user: Duolingo reports that letting one lesson extend a streak, separately from the daily goal, raised day-14 retention by 3.3% ([Duolingo](https://blog.duolingo.com/improving-the-streak)). Never lower it where it hides accuracy, for example in money or health data.
3. **Default.** List every decision the user faces. Give each a default that serves the user. Defaults shift choices strongly ([Johnson and Goldstein, 2003](https://journalofethics.ama-assn.org/2005/09/jdsc1-0509.html)), so each default is a design decision with responsibility. A preselected option that costs money, shares data, or subscribes is a defect.
4. **Feedback.** What changes after the action? Prefer feedback that shows progress toward the user's own goal and explains what happened. Use variety only where it is inherent to the content, such as new articles. Never attach random or variable rewards to money, risk, or health.
5. **Next step.** List every dead end: empty search, end of a list, completed task, error, offline, and expired session. A dead end leaves a user who wants more with nothing; give it a useful next step. A stopping point marks a finished task; say clearly that it is done. Keep natural stopping points, and avoid autoplay or endless feeds in task tools.
6. **Stored value.** What accumulates: history, rules, preferences, connections, progress? Does it make the product better for this user? Can the user see, edit, export, and delete it? Lock-in through withheld data fails the ethics gate.

Repeat the walk for a new user, a returning user after a gap, and a user whose need is already met. Record steps, cues received, and where the loop breaks.

## Deliverables in habit-review/

1. **Verdict.** The need and its frequency, loop strength, weakest link, three main breaks, and what to preserve.
2. **Loop map.** For each link: current behavior, evidence, break, and target.
3. **Up to 10 recommendations, H01–H10**, ranked by user value. Give the root cause, link, change (copy, timing, flow, or default), the metric it should move, the guardrail that must not worsen, validation method, ethics verdict (pass, change, or reject), confidence, effort, and priority. Stop when the evidence runs out.
4. **Cue plan.** For each notification, email, badge, or reminder: trigger condition, copy, timing, frequency cap, user control, and opt-out path.
5. **Rejected mechanics.** Each existing or proposed mechanic that fails the ethics gate, the reason, and a safer alternative.
6. **Validation plan.** Cohort comparison against guardrails, A/B tests only when traffic can reach a decision, and short interviews about value and regret.

In chat, give the verdict, five first actions, rejected mechanics, and links to the report.
