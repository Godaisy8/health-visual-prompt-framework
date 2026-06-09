# Health Visual Prompt Framework Lite

**Generate Consistent Health Education Visuals with AI**

One prompt framework.  
Four proven visual styles.  
Designed for health education, patient communication, and medical content creation.

![Core Style Preview](examples/assets/core-style-preview.png)

---

## Why This Project

Most AI-generated health visuals suffer from:

- inconsistent layouts
- unstable information hierarchy
- random branding
- poor readability
- sensational medical imagery

This framework provides a structured approach to creating health education visuals that are:

- clear
- trustworthy
- reusable
- mobile-friendly
- medically responsible

---

## What Is Included

### Core Framework

**Health Visual Prompt Framework Lite**

A copy-ready prompt system for health education visuals.

Start here:

[MASTER_PROMPT_OPEN.md](MASTER_PROMPT_OPEN.md)

### Four Core Styles

| Style | Name | Best For |
| --- | --- | --- |
| Style 04 | Structured Infographic | processes, mechanisms, timelines, decision trees, comparisons |
| Style 08 | Knowledge Card | checklists, summaries, beginner guides, saveable content |
| Style 10 | Opinion Editorial | viewpoints, article covers, industry observations |
| Style 11 | Viral Educational Comic | cognitive reversals, patient education, simplified explanations |

See the full style guide:

[STYLE_GUIDE.md](STYLE_GUIDE.md)

---

## Framework Structure

```mermaid
flowchart TD
  A["Topic"] --> B["Content Structure"]
  B --> C["Style Selection"]
  C --> D["Brand Placeholder Layer"]
  D --> E["Final Prompt"]
  E --> F["Image Generation"]
```

---

## Philosophy

This project is not about creating beautiful posters.

It is about creating understandable health education visuals.

The goal is:

```text
Less decoration.
More communication.
```

---

## Example

### Core Style Preview

![Core Style Preview](examples/assets/core-style-preview.png)

### Input

```text
Title:
What is a Specialized Diagnostic Test?

Key Message:
Specialized testing ≠ special examination
Specialized testing = disease-specific diagnostics

Style:
Style 04｜Structured Infographic
```

### Output

![Structured Infographic Example](examples/assets/structured-infographic-example.png)

More examples:

[EXAMPLES.md](EXAMPLES.md)

---

## Brand Placeholder System

This open-source version does **not** contain any private brand assets.

Use placeholders only:

```text
BrandName
BrandLogo
BrandSymbol
BrandSlogan
SearchKeyword
```

Users should replace these with their own branding layer outside the public repository.

This separation keeps the framework reusable across organizations and projects.

---

## Recommended Workflow

### Step 1

Choose a content topic.

### Step 2

Select a visual style.

### Step 3

Fill in title and key message.

### Step 4

Generate the final prompt.

### Step 5

Generate the image using tools such as:

- GPT Image
- Doubao
- Midjourney
- Flux
- other image-capable AI systems

---

## Example Use Cases

### Health Education

- women's health
- chronic disease education
- patient guidance

### Medical Communication

- diagnostic explanation
- treatment pathway explanation
- screening education

### Healthcare Marketing

- educational campaigns
- awareness projects
- public health communication

---

## Repository Structure

```text
.
├── README.md
├── MASTER_PROMPT_OPEN.md
├── STYLE_GUIDE.md
├── EXAMPLES.md
├── LICENSE
├── examples/
│   ├── assets/
│   │   └── structured-infographic-example.png
│   └── example-workflow.md
├── prompts/
│   ├── brand-core-template.md
│   ├── visual-style-library.yaml
│   ├── style-04.md
│   ├── style-08.md
│   ├── style-10.md
│   ├── style-11.md
│   └── benchmark-prompts.md
├── docs/
│   └── how-to-use.md
└── private/
    └── README-private-layer.md
```

---

## Roadmap

### Version 1

- Core framework
- 4 visual styles
- Open master prompt
- Benchmark prompts

### Version 2

- Content Skill Library
  - Hunzhi-style explanation
  - TED storytelling
  - Decision Mapping
  - Deep Observation Framework

### Version 3

- Prompt Automation Toolkit

---

## License

MIT License.

Free for personal and commercial use.

---

## Acknowledgements

Built through iterative testing across multiple AI image generation systems.
