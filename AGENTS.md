# Victoria 3 mod development

- Follow [Writing in Victoria 3’s voice](design/writing.md) for player-facing text. Read comparable vanilla scripts and localization first. Gameplay comes first: put the situation and stakes in `desc`, literary detail in the separate `flavor` field, and the country’s responses in the options. Check each variant against the script.
- Do not launch, run, or test the installed Victoria 3 game or Paradox Launcher. This includes direct executable calls, headless or debug runs, console commands, Steam launch commands, and isolated test profiles.
- Validate changes statically. Read installed vanilla scripts and data as references, use standalone checks that do not invoke the game, and leave in-game testing to the user.
- For every immediate player-facing effect, prefer Victoria 3’s native mechanics and generated effect tooltips. Expose the actual effect, or use `show_as_tooltip` with the same scripted effect when timing or scope requires it. Hide bookkeeping only. Reserve custom text for information the engine cannot show, such as delayed conditions or dynamic outcomes; do not duplicate native effect values in localization.
