---
name: complementary-plugins
description: List and install plugins that complement synthetic-data: custom-model-planning, data-annotation. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `synthetic-data` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `custom-model-planning` | `danielrosehill` | Plan small custom models and fine-tunes, then save training recipes privately and run them on Modal, RunPod or local Unsloth | https://github.com/danielrosehill/Claude-Custom-Model-Planning-Plugin |
| `data-annotation` | `danielrosehill` | General-purpose data labelling and annotation: design annotation schemas, set up annotation UIs (Label Studio, private Hugging Face Spaces), set up… | https://github.com/danielrosehill/Data-Annotation-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install custom-model-planning@danielrosehill
   claude plugins install data-annotation@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- synthetic-data generates training pairs, data-annotation labels them, custom-model-planning fine-tunes on them.
