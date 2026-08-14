# MiniMax H3 Assets

Versioned reference media for MiniMax H3 video generation.

## Layout

```text
assets/
  images/     Identity, wardrobe, prop, environment, bridge, or keyframe images
  videos/     Motion, blocking, camera, timing, or edit-rhythm references
  audio/      Voice, music, beat, dialogue, or sound-effect references
manifests/    Reference roles and prompt-tag assignments
prompts/      Approved H3 prompts and shot notes
```

Put each generation group's roles in a manifest. Use `<Picture N>`, `<Video N>`, and
`<Audio N>` numbering independently, matching the order connected to the H3 workflow.
The cloud worker checks out a specific commit before staging assets to ComfyUI, so an
accepted render remains reproducible even after later uploads.

Do not commit API keys, passwords, Jupyter tokens, or provider credentials.
