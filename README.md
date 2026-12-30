# JARVIN Research Preview v0.0.2

**A research preview with a recorded demo—not an interactive software release.**

This repository presents selected internally reported results. It does not include runnable JARVIN software or the data needed to reproduce the experiments.

**Can JARVIN reuse a rule it learned earlier to solve a later problem?**

[![JARVIN demo showing a graph of stored relationships](demo/JARVIN-Thumbnail.png)](demo/JARVIN-Demo.mp4)

[Watch or download the demo](demo/JARVIN-Demo.mp4) · 1 minute 54 seconds · English narration and optional captions

The demo shows JARVIN’s recorded interface, how relationships change over time, and how a correction survives a restart. It also presents results from separate tests of rule reuse.

## Demonstrated capabilities

In an internal test, JARVIN answered the same eight questions with an earlier rule available, withheld, then restored. Successful proofs went from **2 → 0 → 2**. Both original proofs returned unchanged. JARVIN correctly abstained on the other six questions each time.

In a separate comparison, JARVIN scored **32/32** with prior knowledge and **24/32** after a reset. A conventional method also scored **32/32** with fewer search reads. In a larger test, JARVIN missed **80 of 416** required proofs.

These results come from synthetic tasks. Independent replication is still needed. Whether reusing a rule helps JARVIN learn new rules faster remains open.

[Selected results](SELECTED_RESULTS.md) · [Research status](RESEARCH_STATUS.md) · [Limitations](LIMITATIONS.md)

## The Q principles

A Q represents a unit of knowledge. Knowledge can persist even when a particular answer does not use it. A relationship matters when it changes what the system can establish from evidence.

**Q IS ONE.**

**Q DEVELOPS Q.**

**IN TRUST WE HOPE.**

## Long-Term Research Vision

The following are **future research objectives**. The experiments in this preview have not demonstrated these capabilities.

- **Autonomous tool development** — Identify when a task needs a new tool, then design and test it independently.
- **Code generation** — Write code for a specified task and check its behavior against the requirements.
- **Construction of new functional systems** — Combine tools and components into a working system that can complete a new task.
- **Verified integration of acquired capabilities** — Add a newly acquired capability, verify that it works in the wider system, and check that earlier capabilities still work.

## Support JARVIN

I develop JARVIN independently with limited personal resources. I’m seeking SSD storage and other hardware, compute resources, AI development credits, and financial support for continued research and development. I also welcome independent researchers who want to replicate the rule reuse test or compare JARVIN with conventional methods.

[Contact and replication inquiries](CONTACT.md)

## Rights

Copyright © Andre Thome. All rights reserved. See the [rights notice](LICENSE).
