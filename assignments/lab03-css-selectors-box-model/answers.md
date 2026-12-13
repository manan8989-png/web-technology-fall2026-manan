# Lab 3 — Part D answers

## Box-model numbers

Write ONE number after each colon (pixels, no "px"). Don't change anything else on the line.

A box has `width: 300px; padding: 20px; border: 5px solid; margin: 10px;`

- N1 how wide the box is, not counting margin, with the default box-sizing:
- N2 how wide the box is, not counting margin, with `box-sizing: border-box`:
- N3 how wide the content area is, with `box-sizing: border-box`:

## Explain it

Write at least 2 full sentences under each "Your answer:" line, in your own
words. Don't delete or change the question lines.

## Q1. In your page, `.note` and `#special` both set a colour for the second paragraph. Which colour does it show, and why?

Your answer:ID selectors are more specific than class selectors, so #special wins. The rule is called specificity. Even if a class rule is written after the ID rule, the ID will still win because it has a higher priority.


## Q2. What is the difference between `padding` and `margin`? Which one gets the card's background colour?

Your answer:I found hex easiest to read because it is short. The box model is like a rectangle around every HTML element. It includes the content, padding, border and margin. Padding is inside the border, margin is outside.
