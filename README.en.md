<p align="center">
  <img src="assets/easygif-hero-handdrawn.png" alt="EasyGIF" width="920">
</p>

<p align="center">
  <a href="SKILL.md"><img alt="SKILL: EasyGIF" src="https://img.shields.io/badge/SKILL-EasyGIF-7B4CC2?style=for-the-badge&labelColor=555555"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/LICENSE-MIT-FF6699?style=for-the-badge&labelColor=555555"></a>
</p>

<div align="center">

# EasyGIF

[简体中文](./README.md) · **English**

**Create animated GIFs from a still image or a text prompt in Codex.** Describe the movement, the parts that should stay still and how the last frame should connect to the first.

[Quick start](#quick-start) · [Animate a photo](#animate-a-photo) · [WeChat delivery](#wechat-delivery) · [Skill instructions](SKILL.md)

</div>

<p align="center">
  <img src="gallery/cat-yawn-handdrawn.gif" alt="A hand-drawn cat yawning" width="240">
</p>

[Download the cat GIF](gallery/cat-yawn-handdrawn.gif)

## Quick start

Clone the repository into the Codex skills directory and restart Codex.

```bash
git clone https://github.com/Rimagination/easygif.git ~/.codex/skills/easygif
```

The basic workflow requires Python and Pillow. Video workflows also need FFmpeg.

### Start without a reference image

```text
Make a hand-drawn GIF of a cat yawning.
```

EasyGIF chooses a reference, plans the timing and exports the animation. Check how the cat returns to the starting pose at the loop boundary.

## Animate a photo

Attach a reference photo of a wombat and describe what should change.

```text
Make a WeChat GIF of this wombat scratching its rump, then looking at the camera.
Keep the same animal, framing and background. Animate the eyes, grass and body subtly.
```

<p align="center">
  <img src="gallery/wombat-scratch-look-wechat.gif" alt="Wombat scratching and looking at the camera" width="240">
</p>

EasyGIF uses the reference to keep the subject, camera position and background consistent, then compresses the GIF.

## More examples

### Sweep a light across a city

Keep the composition fixed as a soft beam moves slowly across the city.

<p align="center">
  <img src="gallery/cinematic-light-sweep.gif" alt="A beam of light sweeping across a city" width="480">
</p>

### Animate only part of the image

Attach a photo of a mug and try this prompt.

```text
Animate only the steam above the mug. Keep the cup and background still,
loop the motion smoothly and report the final file size.
```

## WeChat delivery

```text
Package these GIFs as WeChat stickers. Check dimensions, file size, looping and thumbnails.
```

For a submission to the WeChat Open Platform, ask for a cover, icon and banner as well.

## License

[MIT License](LICENSE).

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Feasygif&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Feasygif&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Feasygif&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/easygif">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Feasygif&type=date&legend=top-left)
