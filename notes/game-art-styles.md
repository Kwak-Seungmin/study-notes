# Game Art Styles and Pixel Art

> **Topic** — Eight game art styles, then pixel art in depth: history, rules, and technique
> **Core idea** — Pixel art was born from constraint and survived as a deliberate aesthetic choice

---

## Contents

1. Eight art styles
2. What pixel art is
3. History, 1970s to today
4. Rules and techniques
5. Takeaways

---

## 1. Eight art styles

### 01 · Cel shading

Simplifies shading into steps and uses **defined outlines** — also called toon or cartoon rendering.
It prioritizes **character and emotion over physically correct lighting**, so expression, silhouette,
and color contrast read clearly.

Within cel shading, outline weight, the number of shading steps, and how shadow color is handled
produce completely different results. *Seven Deadly Sins*, *Hi-Fi Rush*.

### 02 · Low poly

A **simplified 3D style with few polygons**. The polygon budget dictates form, color, and
silhouette, and the deliberate simplification produces an **abstract kind of beauty**. Like pixel
art, simple forms leave room for the player's imagination.

Relatively cheap to produce and friendly to optimization, which is why independent developers favor
it. *Of Life and Land*, *Monument Valley 3*.

### 03 · Realism

Depicts reality directly or renders close to it, maximizing immersion through film-like fidelity.
Rather than leaving things to the imagination, it has to **convince the player through the art
itself**. Production cost is high and finish quality matters more than anywhere else — the sense
that this is happening in our world underpins every other pleasure the game offers. *Call of Duty*,
*GTA V*.

### 04 · Hand-drawn

Preserves the feel of drawing by hand, deliberately keeping the **texture and wobble of analog
tools** — pencil, pen, watercolor, crayon. It values **warmth over precision and character over
accuracy**; lines differ slightly from frame to frame, which puts the human hand in the foreground.

It pairs naturally with abstract themes — fable, dream, memory, emotion. *Old Man's Journey*,
*Gris*.

### 05 · Vector art

**Crisp, simple lines and shapes**, resolution-independent and never degraded by scaling. Its
defining quality is **clarity and consistency**. The style evolves by continually removing what
isn't needed, favoring legible character and function over emotion. Information reads fast.
*Alto's Odyssey*, *The Greater*.

### 06 · Isometric

A **tilted viewpoint** at a fixed angle — neither top-down nor side-on. Its strength is **showing
spatial structure at a glance**: the relationships between buildings, terrain, and objects stay
legible, and the player feels they are surveying the world. Stronger for comprehension and overview
than for realistic immersion. *Hades 2*, *The Stone of Madness*.

### 07 · Voxel

Volume plus pixel — pixels extended into 3D, where a cube is the smallest unit. Structurally simple
but **exceptionally well matched to destruction, combination, and construction systems**. Structure
reads before detail, and **play** matters more than realism. Like building with LEGO. *De Exit*,
*Crossy Road*.

### 08 · Pixel art

Digital art where **every pixel is placed with intent**. Enlarging a high-resolution image does not
make pixel art; each pixel has to carry weight.

The classic demonstration is a first-generation Pokémon sprite: **recolor a single pixel and the
creature looks like it lost a tooth; delete one and it looks like it's crying.** Born from
constraint, it continues as a deliberate aesthetic choice long after the constraints disappeared.
*Pokémon*, *Celeste*.

---

## 2. What pixel art is

Digital art built only from pixels, where **the position of each pixel is deliberately controlled**.
Changing a handful of pixels changes the image substantially — that sensitivity is what separates it
from other digital images.

**Few colors.** A small total palette is the common trait. The medium imitates older video game
graphics that could only output limited colors; some work uses just two (1-bit).

**The boundary is subjective.** As resolution rises, individual pixels become harder to distinguish
and careful placement matters less. Exactly where something stops being pixel art is a matter of
opinion.

It shares ancestry with constrained traditional crafts — **mosaic, cross-stitch, fuse beads**.
Related terms include *dot art* and *pixel pushing* (particularly in Japan) and *spriting*, from
producing sprites for games.

---

## 3. History

### Origins

Composing pictures from small units of color predates computers entirely — **cross-stitch, mosaic,
and bead craft** build images exactly the way digital pixels do, and can be read as pixel art's
non-digital predecessors.

| Year | Event |
|---|---|
| 1937 | Monochrome light-bulb matrix billboards in New York City |
| 1972 | SuperPaint at Xerox PARC (Richard Shoup) |
| 1978–80 | *Space Invaders* and *Pac-Man* — the arcade golden age |
| 1982 | Goldberg and Flegal publish the term "pixel art" |
| 1983–85 | NES and Master System bring it into full 8-bit production |

### 1970s — constraint forced abstraction

Severe graphical limits kept early pixel art **abstract**. Low resolution meant designers had to
place individual pixels deliberately just to produce **recognizable symbols, characters, and items**.
Avatars were simple and function-driven — ships, cars, tanks — while enemies, terrain, and power-ups
were signs or simplified shapes.

Simplicity was also commercially correct. Abstraction, as in *Pong* (1972), delivered **legibility
and success** more reliably than attempting greater detail.

It was not yet considered art. No tradition existed for reading deliberate pixel placement as an
aesthetic distinct from other digital painting, so the era's work was not a recognized medium.

### 1980s — from programmers to artists

Early games were made largely by **programmers**. As market pressure for realistic graphics grew and
hand-authored assets and 3D polygons became viable, pixel art was paradoxically freed to develop as
**an independent art form**.

Studios formed around it — **Sierra** (Roberta Williams' *Mystery House*, the *King's Quest* series)
and **Lucasfilm** (*Maniac Mansion*, *Zak McKracken*, *Indiana Jones*). One artist of the period
recalled that pixels were **an unavoidable nuisance rather than an aesthetic choice, and that the job
of pixel artist did not exist.**

Cheaper computers brought tools — **Deluxe Paint (1985), DEGAS Elite (1986)** — that would inspire
later generations. In the late 1980s the European **demoscene** rose, producing pixel art on C64,
ZX Spectrum, and Atari ST and circulating it on floppy disk and by mail.

### 1990s — color depth explodes, 2D competes with 3D

Standards jumped rapidly past the 4-bit fixed 16-color palette: **Mega Drive 512 colors, Amiga ECS
4,096, Super Nintendo 32,768, VGA 16.7 million.** Hand-authored 2D games began competing seriously
with 3D and pre-rendered production.

Defining works — *Flashback*, *The Secret of Monkey Island*, *The Chaos Engine*, *Street Fighter
III*, *Super Mario World*, *The Legend of Zelda: A Link to the Past* — shaped decades of pixel art
aesthetics afterward.

The demoscene hit its golden age, competing in contests over realistic rendering through
antialiasing, and internet access spread the form quickly. In the late 1990s a **"pixel doll"**
culture for avatars took hold, particularly among young women.

#### Palettes and color limits — how the SNES stored Mario

Recording a **hex value per pixel** costs 24 bits per pixel, far too much for the console's memory.
Instead, **pixels sharing a color share an index**. Mario uses only 13 colors, so **4 bits per pixel**
suffices.

**Palette swapping** follows from this. The SNES stored graphics as at most 16 indices and kept the
palette separately, so **swapping only the palette** produced different graphics from the same
sprite. Limiting how many sprites and palettes could appear at once **reduced RAM usage** — which is
why SNES-era games tend to share a family resemblance in color.

### 2000s — abandoned by industry, given an identity

Console and PC games largely **dropped pixel art** in favor of 3D, and professional artists left the
field. That exodus is exactly what established pixel art as **a medium of independent artists rather
than of the games industry.** Exceptions persisted — *Habbo Hotel* (isometric), *Advance Wars* (GBA).

Communities defined what it was. **Pixelation** and **Pixel Joint** connected artists worldwide and
established identity through critique, tutorials, and competition. The claim that **a restricted
palette of 8 or 16 colors is the essence of pixel art** took hold — a "gentleman's 8-color club"
even appeared, and tools involving blur or transparent layers were excluded from galleries as *not
pixel art*. The pixel doll community peaked in the same period.

### 2010s — the retro return

Pixel art erupted back through the indie scene: *Sword & Sworcery* (2011), *Terraria* (2011), *Fez*
(2012), *Papers, Please* (2013), *Shovel Knight* (2014), *Undertale* (2015), *Owlboy* (2016),
*Stardew Valley* (2016), *Celeste* (2018), *Octopath Traveler* (2018).

Many combined low-resolution assets with **high-resolution UI, filters, and effects that are not
pixel art at all.** Social media carried it further — new communities formed on Reddit, DeviantArt,
Instagram, and Twitter, outside the older Pixel Joint and Pixelation circles.

It reached mainstream culture and museums. A pixel art version of *The Simpsons* opening drew
international attention, the street artist **Invader** left pixel mosaics across cities worldwide,
and the Smithsonian's **"The Art of Video Games"** exhibition (2012) drew roughly **700,000
visitors.**

### 2020s — still here

Predictions that the retro wave would pass proved wrong. The **COVID-19 pandemic** sent more time
toward games and hobbies, and **NFTs** arrived as a new variable — bringing disputes and plagiarism
problems along with attention. Community activity shifted largely to Discord.

The output continues: *Eastward* (2021), *Loop Hero* (2021), *Vampire Survivors* (2022), *Dave the
Diver* (2023), *Balatro* (2024). Thirty years past the SNES, the wave runs on nostalgia and
publisher freedom, and now carries contemporary subject matter such as ecology and queer characters.
With the technical constraints long gone, pixel art survives as **an intentional aesthetic choice.**

---

## 4. Rules and techniques

The two defining constraints are **resolution** and **color palette** — a Commodore 64 offered 16
colors, a Game Boy 4. Techniques developed specifically to work within them.

Pixel art behaves like **2D sculpture**: lay down a base, then carve and add pixel by pixel.

Standard tools are Aseprite, GraphicsGale, Pro Motion, and GrafX2. The four essentials are pencil,
eyedropper, eraser, and bucket. **Automatic tools such as blur and smudge are avoided**, because
their results cannot be predicted at this scale.

### Line art — jaggies and double pixels

Drawing lines carelessly produces **double pixels**, where the line thickens and clumps, and
**jaggies**, where an inconsistent slope makes the edge look lumpy. Both are defects to remove.

- **Straight lines** keep a constant slope — repeat steps of the same pixel length.
- **Curves** increase or decrease their step length **gradually**.

### Dithering — two colors making a third

To produce a gradient, **interleave two colors in a regular pattern.** From a distance the eye reads
a third color that isn't there, so shading gets richer **without adding to the color count.**

Simply restricting colors leaves banding — flat regions cutting hard into one another. Adding
dithering to the same restricted palette produces far smoother tonal range, which is how older games
achieved elaborate-looking graphics under tight limits.

### Sub-pixel animation — move color, not pixels

At low resolution, **shifting even one pixel reads as too large a movement.** Instead of relocating
pixels, artists **change only their colors**, which reads as motion at a smaller scale than the grid
allows. *Metal Slug* used this heavily to make animation convincing at small sizes.

### Selective outlines

Outlines are not uniformly black. Color is **chosen according to lighting** — lighter on the lit
side, darker in shadow — so the outline itself carries shading. In places the outline is dropped
entirely.

Isolating the outline from a Pokémon sprite shows this clearly: not a flat black contour but a line
whose value shifts with the direction of light, which is what gives a small sprite its sense of
volume.

---

## Takeaways

1. **Style is a language.** Knowing styles lets you explain an instinct, combine deliberately, and
   persuade other people.
2. Each of the eight styles solves a different problem — legibility, cost, immersion, warmth,
   overview, construction.
3. **Pixel art was born from hardware limits**, and the rules that grew inside those limits became
   its aesthetic.
4. Its core techniques — clean line slopes, dithering, sub-pixel animation, selective outlines —
   all exist to buy expression back from constraint.
5. The constraints are gone and the style remains, which means it is now **chosen**, not imposed.
