# E-DRUM FORGE — Roadmap

**Status:** Active development. E-DRUM FORGE is a work in progress: features, UI and file formats may change as development continues. The items below are planned improvements, not commitments or dates.

## Planned

### Localization
- Add an English localization of the application interface and the built-in guide.
- Keep the existing Russian interface available alongside the English version.

### Note editor and highway improvements
- Improve selection workflows and clipboard operations (copy, cut, paste) to make note editing faster and more precise.
- Refine the editing experience on the highway for notes, sections and other chart events.

### Song section management
- Add functionality for splitting a song into named sections — Intro, Verse 1, Chorus, Verse 2, Instrumental, Bridge, Outro, etc.
- Provide convenient tools for creating, renaming and adjusting sections within a project.

### Automatic difficulty generation — refinement
- Continue tuning the generator against a larger and more varied set of songs to improve accuracy and musicality across styles and tempos.

## Completed

### Automatic difficulty generation
- Completed on 24.12.2026.
- Generate Hard, Medium and Easy drum difficulties from the reference Expert chart as an additive cascade (Easy ⊆ Medium ⊆ Hard ⊆ Expert), selecting only existing Expert notes — never synthesizing new ones.
