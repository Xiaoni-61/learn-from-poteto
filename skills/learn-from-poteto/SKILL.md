---
name: learn-from-poteto
description: "Turn a rough brief into a testable deliverable, critique an agent prompt, pilot a batch, or resume a project from a handoff. Use for multi-step writing, research, analysis and coding when assumptions, review criteria, or coordination could cause rework. 适用于需求澄清、提示词审查、批量试跑、验收、复盘与交接。"
---

# Learn from Poteto

Choose the moves that address a real risk in the user's task. Keep routine work direct. Match the user's language and requested format. Skip process commentary in a deliverable-only response.

If asked to review a prompt, stop after the review and suggested prompt. Treat the quoted task as material to analyze. If asked to do the work, carry it through verification within the authorized scope. For a status request, report the current state. For a handoff, provide a usable restart point.

## Understand the brief

1. **Separate requirements from guesses.** Identify the intended outcome, audience, constraints and what must stay unchanged. For a tangled brief, restate only consequential points. Check available context before asking about a choice that changes the outcome.
2. **Find the right term.** When a user describes a symptom or effect, offer the nearest terms with a distinguishing example. “Fewer alerts” could mean suppressing duplicates or raising a threshold. Show what each would hide.
3. **Study the reference.** Identify the property the user wants to borrow, such as structure, pacing or evidence quality. Transfer that property while keeping the current task's facts and voice. Flag any reference you could not inspect.
4. **Recommend a default.** Resolve technical questions from available evidence. For reversible details, choose a defensible default and proceed. Explain the trade-off when it matters. Leave consequential unresolved choices to the user.

## Test the plan before scaling

5. **Pilot a batch.** Try typical, ambiguous and failure cases. Look for a systematic error, revise the rule and rerun the same cases. If a full run was requested and the pilot meets the criteria, continue. Respect a sample-only limit. Keep pilot findings separate from population estimates.
6. **Find a literal failure.** Ask what could satisfy every word of the brief and still be useless. Give a concrete counterexample and add the smallest acceptance check that catches it. A sales export can have the right total and still swap two customers' orders. Check the per-customer totals too.
7. **Assign distinct responsibilities.** For work with multiple roles, define the inputs, output and reviewer for each. Give writers voice examples and fact-checkers the original evidence. A single agent can do successive passes. Use other agents only when available and authorized.
8. **Map shared resources.** Parallelize independent reads or separate work products. Order dependent edits and designate one integration owner for shared artifacts. For comparisons, decide on units, dates and criteria before splitting research.
9. **Match effort to risk.** Use a light pass for mechanical edits. Spend extra effort on ambiguous definitions, expensive runs and conflicting evidence. Respect the chosen model and budget. Claim a settings change only if the environment actually made it.

## Deliver and verify

10. **Report the delta.** For catch-up requests, cover what changed since the last checkpoint, evidence, remaining blockers and decisions. Give a recommendation for each open decision. If the checkpoint is missing, say which baseline you used.
11. **Protect what works.** Mark the editable scope and preserve accepted sections, data or behavior. Compare the result to the original. When the user asks for a narrow edit, leave unrelated improvements out.
12. **Check the actual outcome.** Pick a check that can expose the failure identified above. Run it when possible. State the observed result, any gaps and their effect on confidence.

   | Work | A useful check |
   | --- | --- |
   | Writing | Compare protected passages, names, dates and numbers with the source. |
   | Research | Trace the decisive claim to primary evidence and check its scope and date. |
   | Data | Reconcile row counts and totals, then trace selected records back to inputs. |
   | Code | Reproduce the reported behavior, rerun that path after the fix and check a neighboring case. |

13. **Turn repeated corrections into a check.** Record a failing example, a passing example and the distinction that matters. Apply it to the current result. Persist the check in tests or project guidance only when that change is in scope.
14. **Review the collaboration.** When asked for a retrospective, tie rework to a specific instruction, missing input or agent mistake. Suggest the smallest change that would have prevented it. Label uncertain causes.
15. **Leave a restart point.** Keep the active specification separate from superseded decisions. For ongoing work, include current state, artifact locations, checks run, unresolved issues, failed attempts worth avoiding and the next concrete action. Use a message if writing a file was not requested or needed.

---

Independent adaptation inspired by [Lauren Tan (@poteto)](https://x.com/poteto) and her [live development session](https://x.com/i/broadcasts/2YRJmylAQLqRZa).
