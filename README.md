# Stoic Maxims for Omarchy

**Stoic Maxims** — seven native 4K (`3840×2160`) animated Omarchy wallpapers in a chiaroscuro antiquarian still-life style. Each scene carries a verified maxim from Marcus Aurelius, Seneca, or Epictetus, lit by oil lamp or candle across parchment, blackened bronze, papyrus, and wax. Five scenes are fire-etched line by line; two are chisel-carved with flying chips of bronze, stone, and gold. Every scene is a silent 6-second intro reveal at 24 fps.

▶ **[Watch all 7 animations live side by side](https://crueber.github.io/omarchy-stoic-maxims-theme/)** (click any scene for a native 4K lightbox — or open [`index.html`](index.html) locally)

![All 7 scenes of Stoic Maxims for Omarchy](screenshots/stoic-maxims.webp)

## Scenes

| Wallpaper | Maxim | Animation |
| --- | --- | --- |
| [1. Dyed by Thought](backgrounds/1-dyed-by-thought.webp)<br>Chiaroscuro Still Life · Seedream 5.5 | *“The soul becomes dyed with the color of its thoughts.”*<br>— Marcus Aurelius, *Meditations* 5.16 | [Intro (6s)](backgrounds/intros/1-dyed-by-thought.mp4) — A procedural flame front sweeps across the blank parchment in reading order, igniting each line of lettering into molten gold with licking flame tongues and rising embers before it cools to ink |
| [2. Right and True](backgrounds/2-right-and-true.webp)<br>Chiaroscuro Still Life · Nano Banana 3 | *“If it is not right, do not do it; if it is not true, do not say it.”*<br>— Marcus Aurelius, *Meditations* 12.17 | [Intro (6s)](backgrounds/intros/2-right-and-true.mp4) — A glinting chisel cuts the inscription into the blank blackened bronze tablet line by line; gold, bronze, and verdigris chips spray from the moving cut and fade away as the gilded grooves appear |
| [3. More in Imagination](backgrounds/3-more-in-imagination.webp)<br>Chiaroscuro Still Life · Seedream 5.5 | *“We suffer more often in imagination than in reality.”*<br>— Seneca, *Letters to Lucilius* 13.4 | [Intro (6s)](backgrounds/intros/3-more-in-imagination.mp4) — A wavering fire front traces Seneca’s letter into the blank parchment, each letter glowing molten beneath licking flame tongues and drifting embers as the rain-blue desk stays still |
| [4. An Act of Courage](backgrounds/4-act-of-courage.webp)<br>Chiaroscuro Still Life · Seedream 5.5 | *“Sometimes even to live is an act of courage.”*<br>— Seneca, *Letters to Lucilius* 78.2 | [Intro (6s)](backgrounds/intros/4-act-of-courage.mp4) — Fire sweeps the weathered scroll line by line, flaring over every letter as it is etched and trailing embers past the low candle before cooling to dark ink |
| [5. As Is a Tale](backgrounds/5-as-is-a-tale.webp)<br>Chiaroscuro Still Life · Nano Banana 3 | *“As is a tale, so is life: not how long it is, but how good it is, is what matters.”*<br>— Seneca, *Letters to Lucilius* 77.20 | [Intro (6s)](backgrounds/intros/5-as-is-a-tale.mp4) — Flames work across the right-hand codex page line by line while the left page stays blank and softly ruled, each newly etched word burning gold before settling |
| [6. No Great Thing Suddenly](backgrounds/6-no-great-thing-suddenly.webp)<br>Chiaroscuro Still Life · Seedream 5.5 | *“No great thing is created suddenly.”*<br>— Epictetus, *Discourses* 1.15.9 | [Intro (6s)](backgrounds/intros/6-no-great-thing-suddenly.mp4) — Flickering fire runs along the tilted lines of the blank papyrus, leaving glowing molten lettering, licking flame tongues, and rising sparks beside the figs and bronze bowl |
| [7. First Say to Yourself](backgrounds/7-first-say-to-yourself.webp)<br>Chiaroscuro Still Life · Nano Banana 3 | *“First say to yourself what you would be; and then do what you have to do.”*<br>— Epictetus, *Discourses* 3.23.1 | [Intro (6s)](backgrounds/intros/7-first-say-to-yourself.mp4) — A bright cut glides across the angled black tablet line by line, throwing charcoal-stone flakes and golden flecks from the advancing groove; the chips vanish as each gold letter appears |

Each animation also has a lightweight `640×360` web preview in [`screenshots/web/`](screenshots/web/).

## Desktop Preview

![Stoic Maxims desktop preview](preview.png)

*A real Omarchy desktop running Stoic Maxims — the **As Is a Tale** wallpaper (Seneca, Letters to Lucilius 77.20), the live 4K showcase open in Chromium, and the palette open in Neovim.*

## Use the theme

Install directly with Omarchy:

```sh
omarchy theme install https://github.com/crueber/omarchy-stoic-maxims-theme
omarchy theme set "Stoic Maxims"
```

Or from a local clone:

```sh
git clone https://github.com/crueber/omarchy-stoic-maxims-theme
cd omarchy-stoic-maxims-theme
ln -sT "$PWD" ~/.config/omarchy/themes/stoic-maxims
omarchy theme set "Stoic Maxims"
```

Cycle between the 7 animated scenes anytime with `Super + Ctrl + Space` or `omarchy theme bg next`. If intros are disabled on your system, enable them with `omarchy theme bg intro enable`.

## Palette

The [color palette](colors.toml) pairs a near-black umber background (`#0d0a08`, luminance `0.0032`) with warm parchment ivory foreground (`#f1e6d4`, **15.99:1 AAA** contrast) and a burnt-umber selection (`#3a2418`, **11.77:1 AAA**). The lamp-gold accent (`#e8a54b`) reads at **9.32:1**, with muted ink (`#b8a894`, 8.52:1) and accents drawn from ember red (`#e25d4f`, 5.56:1), tallow yellow (`#f2c76e`, 12.38:1), flame orange (`#e89245`, 8.11:1), verdigris green (`#7fc79a`, 9.90:1), rain cyan (`#6fc8c2`, 10.07:1), dusk blue (`#7ea6cf`, 7.75:1), plum magenta (`#c184c8`, 6.96:1), and bronze brown (`#b78a5d`, 6.40:1). The 45° gold-to-ember active Hyprland border (`rgba(e8a54bff) rgba(e25d4fff) 45deg`) and burnt-umber inactive border (`rgba(3a2418cc)`) tie the desktop to the artwork.

## Note & License

Original AI-assisted artwork was generated with Nano Banana 3 (Google) and Seedream 5.5 (ByteDance) through OpenRouter; pixel-locked blank plates were edited with Muse Image 2. The 4K intros were animated locally with a procedural Python renderer (fire-etched scenes 1, 3, 4, 5, and 6; chisel-carved scenes 2 and 7). Maxims and citations were verified against the *Meditations*, *Letters to Lucilius*, and *Discourses*. Theme configuration, documentation, artwork, and showcase code are released under the [MIT License](LICENSE).
