---
layout: default
title: Hero After Hero - the world outlives its heroes
description: "Hero After Hero is a 2D pixel-art medieval sandbox RPG in a persistent world that outlives its heroes. Free playtest on itch.io in the browser and on Windows."
permalink: /hero-after-hero/
image: /assets/hero-after-hero/og.png
---

<style>
.hah-video-wrap { position: relative; aspect-ratio: 16 / 9; margin: 1em 0; background: #000; border-radius: 6px; overflow: hidden; }
.hah-video-wrap video,
.hah-video-wrap iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; display: block; image-rendering: pixelated; }
.hah-play { display: inline-block; padding: 0.65em 1.2em; margin: 0.5em 0 1em; background: #2675c9; color: #fff; border-radius: 6px; text-decoration: none; font-weight: bold; }
.hah-play:hover, .hah-play:focus { background: #1a5da3; color: #fff; }
.hah-shots { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1em; margin: 1em 0; }
.hah-shots figure { margin: 0; }
.hah-shots img { width: 100%; height: auto; display: block; border-radius: 6px; image-rendering: pixelated; }
.hah-shots figcaption { font-size: 0.9em; margin-top: 0.4em; }
</style>

# Hero After Hero

The world outlives its heroes.

<!-- Swap this video element for a YouTube iframe once the trailer is uploaded. -->
<div class="hah-video-wrap">
  <video controls muted playsinline preload="metadata" poster="{{ '/assets/hero-after-hero/poster.png' | relative_url }}">
    <source src="{{ '/assets/hero-after-hero/two-lives.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/hero-after-hero/two-lives.mp4' | relative_url }}">Watch the Hero After Hero clip (MP4)</a>
  </video>
</div>

Hero After Hero is a 2D pixel-art medieval sandbox RPG in a persistent world that outlives its heroes. You play one person at a time: farmer, builder, merchant, adventurer, mayor or ruler. When they die, in a fight or of old age, the world carries on and you take up someone else's life elsewhere in it, chosen from a few candidate starts. What the last hero built, cleared or left behind is still there.

<p><a class="hah-play" href="https://jaycee-software.itch.io/hero-after-hero">Play the free playtest on itch.io</a></p>

## How it plays

- **One person at a time.** Live as a farmer, builder, merchant, adventurer, mayor or ruler in a persistent medieval world.
- **The world carries on after death.** When your hero dies in a fight or of old age, you choose a new life from a few candidate starts elsewhere in the same world.
- **Your work remains.** What the last hero built, cleared or left behind is still there for the next hero.
- **Hard stakes and turn-based fights.** Fights are turn-based, and the game is hard, with one autosave per world and no undo.
- **In development on itch.io.** Free playtest in the browser and as a Windows download, in English, played with keyboard and mouse.

## Screenshots

<div class="hah-shots">
  <figure>
    <img src="{{ '/assets/hero-after-hero/two_lives_2_after_work.png' | relative_url }}" alt="Pixel-art spring map showing Edda Wade in Ashdale, a small town of red roofs ringed by a grey stone wall." width="640" height="360" loading="lazy">
    <figcaption>Edda Wade stands in Ashdale, ringed by stone walls.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/hero-after-hero/two_lives_3_succession.png' | relative_url }}" alt="Next-hero choice screen under a dusk skyline: an heir in Ashdale, a farmhand and a squire." width="640" height="360" loading="lazy">
    <figcaption>"Edda Wade built walls in Ashdale." Her daughter is one of three next heroes.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/hero-after-hero/journal.png' | relative_url }}" alt="Pixel-art winter map showing Rossfell castle, a nearby patrol, a vermin encampment, a logging camp, a ruin, and status bars." width="640" height="360" loading="lazy">
    <figcaption>Aldric stands in snowy Rossfell near a patrol, a logging camp, a ruin and a road.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/hero-after-hero/party_battle.png' | relative_url }}" alt="Pixel-art snow battle stage with three armed heroes facing three goblins, a turn-order bar above, and party health, vigour, and mana below." width="640" height="360" loading="lazy">
    <figcaption>Three armed heroes face three goblins in a turn-based fight on snow.</figcaption>
  </figure>
</div>

## Questions people ask

### Is it free?

Yes. Hero After Hero is in development and available now as a free playtest on itch.io.

### Which platforms?

You can play in the browser or download the Windows version from the [Hero After Hero itch.io page](https://jaycee-software.itch.io/hero-after-hero). It is in English and played with keyboard and mouse.

### Does it save?

Yes. There is one autosave per world, with no undo.

### Does the playtest collect data?

This playtest shares data by default. In Settings, turn off **Share playtest data** to stop sharing and delete unsent events and the random ID on this device. Starting the game sends a launch event before you reach Settings.

We use random install and session IDs to count return visits. We record the build, platform, event times, play time, error count and first milestones. These include starting a world and hero, taking work, getting paid (a range), buying food, arriving, starting a fight, winning or losing, dying (a broad cause) and choosing a successor. We delete raw events after analysing the first-life playtest. These events contain no names, saves, messages, images, audio or error text. Feedback you choose to submit is separate.

### Is there a mobile version?

No. There is no mobile release planned.

Play the free playtest in the browser or on Windows at [jaycee-software.itch.io/hero-after-hero](https://jaycee-software.itch.io/hero-after-hero).

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": ["VideoGame", "SoftwareApplication"],
  "name": "Hero After Hero",
  "description": "A 2D pixel-art medieval sandbox RPG in a persistent world that outlives its heroes. Play one person at a time; when they die, the world carries on and you take up someone else's life elsewhere in it. Free playtest on itch.io in the browser and on Windows.",
  "operatingSystem": "Windows, Web browser",
  "applicationCategory": "GameApplication",
  "gamePlatform": ["PC", "Web browser"],
  "offers": {
    "@type": "Offer",
    "price": 0,
    "priceCurrency": "USD"
  },
  "url": "https://jayceesoftware.com/hero-after-hero/",
  "image": "https://jayceesoftware.com/assets/hero-after-hero/og.png",
  "author": {
    "@type": "Organization",
    "name": "Jay Cee Software",
    "url": "https://jayceesoftware.com"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Jay Cee Software",
    "url": "https://jayceesoftware.com"
  },
  "sameAs": [
    "https://jaycee-software.itch.io/hero-after-hero"
  ],
  "inLanguage": "en"
}
</script>
