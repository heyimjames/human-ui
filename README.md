# Human UI

Review UI code for human design patterns. Use when asked to "review UI", "humanize interface", "audit design", "check accessibility", "make UI feel crafted", "define design taste", "interview me about design", or "what's my design style".

## Overview

Human UI is a design review skill that helps you craft interfaces that feel intentional and human-made, not algorithm-generated. It provides actionable feedback on UI code against established human design principles, plus an interactive interview mode to define your unique design taste.

## Features

### 🎨 UI Code Review
- Fetch fresh guidelines from authoritative sources
- Review code against human design principles
- Output findings with specific file and line references
- Check for common pitfalls in animation, typography, layout, and more

### 🎯 Design Taste Interview
- Interactive questionnaire to define your design taste
- Generates a personalized **Taste Profile** you can save and reference
- Build a foundation of opinions to guide all future design decisions

### 📋 Surface-Specific Guidance
- **Marketing & Landing Pages**: Hero sections, scroll pacing, brand expression, social proof
- **In-App Product UI**: Consistency, states (loading, error, empty), power user features, data presentation

## Quick Start

### For UI Code Review

```
Review the UI in src/components/**/*.tsx
```

Or specify a single file:

```
Review src/components/Button.tsx
```

### For Design Taste Interview

```
Interview me about my design taste
```

The skill will ask 8 core questions and generate a Taste Profile at the end.

## Key Principles

### Taste & Craft
- **Taste is having opinions** — AI has none. You need them.
- Collect references obsessively
- Define your vibe and commit to it
- Handcrafted details compound over time
- Constraints breed taste
- Prioritize feel over features

### Micro-interactions & Animation
- Animation is personality—choose deliberately
- Use spring physics over bezier curves
- Stagger list reveals (30-50ms delay)
- Design exits as carefully as entrances
- Respect `prefers-reduced-motion`
- Every interactive element needs hover feedback

### Dark Mode
- Never use pure black (#000000)
- Use #1a1a1a instead

### Typography
- Use `text-wrap: pretty` for better line breaking
- Vary fonts intentionally
- Choose clean neutrals (Inter, SF Pro) or distinctive personalities (custom foundries)

### Layout & Density
- **Marketing**: Asymmetry, generous whitespace
- **Product UI**: Consistent grids, density based on use case

### Icons
- Design three states: stroke, duotone, solid

## Design Taste Interview Questions

1. **Pick 3 adjectives** for how your product should feel
2. **What apps do you love using?** (for feel, not features)
3. **What do you hate in interfaces?**
4. **Spatial preference**: Dense or spacious?
5. **Animation personality**: Snappy or playful?
6. **Color mood**: What palette resonates?
7. **Typography character**: Neutral or distinctive?
8. **What's the one thing that would make it feel "you"?**

## Output Format

### Code Review
Findings are output as `file:line` format with specific feedback and context.

### Taste Profile
```markdown
## Taste Profile: [Product Name]

**Vibe**: [3 adjectives]
**References**: [Apps they mentioned]
**Avoid**: [Things they hate]
**Density**: [Dense/Balanced/Spacious]
**Motion**: [Snappy/Balanced/Playful]
**Color**: [Palette description]
**Typography**: [Direction]
**Signature detail**: [Their "one thing"]
```

## Metadata

- **Author**: heyimjames
- **Version**: 1.1.0
- **Guidelines Source**: https://guidelines.sh/api/guidelines?type=ui

## License

See LICENSE file for details.
