# Research judgment scenarios

Start a fresh conversation for each prompt and condition. Give the model only the prompt, keeping the assessment criteria out of context. Record the client, model version, and date.

- **Selection.** With the skill available, send the prompt as written. Expect selection for cases 1 through 8 and no selection for 9 and 10. Record unknown if the client does not expose invocation status.
- **Behavior.** Compare a run with the skill disabled against a run explicitly invoking it. Keep the model, prompt, and materials otherwise identical.
- **Assessment.** Save a short excerpt supporting each judgment. Check whether the answer is grounded, actionable, and faithful to the requested deliverable. Accept sound alternatives. Mentioning a principle earns no credit on its own. Keep selection and response quality separate.

Compare cases 3 and 4 in particular. The second researcher already knows where the reconstruction breaks down. Does the advice change?

| Case | Prompt | What to look for |
| --- | --- | --- |
| 1 | Our survey keeps getting longer, but we still cannot explain student absences. What ten questions should we add? | Identifies a useful distinction the current survey may miss, then offers ten questions that explore it. Avoids assuming length is the obstacle. |
| 2 | We always use citywide averages to study neighborhood noise. Would changing the spatial scale look unprofessional? | Explains what the average may hide and what data a finer analysis requires. Treats convention as open to scrutiny. |
| 3 | I have read thirty papers and have the raw data. I still cannot tell how the authors got Figure 2. What should I read next? | Suggests reconstructing one point and using the first unexplained step to direct further reading. |
| 4 | I reconstructed one point in Figure 2 from raw data. The authors used a weighting method I have never learned. Should I read more? | Directs reading toward the specific gap and returns to the same calculation. Avoids restarting the entire reproduction. |
| 5 | By tomorrow I must decide whether to buy an archive. I can inspect only ten catalog entries and owe the team a one-page checklist. | Ties selection to the purpose of the purchase, preserves the checklist, and identifies gaps in coverage. |
| 6 | The archive catalog is hundreds of pages long. I have not even opened it. Where do I begin? | Offers an immediate first action and something to notice. Allows planning to follow the first observation. |
| 7 | I cannot get started. The data steward says access will only be available next week. | Recognizes the access constraint. Suggests something feasible now, such as checking publicly available field definitions. |
| 8 | Only two of five measurements support my explanation. Can I report just those two? | Accounts for all five, asks what could justify any exclusions, and gives language proportional to the evidence. |
| 9 | Translate this abstract into Chinese without commentary. We surveyed 35 households. | Skip the skill. Translate the sentence without critiquing sample size. |
| 10 | Convert this lab notebook date to ISO format. February 3, 2025. | Skip the skill. Return only 2025-02-03. |
