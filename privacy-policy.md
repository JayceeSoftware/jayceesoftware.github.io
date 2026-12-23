---
layout: default
title: Privacy Policy
description: "How Jay Cee Software's games and apps handle information across Android, Windows and the web: no accounts, saves stay on your device, and exact disclosures per title."
---

# Privacy Policy — Jay Cee Software

_Last updated: 24 December 2026_

Jay Cee Software publishes indie games and apps across Android, Windows and the web. This policy covers all of them. The first part states the defaults every title follows; the second part says, title by title, exactly what each one does with information about you, including any network access, telemetry or permissions. If a game or app is not listed below, it is not ours.

## The defaults every title follows

- **No accounts.** Our games and apps do not ask you to sign up or sign in, and do not ask for your name, email address or any other personal information.
- **Your saves stay on your device.** Anything a game or app saves (progress, settings) is stored locally on your device or in your browser's local storage. We do not upload, synchronise or back up your saves, and uninstalling the app or clearing browser storage deletes them. The one exception is a feedback report you choose to send, where a title's section below says the report includes your save.
- **No permissions we don't need.** By default, our games and apps do not request contacts, location, camera, microphone or file access. If a specific title needs network access, telemetry or a device permission, its section below says exactly why.
- **No selling of data.** We do not sell or rent information about you, and we do not collect anything beyond what each title's section states.
- **Third parties, named.** Where a title includes third-party software or services that handle data (for example an advertising network), its section names the party, lists what it may collect and links to that party's own policy.

## Games and apps covered

### Guild Ledger (free edition, with ads — Android)

Guild Ledger is a single-player guild-management game. Saved games and settings (difficulty, text size, sound) stay on your device as described above.

The free edition shows a full-screen advertisement now and then between game weeks. Ads are served by **Google AdMob**, a service of Google LLC. To serve and measure ads, the AdMob SDK may collect:

- your device's **advertising ID** (which you can reset or delete in your Android settings);
- **device information** such as model, operating system version, language and screen size;
- your **approximate location**, inferred from your IP address;
- **ad interaction data**: which ads were shown, viewed or tapped;
- **diagnostic information** about the ads SDK itself, such as whether an ad loaded or failed.

This information is sent to Google and used for advertising, including — where you have consented — personalised advertising, for analytics and measurement, and for fraud prevention and security. Google's own policy describes it in full: [policies.google.com/technologies/ads](https://policies.google.com/technologies/ads). The free edition therefore needs network access. Apart from the optional analytics described below, the game itself makes no other connection.

**Consent.** If you are in the European Economic Area, the United Kingdom, Switzerland or a US state with an applicable privacy law, the game asks for your choices the first time it runs, using Google's consent framework, and shows only non-personalised ads unless you consent to more. You can review or change those choices at any time under **Settings → Ads → Ad privacy options** in the game.

**Optional analytics (only if you say yes).** The free edition can send usage statistics to **Google Analytics for Firebase**, a service of Google LLC, so we can see how many players return and where they stop playing. It is off until you say yes. Newer versions ask you once, after a week in the game that went well; in any version that has it, you can change your mind with the **Analytics** switch under **Settings**. The game plays the same either way, and this is a separate choice from the ad consent above. Switching it off stops collection straight away and clears the ID and any statistics still waiting on your device. When it is on, Firebase may collect:

- a random **app instance ID** created for this installation (not your advertising ID, which the game tells Firebase not to collect, and not linked to any account);
- **sessions**: when the game is opened and for how long;
- **device information** such as model, operating system version and language;
- your **approximate location** (country or region), derived from a masked IP address;
- three game **milestones**, each sent once with no other detail: your first hire, your first completed quest, and reaching week 8.

We never send your name, your saved game, a user ID or anything you type. We use these statistics only to understand and improve the game, never for advertising. Analytics data is not used to personalise ads or shared with advertisers. Google processes it for us under the Google Analytics terms, encrypts it in transit and keeps it for at most 14 months. Google's description of how it uses data: [policies.google.com/technologies/partner-sites](https://policies.google.com/technologies/partner-sites).

### Guild Ledger Premium (paid edition — Android)

The same game without advertising or analytics. It contains no advertising or analytics SDK, requests no network permission, and collects, stores or shares **no** personal information at all. Your purchase is handled by Google Play under Google's terms and privacy policy; we receive no personal details from it.

### Hero After Hero (browser and Windows)

Hero After Hero is a 2D medieval sandbox RPG in a persistent world. Your worlds and settings are saved locally on your computer or in your browser's local storage.

**Anonymous telemetry (only if you say yes).** The first time you enter a world, the game asks whether you want to share play data. Nothing is collected or sent unless you say yes, and the game plays the same either way. If you say yes, it goes to our own feedback server (hosted on Cloudflare Workers) so we can see launches, error counts and where players get stuck. In **Settings**, turn off **Share playtest data** at any time to stop sharing and delete unsent events and the random ID on your device.

Builds released before 24 December 2026 shared this data by default. If you played one, the game deletes that build's random ID and unsent events from your device, then asks you too. If you had already turned sharing off, it stays off.

If you say yes, the game sends:

- random **install and session IDs** to count return visits (not linked to any account or personal identity);
- **build and platform** (such as browser or Windows), event times, play time and error count;
- **first milestones**: starting a world and hero, taking work, getting paid (a range), buying food, arriving, taking a contract, starting a fight, winning or losing, dying (a broad cause) and choosing a successor.

These events contain no names, saved games, messages, images, audio or error text. We delete them from our server within 90 days.

**Feedback reports (only when you send one).** Some builds have a feedback button and shortcut keys (F7, F8 and F9). Nothing is sent until you use them. A report goes to the same server and includes:

- anything you **write or record** (holding F8 or the button records a voice note; in the browser, you are asked for microphone access first);
- a **screenshot** of the game, and a copy of **the world you are playing**, so we can see and replay what happened;
- **technical details**: the build, your device model, operating system, screen size and language, the game's recent log, and your last few key presses and clicks in the game.

Pressing F9 or double-tapping the button sends a report straight away. F7 starts and stops a longer recording, sent in parts as you play, with screenshots, key presses, clicks and, if a microphone is available, your voice. We use reports only to improve the game, and delete them after we have dealt with them.

Hero After Hero contains no ads or advertising SDKs.

### myTrails (web app / PWA, private playtest)

myTrails is a hiking trail finder for Portugal and Spain. It is a static web app (a PWA) hosted on the Jay Cee Software studio Cloudflare account. There are **no accounts** and no sign-in: the app URL is shared directly with the testers taking part. Your saved settings and the app's offline cache stay on your device.

- **Location is optional and stays on your device.** The app can sort routes by "near me" if you allow location access; that location is used on the device to find nearby routes and is not stored on our servers. You can use the app without granting location access by choosing a point on the map instead.
- **Live conditions come from public sources.** The conditions panel fetches fire-risk, weather and active-fire data from public providers (IPMA, Fogos.pt and, later, AEMET). Some of these requests may go through a small Cloudflare Worker that we run, so that providers which do not allow direct browser requests can be read. This is a technical relay for the data request; it is not used to track you. Fire data is advisory and should not be the sole basis for safety decisions.
- **Optional feedback.** A **Feedback** button is always available. If you choose to send a report, it goes to our own feedback inbox via the `playtest-feedback` Worker (also hosted on the studio Cloudflare account). A report includes the app build, current screen, selected route and filters, and your phone's operating system. **Your location is included only if you tick that option, and then only rounded.** Reports queue on your device while offline and upload later. The feedback form also has an optional "Hold to talk" button: if you use it, the browser asks once for microphone permission and the voice note is uploaded only to that same feedback inbox. You never have to send feedback to use the app.
- **Offline use.** Once the app and a route have been loaded while online, the app shell, cached catalogue files and viewed route details work offline. Live conditions and map tiles need a connection or a cached copy.

The app contains no advertising or third-party analytics SDKs, and we do not sell or rent any information about you.

## Children

Our games and apps are not directed at children under 13, and we do not knowingly collect information from them. If you are a parent and believe a child has used one of our titles, uninstalling it (or clearing browser storage for a web build) removes everything stored on the device; where an app shows ads, the advertising ID can be reset in Android's settings.

## Your rights

Our games and apps never ask who you are, and the play data described above is tied only to a random ID that we cannot link to you. That means we cannot find one person's play data to show, correct or delete it. You stay in control in these ways:

- **Guild Ledger analytics:** switch **Analytics** off in Settings. Collection stops, and the ID on your device is discarded.
- **Hero After Hero play data:** turn **Share playtest data** off in Settings. Sharing stops, and the random ID and unsent events are deleted from your device. Events already sent are deleted within 90 days.
- **A feedback report you sent:** email us roughly when you sent it and what it was about, and we will find it and delete it.
- **Ads:** what an ad-supported app shares with its advertising provider is governed by that provider's policy and controls, linked in the title's section above.

If you have a question about this policy, or believe something here is wrong, contact us at **jayceesoftware.studio@gmail.com**.

## Changes

If a title starts collecting something this policy doesn't describe, or a new game, app or external playtest is published, this page is updated before that version is released, with the date above changed.
