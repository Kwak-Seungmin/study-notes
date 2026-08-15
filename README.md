# Study Notes

Seminar material on game art, engines, and AI image generation. Each note was researched and written
from scratch for a talk, aiming to explain not just how something works but **why it was built that
way**.

## Notes

| Note | Topic |
|---|---|
| [AI Image Generation](notes/ai-image-generation.md) | Diffusion, GAN, VAE, Transformer — how generative models actually produce images |
| [Bevy Engine Fundamentals](notes/bevy-engine-basics.md) | Why an engine chooses ECS and Rust, and what it trades away |
| [Game UI](notes/game-ui.md) | UI categories, design principles, and the HUD |
| [The Grammar of Fun](notes/fun-grammar.md) | What makes a game fun, validated across five genres |
| [Game Art Styles and Pixel Art](notes/game-art-styles.md) | Eight styles, then pixel art in depth — history, rules, technique |

## What each one argues

**AI Image Generation** — A generative model does not draw; it learns a probability distribution and
samples from it. From there: how diffusion decomposes a hard generation problem into easy denoising
steps, why U-Net is a noise predictor rather than a compressor, and how cross-attention lets a prompt
steer every step.

**Bevy Engine Fundamentals** — An engine's real job is managing complexity. Bevy's premise is that
structure collapses as a game grows, so it separates roles with ECS and enforces that separation
with Rust. The friction is deliberate: it is not an engine for building fast, but for not building
wrong.

**Game UI** — The four categories (diegetic, meta, spatial, non-diegetic) classify *how* information
is drawn, not what it is — the same health value can land in any of them. Covers design principles,
platform constraints, and the HUD down to four ways of implementing a gauge.

**The Grammar of Fun** — Seven elements found in Super Mario Bros. are tested against a card
roguelike, an action RPG, an MMO, a mobile puzzle, and a narrative adventure, then collapsed into
three usable groups: exploration, immersion, achievement. Ends on why stating design intent is what
makes problems diagnosable.

**Game Art Styles and Pixel Art** — Eight styles and what problem each one solves, followed by pixel
art in depth: its history from 1970s constraint through the 2000s exodus to the current revival, and
the techniques — dithering, sub-pixel animation, selective outlines — that buy expression back from
a limited palette.
