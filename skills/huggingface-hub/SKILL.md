---
name: huggingface-hub
description: "Inspect Hugging Face model and dataset artifacts. Use when: (1) checking model cards, dataset cards, licenses, configs, and tags, (2) linking papers to released checkpoints or datasets, (3) reviewing eval metadata, or (4) verifying reproduction artifacts."
metadata: { "openclaw": { "emoji": "🤗", "requires": { "bins": ["curl", "python3"] } } }
---

# Hugging Face Hub

Use this skill to verify released artifacts, not just paper claims.

## Common Use Cases

- Find the model card for a paper's released checkpoint
- Inspect dataset card metadata and licensing
- Check whether evaluation scripts, configs, or tags are present
- Compare repository naming and versioning against the paper

## Workflow

1. Resolve the exact model or dataset id.
2. Read the card, tags, and config metadata.
3. Capture license, task tags, languages, modalities, and model family.
4. Check for missing files, stale revisions, or unclear provenance.
5. Link the artifact back to the paper and code repository.

## Verification Rules

- Do not assume a Hub repo is official without evidence.
- Record revision / checkpoint names when relevant.
- Treat marketing text in model cards as claims that may still need paper-level verification.
