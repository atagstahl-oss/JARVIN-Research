# Selected results

These are internal findings from separate comparisons.

## Knowledge growth

Across two successive runs, JARVIN’s knowledge base grew from **307 to 401 rules** and from **11,953 to 17,945 recorded experiences**. These counts describe what accumulated. They do not measure how many distinct capabilities were gained.

## Did earlier learning matter?

**Successful proofs followed a 2 → 0 → 2 pattern.** The same eight questions and supporting evidence were used in all three conditions. Two questions required a proof. Six required abstention.

| Earlier learned rule | Successful proofs | Missed proofs | Correct abstentions | False positives |
| --- | ---: | ---: | ---: | ---: |
| Available | 2 | 0 | 6 | 0 |
| Withheld | 0 | 2 | 6 | 0 |
| Restored | 2 | 0 | 6 | 0 |

With the rule withheld, JARVIN abstained on all eight questions. The two abstentions where a proof was required count as misses. A false positive would mean claiming a proof where abstention was required. Restoring the rule brought back both original proofs unchanged.

## How did a conventional method compare?

In a separate comparison, the conventional method looked for reasoning paths shared by the positive training examples. Like JARVIN in the retention condition, it could carry verified rules forward to the next task. All three conditions started with the same knowledge and received the same examples.

| Condition | Correct answers |
| --- | ---: |
| JARVIN retaining prior knowledge | 32 of 32 |
| JARVIN after a reset between tasks | 24 of 32 |
| Conventional method | 32 of 32 |

Retention helped relative to a reset. The conventional method matched JARVIN’s best score with fewer reads during search.

## Where did performance fall short?

In a larger evaluation, JARVIN missed **80 of the 416 required proofs**. It correctly abstained on all 416 remaining questions. An initial attempt to reduce runtime failed a consistency check. After a correction, the revised run finished sooner with the same checked outcomes as the reference, including the same missed proofs.

[Limitations](LIMITATIONS.md) · [Overview](README.md)
