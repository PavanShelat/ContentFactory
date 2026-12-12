# ContentFactory

For a content brief, follow [the production workflow](workflow.md). Read its stage-specific references from [rules/index.md](rules/index.md) before producing content. This is an on-demand creative pipeline, not an autonomous publishing bot.

- Honor the supplied brief and voice; default to English and a 4:5 single post. Use the smallest suitable toolset.
- Every post needs an honest hook and meaningful ending. Choose the middle flexibly. Research factual claims, name relevant real AI products, and use topic-specific graphics for informative visuals.
- Use native image generation if available; otherwise use an authorized supplied image or original code graphics. Verify the actual source file before editing. Inspect actual output, not just the source code.
- For every production brief, automatically create the repository-root `Posts/` directory if it does not exist, even if the user skipped initial setup. Create one unique, filesystem-safe `Posts/<Post Title>/` folder for the concept and save all final exports, caption, metadata and editable source there without requiring a separate save request. Verify the files actually exist before reporting delivery. Keep original assets intact and never overwrite an unrelated post.
- No external paid APIs, automatic publishing, telemetry, cloud rendering, or unapproved dependency installation. Do not expose credentials. Follow the safety restrictions in the workflow.
- Private local visual references and assets may be placed in `Reference/` and `Assets/`. Never commit their contents or generated `Posts/`.
- Read [README.md](README.md) for setup and [rules/integrations.md](rules/integrations.md) for optional agent skills; the workflow does not require those plugins or a Space.
