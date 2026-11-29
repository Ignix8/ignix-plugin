---
name: growth-audit
description: Run the Ignix growth audit and guided set-up — a diagnosis of the connected social accounts from their real numbers against their niche, viral ideas from the niche, then Ignix set up (comment-to-DM, link in bio, welcome message, knowledge) and the first posts scheduled, with a review a week later. Use when the user asks for an audit, how to grow, how to set up Ignix, where to start, or is new to Ignix.
license: MIT
---

# Growth audit and guided set-up with Ignix

Requires the Ignix connector.

1. Call `start_growth_audit`. It returns the data, a visual report link and `guide`: what to do in the current stage.
2. Follow `guide` stage by stage, in the user's language. Ask what you need and wait for the answer at the end of each stage.
3. Move forward only with `update_growth_audit`. The server keeps the stage: a step from another stage is refused.

Never invent a number: if a block has no data, skip it. The niche ideas are other accounts' pieces: model their format, never copy their words.
