
<!-- markdownlint-disable MD031 -->
<!-- markdownlint-disable MD032 -->
<!-- markdownlint-disable MD033 -->
<!-- markdownlint-disable MD036 -->
<!-- markdownlint-disable MD041 -->
<div id="top-of-doc"></div>

# DESIGN.md - Creation Guide | claude-ai-doc | 11/06/2026 |

[Github](https://github.com/popados) | [Jump to End](#end-of-doc)

***

## Specifications

***

### DayNum | x/x/20xx - Today

***

### Day 001 | 11/7/2026 - Satuday

#### How to write a DESIGN.md file Claude can actually use

1. Stage 1: Analysing what’s already out there
0
   - The pattern showed up fast. Almost every underperforming file starts the same way: with a colour palette. No context before the first hex code. No sense of what the product does, who it serves, or what a good decision looks like in that specific product environment.

   - What a model actually needs is constraint: here’s what the system allows, what it forbids, and what to do when it reaches an edge case.

   - `primary: #1B4DFF` — used for CTAs and active states only. Never use it as a background, never decorative. One primary action per screen. If you need two, reconsider the layout.

     - Value first, then intent, then boundary.

     - The strongest examples all had one thing in common: rationale embedded directly into token definitions.

2. Stage 2: Building one from scratch

   - The first decision that matters is sequence.

     - Start with a product brief — just two or three sentences before any token appears.

       - What does the product do?

       - Who uses it?

       - What must the UI help them accomplish?

       - That brief shapes every downstream decision before the model reads a single colour value.

   - Then come the tokens, written for constraint rather than description.

   - Then typography — not just the scale, but when each level should be used and what it should never be used for.

   - Then component logic — not what a card looks like, but when to use a card instead of a list row. That decision layer is consistently missing from files that technically look complete but still produce inconsistent interfaces.

   - And finally, the don’ts section.

     - Things the system never does. No gradients. Status colours are reserved. Error states must always use text plus colour, never colour alone.

       - Eight well-chosen rules will do more to prevent bad output than doubling the size of the token section.

3. Stage 3: Encoding the process as a skill

    - The skill begins with a mandatory interview before anything gets generated.

      - Four questions.

        - Product context

        - Existing tokens

        - The UI’s core job

        - The constraints

    - It moves through the file in the right order.

      - Brief first

      - Tokens with intent and boundary

      - Typography with decision logic

      - Components

      - The don’ts section

    - At the end, it suggests a diagnostic loop: generate three screens, identify where the output drifts, add the missing constraints, and repeat.

4. Stage 4: Letting Claude generate a DESIGN.md

   - What it skipped was the interview (first part of the skill).

     - The questions that establish what the product does

     - Who it serves

     - What the UI must always do

     - What it must never do

   - Instead, Claude inferred all of that from the Figma files. It made assumptions about the product’s purpose, wrote design principles without being told, and invented constraints based on visual patterns it observed.

5. What I’m taking away from this

   - It is a communication layer between your design system and a model.

   - The brief, the intent, the constraints, and the don’ts: that is the real work.

   - And the interesting part is that this work turns out to be useful far beyond AI tooling. It is simply good design documentation. The model benefits from it, but so does every designer or developer who touches the product after you.

#### 7 Tips for consistent AI-generated UI

## End of Document

***

[Jump to Top](#top-of-doc)

<div id="end-of-doc"></div>

<details>
<summary>
Notes :
</summary>
</details>

