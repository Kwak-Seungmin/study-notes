# AI Image Generation

> **Topic** — How generative models produce images: Diffusion, GAN, VAE, Transformer
> **Core idea** — Learn a probability distribution over data, then sample from it

---

## Contents

1. What image generation actually is
2. Four generative approaches
3. How diffusion works
4. Inside the model
5. How text conditions the image
6. The full pipeline
7. Writing effective prompts
8. Takeaways

---

## 1. What image generation actually is

A generative model does not draw. It learns the probability distribution of its training data and
draws samples from that distribution.

| Common assumption | What actually happens |
|---|---|
| Text is turned into an image | A probability distribution over data is learned |
| Training images are blended together | A sample is drawn from that distribution |
| The model paints a picture | The most probable image under the given conditions is sampled |

---

## 2. Four generative approaches

**GAN — adversarial**
A generator and a discriminator compete. Fast, produces sharp images, but training is unstable and
prone to mode collapse. Now used mainly in a supporting role.

**VAE — compression**
Encodes an image into a latent representation and decodes it back. Stable and easy to reason about,
but blurry on its own. Today it survives as the encoder/decoder around diffusion models.

**Diffusion — restoration** *(current standard)*
Starts from noise and progressively restores an image. High quality with strong text control; the
cost is speed, since it takes many steps.

**Transformer — sequential**
Treats the image as a sequence of tokens. Aligns naturally with text but is computationally heavy.
Now commonly fused with diffusion as DiT.

---

## 3. How diffusion works

The model learns to reverse a destruction process it was given.

**Forward — a designed corruption**
```
original image → slight noise → more noise → heavy noise → pure noise
```

**Reverse — what the model learns**
```
pure noise → heavy noise → more noise → slight noise → image
```

Why this works so well:

| Reason | Explanation |
|---|---|
| Hard problem into easy problems | Generation is decomposed into "remove a little noise" |
| Many small corrections | Building up gradually is far more stable than one shot |
| The forward process is a known formula | We define corruption, so the model only has to learn the inverse |
| Text conditioning fits naturally | Every step can be conditioned on the prompt |

---

## 4. Inside the model

### U-Net — the noise predictor

```
latent with noise (64×64×4)
    → encoder blocks   feature extraction, resolution down
    → bottleneck
    → decoder blocks   resolution back up
    → predicted noise (64×64×4, same size as input)
```

U-Net is **not a compression network**. Input and output are the same size; its job is to predict
where the noise is and how much of it there is. Skip connections carry encoder features across to
the decoder so that global structure and fine detail are both available when predicting.

> The hourglass shape invites confusion with a VAE, but a VAE genuinely compresses 512×512 down to
> 64×64, while U-Net operates entirely inside latent space at a fixed size.

### Latent space

```
image (512 × 512 × 3)
     ↓ VAE encoder
latent (64 × 64 × 4)
     ↓
diffusion runs here
```

The compression ratio is often quoted as roughly 10×, which drops the channel count:

- image: 512 × 512 × 3 = **786,432** values
- latent: 64 × 64 × **4** = **16,384** values
- actual ratio: 786,432 / 16,384 ≈ **48×**

### DiT — Diffusion Transformer

Replaces U-Net with a transformer backbone. This is where recent models have converged.

---

## 5. How text conditions the image

```
prompt ("red hat cat")
    → embedding (CLIP / T5)
    → cross-attention
    → U-Net denoising
    → image
```

**Cross-attention** is the mechanism that ties the two together. Each spatial position in the image
attends to the prompt tokens and decides what to become — *red* lands on color, *hat* on the region
above the head, *cat* on facial structure. Because this repeats at every denoising step, the image
converges toward the prompt gradually rather than all at once.

---

## 6. The full pipeline

```
1. prompt              "red hat cat gentleman"
2. text embedding      CLIP / T5 → vectors
3. latent noise        random init (64×64×4)
4. denoising loop      U-Net + cross-attention, N steps
5. decode              VAE decoder → 512×512
6. output              image conditioned on the prompt
```

| Parameter | Effect |
|---|---|
| Guidance scale | How strictly the prompt is followed — higher is more literal, lower more free |
| Steps | More steps add detail at the cost of time |

---

## 7. Writing effective prompts

A prompt works better as a specification than as a description.

**Structure** — `[subject] + [style] + [detail] + [quality]`

**Be specific.** This matters most.
```
weak     character
better   realistic male knight, red armor, medieval, cinematic lighting
```

**Put what matters first.** Earlier tokens carry more weight.
```
weak     ...cinematic lighting, red hat
better   red hat, female warrior, cinematic lighting...
```

**Cut filler.** The model is matching probability, not reading emphasis.
```
weak     very very nice beautiful amazing...
better   only the words that constrain the result
```

**Name the style explicitly.** `realistic` / `anime` / `cinematic` / `concept art` / `game asset`

---

## Takeaways

1. Images are **sampled from a learned distribution**, not assembled from training data.
2. Diffusion works by **learning to reverse a corruption it was handed** — hard generation broken
   into easy denoising.
3. The work happens **in latent space**, with U-Net or a transformer predicting noise step by step.
4. Text enters through **embedding and cross-attention**, applied at every step.
5. Recent models converge on **diffusion plus transformer (DiT)**.
