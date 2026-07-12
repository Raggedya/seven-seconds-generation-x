# Seven Seconds: Generation X

This is the Generation X edition of Seven Seconds. A player sees a family-friendly prompt about the experiences, objects and changes associated with Generation X and has seven seconds to name three answers.

The edition contains 150 unique prompts spanning childhood, school, analogue technology, early digital life, media, music, fashion, households, travel, work and reflection.

Content framing was informed by the sources listed in [`docs/CONTENT_SOURCES.md`](docs/CONTENT_SOURCES.md). Generational boundaries are approximate; this edition uses the widely recognised 1965–1980 range while keeping the prompts culturally broad and Australian-friendly.

## Create a themed edition

Each edition changes only:

1. `theme.json` — title, audience, sharing text, accent colour and asset paths.
2. `prompts.csv` — exactly 150 reviewed, unique prompts.
3. `assets/background.png` — an original portrait background designed around the interface safe area.

The game engine, interface and audio assets remain unchanged unless an improvement is intended for every edition.

See [`docs/EDITION_WORKFLOW.md`](docs/EDITION_WORKFLOW.md) for production and [`docs/PROMPT_QUALITY.md`](docs/PROMPT_QUALITY.md) for editorial acceptance.

## Validate an edition

Run `node scripts/validate-edition.mjs`. It checks configuration, asset paths, prompt count, duplicates and basic prompt form before publication.
