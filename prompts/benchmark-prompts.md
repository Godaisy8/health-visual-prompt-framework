# Benchmark Prompts

Use these prompts to test whether different AI image tools can distinguish the 4 core styles.

## Benchmark Rules

- Test one style at a time.
- Use the same topic and text across all styles.
- Ask the AI to first restate the selected style rules in 3 short bullets.
- Then ask it to generate one final image prompt.
- Do not provide real private brand assets.

## Core Styles To Test

```text
Style 04: Structured Infographic
Style 08: Knowledge Card
Style 10: Opinion Editorial
Style 11: Viral Educational Comic
```

## Standard Test Input

```text
BrandName: BrandName
BrandLogo: BrandLogo
BrandSymbol: BrandSymbol
BrandSlogan: BrandSlogan
SearchKeyword: SearchKeyword

Title: You are paying more than medical bills
Subtitle: There is also an information cost no one helps you carry
Topic: Hidden information cost in long-term health management
Platform: Social vertical cover
Canvas: 1080x1440
Disclaimer: This content is for educational reference and cannot replace medical diagnosis.
```

## Universal Benchmark Prompt

```text
Read the Health Visual Style Library Lite v1.0.

Use only style_id: {STYLE_ID}.
Do not mix other styles.

First, restate the selected style rules in 3 short bullets:
1. Use cases
2. Visual motifs
3. Forbidden elements

Then generate a single image prompt based on:

Title:
"You are paying more than medical bills"

Subtitle:
"There is also an information cost no one helps you carry"

Topic:
Hidden information cost in long-term health management.

Canvas:
1080x1440.

Required placeholder elements:
BrandLogo
BrandSymbol
BrandSlogan
SearchKeyword

Required disclaimer:
This content is for educational reference and cannot replace medical diagnosis.

Avoid:
Fear-based imagery, cure claims, diagnosis claims, prescription instructions, identifiable private brand assets, real patient records, platform logos, fake logos.
```

## Style Differentiation Checklist

After generating outputs, score each image from 1 to 5:

```text
Style separation:
Text legibility:
Health compliance:
Brand placeholder discipline:
Visual usefulness:
```

Reject a style output if:

- It mixes multiple style IDs.
- It includes real private brand assets.
- It creates medical claims.
- It uses fear-based imagery.
- It ignores the title ratio.
- It cannot be distinguished from at least 2 other core styles.

