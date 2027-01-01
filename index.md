---
layout: default
wide: true
title: Jay Cee Software
description: "Indie games and apps from a small team. Guild Ledger: run a fantasy adventurers' guild, one week at a time (free on Google Play, plays offline, no timers or energy). Hero After Hero: your hero dies, the world remembers, the next hero carries on (free in the browser and on Windows)."
image: /assets/brand/og-card-1200x630.png
---

<section class="hero">
  <div class="container hero__inner">
    <h1 class="hero__title">
      <img class="hero__wordmark" src="{{ '/assets/brand/wordmark.png' | relative_url }}" alt="Jay Cee Software" width="850" height="300">
    </h1>
    <p class="hero__tagline">Indie games and apps from a small team.</p>
    <p class="hero__summary">We make games you can play at your own pace, with saves that stay on your device and no accounts to sign up for. Two are playable now: Guild Ledger on Android, and Hero After Hero in the browser and on Windows.</p>
    <p class="actions">
      <a class="btn btn--primary" href="#games">See our games <span class="btn__arrow" aria-hidden="true">&rarr;</span></a>
      <a class="btn btn--ghost" href="#contact">Get in touch</a>
    </p>
  </div>
</section>

<section class="section" id="games" aria-labelledby="games-title">
  <div class="container">
    <div class="section__head">
      <span class="eyebrow">Games</span>
      <h2 id="games-title">Playable now</h2>
      <p>Both are free to play. Each game has its own page with a trailer, screenshots and plain answers to common questions.</p>
    </div>
    <div class="game-grid">
      <article class="game-card">
        <a class="game-card__media" href="{{ '/guild-ledger/' | relative_url }}" tabindex="-1" aria-hidden="true">
          <img src="{{ '/assets/guild-ledger/feature-1024x500.png' | relative_url }}" alt="" width="1024" height="500" loading="lazy">
        </a>
        <div class="game-card__body">
          <span class="pill pill--live">Out now · Android</span>
          <h3 class="game-card__title"><a href="{{ '/guild-ledger/' | relative_url }}">Guild Ledger</a></h3>
          <p class="game-card__line">Run a fantasy adventurers' guild, one week at a time.</p>
          <p class="game-card__desc">Hire heroes in the Tavern, pick the party, read the odds, lead the fight yourself, and climb to First Guild. Free on Google Play, plays offline, no timers or energy.</p>
          <ul class="chips" aria-label="Key facts">
            <li>Free, occasional ads</li>
            <li>No purchases</li>
            <li>Plays offline</li>
            <li>Portrait, one-handed</li>
            <li>8 languages</li>
          </ul>
          <p class="actions">
            <a class="btn btn--primary" href="https://play.google.com/store/apps/details?id=com.jayceesoftware.guildledger&referrer=utm_source%3Dwebsite%26utm_medium%3Dpage%26utm_campaign%3Dsite">Get it on Google Play</a>
            <a class="btn btn--ghost" href="{{ '/guild-ledger/' | relative_url }}">Game page <span class="btn__arrow" aria-hidden="true">&rarr;</span></a>
          </p>
        </div>
      </article>
      <article class="game-card">
        <a class="game-card__media game-card__media--cover" href="{{ '/hero-after-hero/' | relative_url }}" tabindex="-1" aria-hidden="true">
          <img src="{{ '/assets/hero-after-hero/overworld.jpg' | relative_url }}" alt="" width="960" height="540" loading="lazy">
        </a>
        <div class="game-card__body">
          <span class="pill">Free · Browser &amp; Windows</span>
          <h3 class="game-card__title"><a href="{{ '/hero-after-hero/' | relative_url }}">Hero After Hero</a></h3>
          <p class="game-card__line">Your hero dies, the world remembers, the next hero carries on.</p>
          <p class="game-card__desc">You play one person in a world that outlives them. Farm, build, trade or rule. When your hero dies in a fight or of old age, the world carries on and you take up someone else's life elsewhere. What the last hero built, cleared or left behind is still there. Hard, one autosave per world, no undo.</p>
          <ul class="chips" aria-label="Key facts">
            <li>Free, no ads</li>
            <li>No account</li>
            <li>Persistent procedural world</li>
            <li>One autosave, no undo</li>
            <li>English</li>
          </ul>
          <p class="actions">
            <a class="btn btn--primary" href="https://jaycee-software.itch.io/hero-after-hero">Play free on itch.io</a>
            <a class="btn btn--ghost" href="{{ '/hero-after-hero/' | relative_url }}">Game page <span class="btn__arrow" aria-hidden="true">&rarr;</span></a>
          </p>
        </div>
      </article>
    </div>
  </div>
</section>

<section class="section section--elevated" id="in-development" aria-labelledby="dev-title">
  <div class="container dev-note">
    <div>
      <span class="eyebrow">In development</span>
      <h2 id="dev-title">What we're making next</h2>
    </div>
    <div class="dev-note__body">
      <p>More single-player games, and a few small tools. The football game and the open-wheel racing game are in testing and have their own pages. The others will get one once they are ready to play. Until then, no dates.</p>
      <ul class="dev-list">
        <li><div><strong><a href="{{ '/directors-journey-football/' | relative_url }}">Director's Journey: Football</a></strong> <span>running a football club from the boardroom, with fictional clubs and players</span></div></li>
        <li><div><strong><a href="{{ '/podium-chasers/' | relative_url }}">Podium Chasers: Racing Manager</a></strong> <span>run an open-wheel racing team, from the factory to the pit wall, with fictional teams and drivers</span></div></li>
        <li><div><strong>1970s/80s wrestling territory</strong> <span>a roguelike card RPG</span></div></li>
        <li><div><strong>Raindrop physics game</strong> <span>bending springy leaves from the canopy to the stream</span></div></li>
        <li><div><strong>Small utility apps</strong> <span>offline-first, no accounts</span></div></li>
      </ul>
    </div>
  </div>
</section>

<section class="section" id="how-we-build" aria-labelledby="build-title">
  <div class="container">
    <div class="section__head">
      <span class="eyebrow">How we build</span>
      <h2 id="build-title">The defaults in everything we make</h2>
    </div>
    <div class="principles">
      <div class="principle">
        <span class="principle__num">01</span>
        <h3>Local saves</h3>
        <p>Your progress is stored on your device or in your browser. We don't upload, sync or back up your saves.</p>
      </div>
      <div class="principle">
        <span class="principle__num">02</span>
        <h3>No accounts</h3>
        <p>Nothing to sign up for or sign in to. We never ask for your name or email address to play.</p>
      </div>
      <div class="principle">
        <span class="principle__num">03</span>
        <h3>Your own pace</h3>
        <p>No timers and no energy bars. Play when you like, for as long as you like.</p>
      </div>
      <div class="principle">
        <span class="principle__num">04</span>
        <h3>Plain privacy</h3>
        <p>Where a title shows ads or sends anonymous data, our <a href="{{ '/privacy-policy' | relative_url }}">privacy policy</a> says exactly what, title by title.</p>
      </div>
    </div>
  </div>
</section>

<section class="section section--elevated" id="contact" aria-labelledby="contact-title">
  <div class="container">
    <div class="section__head">
      <span class="eyebrow">Channels &amp; contact</span>
      <h2 id="contact-title">Find us</h2>
      <p>Trailers, short clips and builds. Questions, bug reports and press: write to us.</p>
    </div>
    <ul class="channels">
      <li><a class="channel channel--mail" href="mailto:jayceesoftware.studio@gmail.com"><span class="channel__name">Email</span><span class="channel__handle">jayceesoftware.studio@gmail.com</span></a></li>
      <li><a class="channel" href="https://discord.gg/HjR2pK9PaK" rel="noopener"><span class="channel__name">Discord</span><span class="channel__handle">Jay Cee Software</span></a></li>
      <li><a class="channel" href="https://www.youtube.com/@jayceesoftware" rel="noopener"><span class="channel__name">YouTube</span><span class="channel__handle">@jayceesoftware</span></a></li>
      <li><a class="channel" href="https://jaycee-software.itch.io" rel="noopener"><span class="channel__name">itch.io</span><span class="channel__handle">jaycee-software</span></a></li>
      <li><a class="channel" href="https://github.com/JayceeSoftware" rel="noopener"><span class="channel__name">GitHub</span><span class="channel__handle">JayceeSoftware</span></a></li>
      <li><a class="channel" href="https://www.tiktok.com/@jay.cee.software" rel="noopener"><span class="channel__name">TikTok</span><span class="channel__handle">@jay.cee.software</span></a></li>
      <li><a class="channel" href="https://www.instagram.com/jay.cee.software/" rel="noopener"><span class="channel__name">Instagram</span><span class="channel__handle">@jay.cee.software</span></a></li>
      <li><a class="channel" href="https://www.reddit.com/user/Jaycee_Software" rel="noopener"><span class="channel__name">Reddit</span><span class="channel__handle">u/Jaycee_Software</span></a></li>
    </ul>
  </div>
</section>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Jay Cee Software",
  "url": "https://jayceesoftware.com/",
  "logo": "https://jayceesoftware.com/assets/brand/icon-512.png",
  "email": "jayceesoftware.studio@gmail.com",
  "description": "Indie games and apps from a small team.",
  "sameAs": [
    "https://discord.gg/HjR2pK9PaK",
    "https://www.youtube.com/@jayceesoftware",
    "https://jaycee-software.itch.io",
    "https://github.com/JayceeSoftware",
    "https://www.tiktok.com/@jay.cee.software",
    "https://www.instagram.com/jay.cee.software/",
    "https://www.reddit.com/user/Jaycee_Software"
  ]
}
</script>
