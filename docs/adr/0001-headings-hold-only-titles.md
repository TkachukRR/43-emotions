# ADR 0001: Headings hold only their titles

- Status: accepted
- Date: 2026-12-10

## Context

Ten panels were written as `<h2 class="title">Title … content … </h2>`: the video box, the waveform canvas and the whole chat transcript were children of the heading. HTML allows only phrasing content in a heading, and screen readers announced each panel's content as part of its heading, so the "Text Expressions" heading was the entire conversation.

The content inherited its text style (colour, weight 500, letter spacing) from the `h2`.

## Decision

- Every `h2` holds only its title; the panel content follows it inside the same `section`.
- The inherited style moves to the three sections whose content used to be inside the heading (`.section.video`, `.section.audio`, `.section.text:not(.indicators)`).

## Consequences

- The heading outline lists the panel titles only; Lighthouse and pa11y report no heading or structure issues.
- A screenshot comparison at 1440 × 900 showed no layout change; the only visible differences come from the separate contrast and font-size fixes.
