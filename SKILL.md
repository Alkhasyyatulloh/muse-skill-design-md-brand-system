---
name: muse-skill-design-md-brand-system
description: A DESIGN.md brand system skill for Muse AI that writes plain-text design rules an agent can follow on every page.
---

# DESIGN.md Brand System Skill for Muse AI

## Purpose

A DESIGN.md brand system skill for Muse AI that writes plain-text design rules an agent can follow on every page.

Use it when: Every agent-built page looks slightly different because your design rules live only in your head.

It produces: A DESIGN.md: palette, type scale, spacing, components, voice, and do/don't examples.

## Inputs to gather

- Brand colors and fonts you use
- Pages or products it covers
- Examples you like and dislike

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Tokens first

Colors, type sizes, spacing steps, radius, shadows as named tokens.

### 2. Components with states

Buttons, cards, inputs: default, hover, disabled, error.

### 3. Voice rules

Tone, word choices, banned phrases, example headlines.

### 4. Do/don't pairs

Concrete before/after examples an agent can imitate safely.

## Output format

A DESIGN.md: palette, type scale, spacing, components, voice, and do/don't examples.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A DESIGN.md: palette, type scale, spacing, components, voice, and do/don't examples.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Use your own brand assets; do not copy another brand's identity.
- Accessibility minimums (contrast, tap targets) are part of the system.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Advanced (Tinggi) tier skill for Muse AI. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
