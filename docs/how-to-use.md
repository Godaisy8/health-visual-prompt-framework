# How To Use

## 1. Choose the Layer

This framework has two layers:

```text
Open Framework Layer
Private Brand Layer
```

The open layer contains general methods and reusable style structures.

The private layer contains real brand assets and must stay out of the public repository.

## 2. Prepare Inputs

For every task, prepare:

```text
Topic:
Title:
Subtitle:
Audience:
Platform:
Canvas:
Style ID:
Key points:
Medical disclaimer:
Forbidden elements:
```

## 3. Select a Style

Use `prompts/visual-style-library.yaml` to choose one of the 4 core styles.

Examples:

```text
Style 04: process explanation
Style 08: saveable knowledge card
Style 10: opinion editorial cover
Style 11: viral educational comic
```

## 4. Generate a Prompt

Use `MASTER_PROMPT_OPEN.md` as the fastest single-file entry.

Or use the matching `prompts/style-XX.md` template for one style at a time.

Replace:

```text
{Title}
{Subtitle}
{KeyPoints}
```

Keep placeholders:

```text
BrandName
BrandLogo
BrandSymbol
BrandSlogan
SearchKeyword
```

Do not add private brand assets to the open version.

## 5. Add Private Brand Layer Locally

In your private workspace, replace placeholders with your real brand assets:

```text
BrandName -> your brand name
BrandLogo -> your official logo
BrandSymbol -> your official symbol
BrandSlogan -> your slogan
SearchKeyword -> your search phrase
```

Do not commit those replacements to the public repository.

## 6. Run Benchmarks

Use `prompts/benchmark-prompts.md` to test AI tools.

Test one style at a time.

Keep the title fixed across the 4 core styles.

Compare:

- Style separation
- Text legibility
- Health compliance
- Placeholder discipline
- Visual usefulness

## 7. Health Compliance

Every health-related image must avoid:

- Diagnosis claims
- Cure guarantees
- Prescription instructions
- Fear-based imagery
- Real patient records
- Identifiable medical information

Include:

```text
This content is for educational reference and cannot replace medical diagnosis.
```

Or a localized equivalent.
