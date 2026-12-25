# TizWildin Release Vault

# Current Upgrade: Queryable Track Cross-Link Index

This package now includes a generated, per-track public indexing layer for the TizWildin Release Vault. Every known track gets a canonical route under `tracks/<track-slug>/`, a sitemap entry, platform/discovery links, full ecosystem cross-links, related-track routes, and machine-readable JSON records.

## New generated routes

- `release-index.html` — full track route index.
- `release-search.html` — client-side release/search layer.
- `index-health.html` — public health/readiness dashboard.
- `tracks/<track-slug>/index.html` — one route per track.
- `docs/release-crosslink-index.json` — full track/link graph.
- `docs/release-search-index.json` — search records.
- `docs/release-health.json` — route/link/source coverage score.
- `docs/RELEASE_VAULT_BENCHMARK.json` — benchmark report.

## Rebuild and validate

```bash
python scripts/build_release_crosslink_index.py
python scripts/validate_release_crosslinks.py
python scripts/benchmark_release_vault.py
```

The latest local run generated 104 track routes, 388 platform/discovery links, and 5,096 ecosystem cross-links.

---



> 🎛️ Part of the [TizWildin Plugin Ecosystem](https://garebear99.github.io/TizWildinEntertainmentHUB/) — 20+ free audio plugins with a live update dashboard.
>
> [FreeEQ8](https://github.com/GareBear99/FreeEQ8) · [XyloCore](https://github.com/GareBear99/XyloCore) · [Instrudio](https://github.com/GareBear99/Instrudio) · [Therum](https://github.com/GareBear99/Therum_JUCE-Plugin) · [BassMaid](https://github.com/GareBear99/BassMaid) · [SpaceMaid](https://github.com/GareBear99/SpaceMaid) · [GlueMaid](https://github.com/GareBear99/GlueMaid) · [MixMaid](https://github.com/GareBear99/MixMaid) · [MultiMaid](https://github.com/GareBear99/MultiMaid) · [MeterMaid](https://github.com/GareBear99/MeterMaid) · [ChainMaid](https://github.com/GareBear99/ChainMaid) · [PaintMask](https://github.com/GareBear99/PaintMask_Free-JUCE-Plugin) · [WURP](https://github.com/GareBear99/WURP_Toxic-Motion-Engine_JUCE) · [AETHER](https://github.com/GareBear99/AETHER_Choir-Atmosphere-Designer) · [WhisperGate](https://github.com/GareBear99/WhisperGate_Free-JUCE-Plugin) · [RiftWave](https://github.com/GareBear99/RiftWaveSuite_RiftSynth_WaveForm_Lite) · [FreeSampler](https://github.com/GareBear99/FreeSampler_v0.3) · [VF-PlexLab](https://github.com/GareBear99/VF-PlexLab) · [PAP-Forge-Audio](https://github.com/GareBear99/PAP-Forge-Audio)
>
> 🎧 **SoundCloud:** [TizWildin on SoundCloud](https://soundcloud.com/tizwildin) — original music, remixes, VIP mixes, experimental drops, and underground releases.
>
> 🎁 [Free Packs & Samples](#tizwildin-free-sample-packs) — jump to free packs & samples
>
> 🎵 [Awesome Audio](https://github.com/GareBear99/awesome-audio-plugins-dev) — My (FREE) Awesome Audio Dev List
>
> ▶️ **[YouTube](https://www.youtube.com/@gfgfvmhj)** — music, visuals, demos, and releases  
> 🌊 **[Voxel Audio](https://github.com/GareBear99/Voxel_Audio)** — free RGB waveform visualizer and audio export tool  
> 📘 **[Facebook Page](https://www.facebook.com/profile.php?id=61564485196765)** — TizWildin / GareBearProductionz updates and Media  
> 🗂️ **[Release Vault](https://ffm.bio/no4km87)** — official monetized releases, distributed tracks, and catalog proof


**Official TizWildin / GareBearProductionz release vault** for monetized SoundCloud releases, distributed tracks, SoundCloud waveform banners, GitHub audio tools, YouTube visuals, Facebook updates, **FreeEQ8**, and **Voxel Audio**.

This repo is built as a lightweight, searchable catalog and proof layer for the TizWildin ecosystem.


## Main Hub Links

> 🎛️ **TizWildinEntertainmentHUB Repo:** [https://github.com/GareBear99/TizWildinEntertainmentHUB](https://github.com/GareBear99/TizWildinEntertainmentHUB)  
> 🌐 **Live Hub / GitHub Pages Dashboard:** [https://garebear99.github.io/TizWildinEntertainmentHUB/](https://garebear99.github.io/TizWildinEntertainmentHUB/)  
> 🗂️ **Release Vault Live Page:** [https://garebear99.github.io/TizWildin-Release-Vault/](https://garebear99.github.io/TizWildin-Release-Vault/)

The **TizWildinEntertainmentHUB** is the main ecosystem router for the plugin dashboard, update hub, and audio-tool network. The **Hub IO page** is the public live dashboard that connects the plugin ecosystem, release vault, FreeEQ8, Voxel Audio, and TizWildin music surfaces.

## Official Links

- **SoundCloud:** https://soundcloud.com/tizwildin
- **YouTube:** https://www.youtube.com/@gfgfvmhj
- **YouTube Visualizer Playlist:** https://www.youtube.com/playlist?list=PLaYwqg3nCf6XFgK2IWShcXo9FI556sS8-
- **Facebook Page:** https://www.facebook.com/profile.php?id=61564485196765
- **GitHub:** https://github.com/GareBear99
- **TizWildin Plugin Ecosystem:** https://garebear99.github.io/TizWildinEntertainmentHUB/
- **FreeEQ8:** https://github.com/GareBear99/FreeEQ8
- **Voxel Audio:** https://github.com/GareBear99/Voxel_Audio
- **Awesome Audio Dev List:** https://github.com/GareBear99/awesome-audio-plugins-dev

## What This Repo Connects

- Monetized SoundCloud releases
- Distributed / submitted releases
- SoundCloud waveform banners
- YouTube and Facebook public surfaces
- GitHub repos for the audio/plugin ecosystem
- FreeEQ8 as the flagship free open-source EQ plugin
- Voxel Audio as the RGB waveform visualizer and audio export tool
- TizWildin / GareBearProductionz release proof and catalog organization

## FreeEQ8 Flagship: The Free EQ That Anchors The Ecosystem

**FreeEQ8** is the flagship proof piece of the TizWildin / GareBearProductionz audio ecosystem: a free, open-source, EQ8 / EQ Eight inspired parametric EQ plugin built for macOS, Linux, and Windows.

Most serious modern EQ workflows are split between expensive commercial tools and smaller free EQs that usually cover only part of the chain. FreeEQ8 is positioned differently: it is designed as a zero-cost, open-source EQ workflow that brings together the kind of features producers usually expect from paid plugins.

### What FreeEQ8 Gives You For Free

- 8-band parametric EQ workflow
- Linear phase direction
- Dynamic EQ direction
- Match EQ direction
- Per-band drive / tone shaping direction
- Band linking direction
- Mid/Side processing direction
- Oversampling direction
- Real-time spectrum analyzer direction
- VST3 / AU direction
- JUCE-based cross-platform plugin foundation
- Reaper workflow target
- Ableton 10+ workflow target

### Why It Matters

Typical advanced EQ tools can range from free/open-source options to paid plugins around **€60 / $60+** for enhanced dynamic EQ packages, and up to roughly **$179–$249+** for flagship commercial EQ workflows depending on product, store, sale, region, and currency.

FreeEQ8 is meant to make the high-value EQ workflow available as part of a free open-source ecosystem instead of locking the core idea behind a price wall.

### Positioning

FreeEQ8 is not just another EQ listing. It is the flagship entry point into the full TizWildin ecosystem:

- **FreeEQ8** proves the audio-plugin side.
- **Voxel Audio** proves the visualizer / waveform-export side.
- **TizWildin Release Vault** proves the music catalog and release-proof side.
- **TizWildinEntertainmentHUB** connects the plugin ecosystem and dashboard layer.
- **SoundCloud / YouTube / Facebook** connect the public music and content surfaces.

### Comparison Philosophy

FreeEQ8 is built to compete on workflow ambition and feature direction with serious EQ tools while staying free and open-source. The repo should avoid claiming verified benchmark superiority unless a test proves it, but the value proposition is clear:

> A free open-source EQ project aiming at advanced EQ workflow territory usually associated with paid professional tools.

That is why FreeEQ8 is treated as the flagship free source in this ecosystem.


## YouTube Visualizer Playlist

> ▶️ **[Voxel_Audio-Visualizer / TizWildin](https://www.youtube.com/playlist?list=PLaYwqg3nCf6XFgK2IWShcXo9FI556sS8-)** — official Voxel Audio / TizWildin visualizer playlist for music visuals, waveform videos, release promos, and YouTube catalog routing.

This playlist should be treated as the main YouTube visualizer lane connected to the Release Vault, Voxel Audio, FreeEQ8, SoundCloud, and the TizWildinEntertainmentHUB.


## Voxel Audio: Visualizer / Export Layer

**Voxel Audio** is the visual/export layer for the TizWildin release loop. It turns tracks into artwork-bound RGB waveform videos, live preview renders, export-vault clips, SoundCloud/YouTube-style visualizers, and release promo assets.

- Voxel Audio repo: https://github.com/GareBear99/Voxel_Audio
- YouTube visualizer playlist: https://www.youtube.com/playlist?list=PLaYwqg3nCf6XFgK2IWShcXo9FI556sS8-

## TizWildin Free Sample Packs

| Pack | Lane | Description | Repo Link | Hub Link |
|---|---|---|---|---|
| TizWildin-Aurora | Synth melody / cinematic | 3-segment original synth melody pack with loops, stems, demo renders, and neon/cinematic phrasing. | [Hub catalog / repo route](https://github.com/GareBear99/TizWildinEntertainmentHUB) | [Hub](https://garebear99.github.io/TizWildinEntertainmentHUB/#tizwildin-free-sample-packs) |
| TizWildin-Obsidian | Dark cinematic | Dark cinematic sample pack with choir textures, menu loops, transitions, bass, atmosphere, drums, and electric-banjo extensions. | [Hub catalog / repo route](https://github.com/GareBear99/TizWildinEntertainmentHUB) | [Hub](https://garebear99.github.io/TizWildinEntertainmentHUB/#tizwildin-free-sample-packs) |
| TizWildin-Skyline | Synthwave / darkwave | 30 BPM-tagged synthwave and darkwave loops with generator snapshot and dark neon additions. | [Hub catalog / repo route](https://github.com/GareBear99/TizWildinEntertainmentHUB) | [Hub](https://garebear99.github.io/TizWildinEntertainmentHUB/#tizwildin-free-sample-packs) |
| TizWildin-Chroma | Game synthwave | Multi-segment game synthwave loop sample pack from TizWildin Entertainment. | [Hub catalog / repo route](https://github.com/GareBear99/TizWildinEntertainmentHUB) | [Hub](https://garebear99.github.io/TizWildinEntertainmentHUB/#tizwildin-free-sample-packs) |
| TizWildin-Chime | Chimes / neon synthwave | Multi-part 88 BPM chime collection spanning glass, void, halo, reed, and neon synthwave lanes. | [Hub catalog / repo route](https://github.com/GareBear99/TizWildinEntertainmentHUB) | [Hub](https://garebear99.github.io/TizWildinEntertainmentHUB/#tizwildin-free-sample-packs) |
| Free Violin Synth Sample Kit | Instrument sample kit | Physical-model violin sample kit rendered from the Instrudio violin instrument. | [Instrudio repo](https://github.com/GareBear99/Instrudio) | [Hub](https://garebear99.github.io/TizWildinEntertainmentHUB/#tizwildin-free-sample-packs) |
| Free Dark Piano Sound Kit | Piano / cinematic | 88 piano notes A0–C8 plus dark/cinematic loops and MIDI. | [Dedicated pack repo](https://github.com/GareBear99/Free-Dark-Piano-Sound-Kit) | [Hub](https://garebear99.github.io/TizWildinEntertainmentHUB/#tizwildin-free-sample-packs) |
| Free 808 Producer Kit | 808 / bass | 94 hand-crafted 808 bass samples tuned to every chromatic key. | [Dedicated pack repo](https://github.com/GareBear99/Free-808-Producer-Kit) | [Hub](https://garebear99.github.io/TizWildinEntertainmentHUB/#tizwildin-free-sample-packs) |
| Free Riser Producer Kit | Transitions / FX | 115+ risers and 63 downlifters: noise, synth, drum, FX, and cinematic. | [Dedicated pack repo](https://github.com/GareBear99/Free-Riser-Producer-Kit) | [Hub](https://garebear99.github.io/TizWildinEntertainmentHUB/#tizwildin-free-sample-packs) |
| Phonk Producer Toolkit | Phonk / drift | Drift phonk starter kit with 808s, cowbells, drums, MIDI, textures, templates, GamePhonk, and Drift V3 expansions. | [Dedicated pack repo](https://github.com/GareBear99/Phonk_Producer_Toolkit) | [Hub](https://garebear99.github.io/TizWildinEntertainmentHUB/#tizwildin-free-sample-packs) |
| Free Future Bass Producer Kit | Future bass | Loops, fills, drums, bass, synths, pads, FX, seamless loops, and multi-genre future-bass production assets. | [Dedicated pack repo](https://github.com/GareBear99/Free-Future-Bass-Producer-Kit) | [Hub](https://garebear99.github.io/TizWildinEntertainmentHUB/#tizwildin-free-sample-packs) |

> Dedicated public GitHub repos are linked where available. Packs without a confirmed standalone repo are routed through the main TizWildinEntertainmentHUB repo/catalog so the link is still valid and centralized.


## YouTube Individual Visualizer Videos

| Track | YouTube Video |
|---|---|
| Awaken / Awake | [Awaken/Awake - TizWildin | Cinematic Deep House & Melodic Electronic Music](https://www.youtube.com/watch?v=jggVLa8m3Yc) |
| Rewind VIP | [Rewind VIP - TizWildin | Official Release | RGB Audio Visualizer](https://www.youtube.com/watch?v=V85Bl0d98z8) |
| Melodic Drip | [Melodic Drip - TizWildin | WIP Melodic Electronic / Neon Visualizer](https://www.youtube.com/watch?v=xymsQLdesM8) |
| SanGritty WIP | [Sangritty - TizWildin | WIP House Music | Voxel Audio](https://www.youtube.com/watch?v=6VkLc7gd1Lg) |
| Alien Future | [Alien Future - TizWildin | Final Mix Futuristic Electronic Visualizer](https://www.youtube.com/watch?v=FiF8eIQlLQo) |
| Alien Ascension WIP | [Alien Ascension - TizWildin | WIP Futuristic Electronic Visualizer](https://www.youtube.com/watch?v=nOW9KbpYOkk) |
| LoveSick | [LoveSick (WIP) | Dark Emotional Electronic Visualizer](https://www.youtube.com/watch?v=Q6KBzQrTTi8) |
| Genie | [Genie - TizWildin | Music Visualizer | Voxel Audio RGB Waveform](https://www.youtube.com/watch?v=Jabm99-yBVE) |
| Lonesome | [Lonesome - TizWildin | WIP Electronic Music Visualizer | Voxel Audio](https://www.youtube.com/watch?v=d6MUCvRhvEE) |
| Quirkin | [Quirkin - TizWildin | Official RGB Audio Visualizer](https://www.youtube.com/watch?v=lDw3Ky63JA0) |
| LostSauce | [LostSauce - TizWildin | Electronic Music Visualizer | Voxel Audio RGB Waveform](https://www.youtube.com/watch?v=rLQOf_aoHeU) |
| BreakTime | [BreakTime - TizWildin | Official Release | Voxel Audio RGB Waveform](https://www.youtube.com/watch?v=NmnipfMbWHg) |
| Celestial Tide | [Celestial Tide - TizWildin | Fantasy Game OST | Voxel Audio RGB Visualizer](https://www.youtube.com/watch?v=hD-aGXcUWxM) |
| Fallen | [Fallen - TizWildin | Official Visualizer](https://www.youtube.com/watch?v=ROk80q4yhPM) |
| NoSleep | [NoSleep? - TizWildin | One of My First Songs!](https://www.youtube.com/watch?v=mjYEA4Tdri4) |


## Facebook Post / Video Index

| Track / Topic | Type | Facebook Link |
|---|---:|---|
| Page | Page | [TizWildin Entertainment Facebook Page](https://www.facebook.com/61564485196765) |
| Voxel Audio | Post | [Voxel Audio is live as part of my creator software stack](https://www.facebook.com/61564485196765/posts/voxel-audio-is-live-as-part-of-my-creator-software-stackvoxel-audio-is-a-local-f/122097650894482839/) |
| Awaken / Awake | Post | [First Voxel Audio visualizer is up on YouTube / Awaken Awake](https://www.facebook.com/61564485196765/posts/first-voxel-audio-visualizer-is-up-on-youtubeawaken-awake-tizwildincinematic-dee/122097660404482839/) |
| Genie | Video | [Genie - TizWildin WIP Electronic Single / Official Music Visualizer](https://www.facebook.com/61564485196765/videos/genie-tizwildinwip-electronic-single-official-music-visualizerofficial-music-vis/1505778734510090/) |
| LanguageStep | Video | [LanguageStep - TizWildin Heavy Dubstep / Experimental Bass Visualizer](https://www.facebook.com/61564485196765/videos/tizwildin-languagestep-wipheavy-dubstep-experimental-bass-visualizerofficial-mus/2410993202751391/) |
| LostSauce | Video | [LostSauce - TizWildin Final Mix / Unmastered / Official Electronic Visualizer](https://www.facebook.com/61564485196765/videos/lostsauce-tizwildinfinal-mix-unmastered-official-electronic-visualizerofficial-m/898678279865205/) |
| SanGritty WIP | Video | [Sangritty - TizWildin WIP House / Electronic Single / Official Music Visualizer](https://www.facebook.com/61564485196765/videos/sangritty-tizwildinwip-house-electronic-single-official-music-visualizerofficial/827269343262636/) |
| Grave Rave Remix | Video | [Grave Rave Remix feat. TRNDSTR - Dark Electronic / Remix Visualizer](https://www.facebook.com/61564485196765/videos/tizwildin-grave-rave-remix-feat-trndstrdark-electronic-remix-visualizerofficial-/2401116510387709/) |
| Fallen | Video | [Fallen - TizWildin UnMastered / NonFinal Single / Official Music Visualizer](https://www.facebook.com/61564485196765/videos/fallen-tizwildinunmastered-nonfinal-single-official-music-visualizerofficial-mus/1273445651608371/) |
| Rewind VIP | Video | [Rewind VIP - TizWildin / WIP / Futuristic Electronic Visualizer](https://www.facebook.com/61564485196765/videos/rewind-vip-tizwildin-wip-futuristic-electronic-visualizerofficial-music-visualiz/26538261519198791/) |
| Quirkin | Video | [Quirkin - TizWildin Final Mix / UnMastered / Official Electronic Music Visualizer](https://www.facebook.com/61564485196765/videos/quirkin-tizwildinfinal-mix-unmastered-official-electronic-music-visualizeroffici/1988869838376069/) |
| Melodic Drip | Video | [Melodic Drip - TizWildin WIP Melodic Electronic / Neon Visualizer](https://www.facebook.com/61564485196765/videos/melodic-drip-tizwildinwip-melodic-electronic-neon-visualizerofficial-music-visua/1292426852277034/) |
| Heat Up The FuckMachine | Video | [Heat Up The F*ckMachine - TizWildin Official Electronic Music / Voxel Audio Visualizer](https://www.facebook.com/61564485196765/videos/heat-up-the-fckmachine-tizwildinofficial-electronic-music-voxel-audio-visualizer/1486234933046563/) |
| BreakTime | Video | [BreakTime - TizWildin Final Mix / UnMastered / Official Electronic Music Visualizer](https://www.facebook.com/61564485196765/videos/breaktime-tizwildinfinal-mix-unmastered-official-electronic-music-visualizeroffi/2385900621893271/) |
| Alien Ascension WIP | Video | [Alien Ascension - TizWildin WIP Futuristic Electronic / Sci-Fi Visualizer](https://www.facebook.com/61564485196765/videos/alien-ascension-tizwildinwip-futuristic-electronic-sci-fi-visualizerofficial-mus/1011608021191966/) |
| Celestial Tide | Video | [Celestial Tide - TizWildin Final Mix / Fantasy Game Soundtrack Visualizer](https://www.facebook.com/61564485196765/videos/celestial-tide-tizwildinfinal-mix-fantasy-game-soundtrack-visualizerofficial-mus/964305732758880/) |
| Free Sample Packs | Post | [Free TizWildin sample packs are live](https://www.facebook.com/61564485196765/posts/free-tizwildin-sample-packs-are-liveim-building-a-full-open-creator-ecosystem-fo/122097817052482839/) |
| FreeEQ8 | Post | [FreeEQ8 is one of my main audio plugin projects](https://www.facebook.com/61564485196765/posts/freeeq8-is-one-of-my-main-audio-plugin-projectsfreeeq8-is-a-free-open-source-8-b/122097657314482839/) |
| Instrudio | Post | [Instrudio is one of my main free instrument plugin projects](https://www.facebook.com/61564485196765/posts/instrudio-is-one-of-my-main-free-instrument-plugin-projectsinstrudio-is-a-connec/122097663056482839/) |
| Awesome Audio | Post | [Awesome Audio Plugins Dev free audio plugin development resources](https://www.facebook.com/61564485196765/posts/awesome-audio-plugins-dev-free-audio-plugin-development-resourcesvst3-au-clap-lv/122097788396482839/) |
| Bio / links | Post | [TizWildin Entertainment updated his bio](https://www.facebook.com/61564485196765/posts/122097823226482839/) |


## Release Link Matrix

The monetized release list links every known public surface per track: SoundCloud, banner, YouTube visualizer, Facebook post/video, and distributor/source links where available.

## Platform Coverage Audit

| Platform / Surface | Count currently indexed |
|---|---:|
| SoundCloud monetized / catalog rows | 63 |
| SoundCloud rows with direct SoundCloud URL | 12 |
| SoundCloud public source pages / playlists | 3 |
| YouTube individual visualizer/video links | 15 |
| Facebook public page/post/video links | 21 |
| Distributed/submitted release rows | 4 |
| Monetized release rows with extra cross-links | 16 |
| Sample packs indexed | 11 |

See [`docs/PLATFORM_COVERAGE_AUDIT.md`](docs/PLATFORM_COVERAGE_AUDIT.md).

## SoundCloud Monetized Releases

| Release | Status | SoundCloud | Banner | All Known Links |
|---|---:|---|---|---|
| Rewind - WIP | Monetized | Pending | Pending | [YouTube](https://www.youtube.com/watch?v=V85Bl0d98z8) · [Facebook](https://www.facebook.com/61564485196765/videos/rewind-vip-tizwildin-wip-futuristic-electronic-visualizerofficial-music-visualiz/26538261519198791/) |
| FollowYou - WIP/Sample | Monetized | Pending | Pending | Pending |
| NextToYou - UnMastered/NonFinal | Monetized | Pending | Pending | Pending |
| FunkiBeat3 - WIP | Monetized | Pending | Pending | Pending |
| OddBalls - WIP/Sample | Monetized | Pending | Pending | Pending |
| KaZooie - UnMastered/NonFinal/Single | Monetized | Pending | Pending | Pending |
| BeatleJuice - WIP | Monetized | Pending | Pending | Pending |
| DuhDahDah - UnMastered/NonFinal | Monetized | Pending | Pending | Pending |
| Loaded - WIP | Monetized | Pending | Pending | Pending |
| Fallen - UnMastered/NonFinal | Monetized | Pending | Pending | [YouTube](https://www.youtube.com/watch?v=ROk80q4yhPM) · [Facebook](https://www.facebook.com/61564485196765/videos/fallen-tizwildinunmastered-nonfinal-single-official-music-visualizerofficial-mus/1273445651608371/) |
| ThingsHappening | Monetized | Pending | Pending | Pending |
| PolyClone - ThingsHappening | Monetized | Pending | Pending | Pending |
| Wrong Turn - Python Music | Monetized | Pending | Pending | Pending |
| beautiful_violin_synth | Monetized | Pending | Pending | Pending |
| LanguageStep - WIP | Monetized | Pending | Pending | [Facebook](https://www.facebook.com/61564485196765/videos/tizwildin-languagestep-wipheavy-dubstep-experimental-bass-visualizerofficial-mus/2410993202751391/) |
| !GraveRave! - UnMastered/NonFinal | Monetized | Pending | Pending | [Facebook](https://www.facebook.com/61564485196765/videos/tizwildin-grave-rave-remix-feat-trndstrdark-electronic-remix-visualizerofficial-/2401116510387709/) |
| BreakTime - UnMastered/NonFinal | Monetized | Pending | Pending | [YouTube](https://www.youtube.com/watch?v=NmnipfMbWHg) |
| ClockWork - UnMastered/NonFinal | Monetized | Pending | Pending | Pending |
| Slimer - UnMastered/NonFinal/Single | Monetized | Pending | Pending | Pending |
| Munk - WIP | Monetized | Pending | Pending | Pending |
| DeepHouse - WIP/Sample | Monetized | Pending | Pending | Pending |
| MrHawk - WIP | Monetized | Pending | Pending | Pending |
| Quirkin - UnMastered/NonFinal | Monetized | Pending | Pending | [YouTube](https://www.youtube.com/watch?v=lDw3Ky63JA0) · [Facebook](https://www.facebook.com/61564485196765/videos/quirkin-tizwildinfinal-mix-unmastered-official-electronic-music-visualizeroffici/1988869838376069/) |
| Timothy - WIP | Monetized | Pending | Pending | Pending |
| Clacker - UnMastered/NonFinal | Monetized | Pending | Pending | Pending |
| Genie - 👾Mastered👾/NonFinal | Monetized | Pending | Pending | [YouTube](https://www.youtube.com/watch?v=Jabm99-yBVE) · [Facebook](https://www.facebook.com/61564485196765/videos/genie-tizwildinwip-electronic-single-official-music-visualizerofficial-music-vis/1505778734510090/) |
| Rewind VIP - UnMastered/NonFinal | Monetized | [SoundCloud](https://m.soundcloud.com/tizwildin/rewind-vip-unmasterednonfinal?in=tizwildin%2Fsets%2Fsamples-wip) | Pending | [SoundCloud](https://m.soundcloud.com/tizwildin/rewind-vip-unmasterednonfinal?in=tizwildin%2Fsets%2Fsamples-wip) · [YouTube](https://www.youtube.com/watch?v=V85Bl0d98z8) · [Facebook](https://www.facebook.com/61564485196765/videos/rewind-vip-tizwildin-wip-futuristic-electronic-visualizerofficial-music-visualiz/26538261519198791/) |
| EDMSoloRiser - 👾Mastered👾/Sample | Monetized | Pending | Pending | Pending |
| Memoria - UnMastered/NonFinal | Monetized | Pending | Pending | Pending |
| Quake - UnMastered/NonFinal/Single | Monetized | Pending | Pending | Pending |
| Kauffee | Monetized | Pending | Pending | Pending |
| Golden_Night_Drive - WIP | Monetized | Pending | Pending | Pending |
| Numb - WIP | Monetized | Pending | Pending | Pending |
| Echoes - WIP/Sample/Loop | Monetized | [SoundCloud](https://soundcloud.com/tizwildin/0e39269c-f1d0-4149-aa6a-5ab6efaa00cb) | Pending | [SoundCloud](https://soundcloud.com/tizwildin/0e39269c-f1d0-4149-aa6a-5ab6efaa00cb) |
| big_room - Wraith's Revenge | Monetized | Pending | Pending | Pending |
| Tangerine - WIP/Sample/Loop | Monetized | Pending | Pending | Pending |
| OddBallz - WIP/Sample | Monetized | Pending | Pending | Pending |
| Stickz - WIP/Sample/Loop | Monetized | Pending | Pending | Pending |
| GMunnyMind - 👾Mastered👾 | Monetized | Pending | Pending | Pending |
| Zoop - 👾Mastered👾/NonFinal/WIP | Monetized | Pending | Pending | Pending |
| DirtyPop - WIP | Monetized | Pending | Pending | Pending |
| WraithEternally ep1 | Monetized | Pending | Pending | Pending |
| WraithRevenge | Monetized | Pending | Pending | Pending |
| Wraith Eternal - Avenge | Monetized | Pending | Pending | Pending |
| EternalStrum_V1 | Monetized | Pending | Pending | Pending |
| EternalStrum_V2 | Monetized | Pending | Pending | Pending |
| TizWildin - Aurora Theft - 96 BPM E Lydian | Monetized | Pending | Pending | Pending |
| Future Bass Dub Switch V1 - WIP | Monetized | Pending | Pending | Pending |
| TranDown - VIP | Monetized | Pending | Pending | Pending |
| TranDown Glitch Vinyl - WIP | Monetized | Pending | Pending | Pending |
| TranDown Xl - WIP | Monetized | Pending | Pending | Pending |
| Future Bass Dub Switch V2 | Monetized | Pending | Pending | Pending |
| Sparks In The Circuitry - Vol 1 | Monetized | Pending | Pending | Pending |
| Odyssey Of A Mother-Board | Monetized | [SoundCloud](https://soundcloud.com/tizwildin/sets/odyssey-of-a-mother-board?si=87dd62f2bccb4da4adaa966d25c0c0df&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | [odyssey-of-a-mother-board-banner.jpg](assets/banners/odyssey-of-a-mother-board-banner.jpg) | [SoundCloud](https://soundcloud.com/tizwildin/sets/odyssey-of-a-mother-board?si=87dd62f2bccb4da4adaa966d25c0c0df&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) · [Banner](assets/banners/odyssey-of-a-mother-board-banner.jpg) |
| Johnny X Gooch | Monetized | [SoundCloud](https://soundcloud.com/tizwildin/johnny-x-gooch?in=tizwildin/sets/ascension&si=38e4bdd9c2584181b86d26b6a96701fc&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | [johnny-gooch-banner.jpg](assets/banners/johnny-gooch-banner.jpg) | [SoundCloud](https://soundcloud.com/tizwildin/johnny-x-gooch?in=tizwildin/sets/ascension&si=38e4bdd9c2584181b86d26b6a96701fc&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) · [Banner](assets/banners/johnny-gooch-banner.jpg) |
| Dubbed Out Of Luck | Monetized | [SoundCloud](https://soundcloud.com/tizwildin/sets/dubbed_out_of_luck?si=15ba5c940a7a4e528d11cbb35c8fdca0&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | Pending | [SoundCloud](https://soundcloud.com/tizwildin/sets/dubbed_out_of_luck?si=15ba5c940a7a4e528d11cbb35c8fdca0&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) |
| Needle In The Cup VIP | Monetized | [SoundCloud](https://soundcloud.com/tizwildin/needle_in_the_cup_vip?si=74024fd4164f4d67921d0012b3f9cb59&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | Pending | [SoundCloud](https://soundcloud.com/tizwildin/needle_in_the_cup_vip?si=74024fd4164f4d67921d0012b3f9cb59&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) |
| LoveSick VIP Edit | Monetized | [SoundCloud](https://soundcloud.com/tizwildin/lovesick-wip?si=7dadbfb4ffdc46f1a65a97d5d81565d3&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | [lovesick-wip-banner.jpg](assets/banners/lovesick-wip-banner.jpg) | [SoundCloud](https://soundcloud.com/tizwildin/lovesick-wip?si=7dadbfb4ffdc46f1a65a97d5d81565d3&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) · [Banner](assets/banners/lovesick-wip-banner.jpg) · [YouTube](https://www.youtube.com/watch?v=Q6KBzQrTTi8) |
| Melodic Drip | Monetized | [SoundCloud](https://soundcloud.com/tizwildin/melodic_drip-wip?si=af34746246524d909d844567494f2019&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | [melodic-drip-wip-single-banner.jpg](assets/banners/melodic-drip-wip-single-banner.jpg) | [SoundCloud](https://soundcloud.com/tizwildin/melodic_drip-wip?si=af34746246524d909d844567494f2019&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) · [Banner](assets/banners/melodic-drip-wip-single-banner.jpg) · [YouTube](https://www.youtube.com/watch?v=xymsQLdesM8) · [Facebook](https://www.facebook.com/61564485196765/videos/melodic-drip-tizwildinwip-melodic-electronic-neon-visualizerofficial-music-visua/1292426852277034/) |
| SanGritty WIP | Monetized | [SoundCloud](https://soundcloud.com/tizwildin/sangritty-wip?si=31efdf364b274bc6b4b0be80f101cabe&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | [sangritty-wip-single-banner.jpg](assets/banners/sangritty-wip-single-banner.jpg) | [SoundCloud](https://soundcloud.com/tizwildin/sangritty-wip?si=31efdf364b274bc6b4b0be80f101cabe&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) · [Banner](assets/banners/sangritty-wip-single-banner.jpg) · [YouTube](https://www.youtube.com/watch?v=6VkLc7gd1Lg) · [Facebook](https://www.facebook.com/61564485196765/videos/sangritty-tizwildinwip-house-electronic-single-official-music-visualizerofficial/827269343262636/) |
| Alien Ascension WIP | Monetized | [SoundCloud](https://soundcloud.com/tizwildin/alien_ascension-wip?in=tizwildin/sets/ascension&si=7bafa315c44f4874a989b91c42c82cf6&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | [alien-ascension-wip-banner.jpg](assets/banners/alien-ascension-wip-banner.jpg) | [SoundCloud](https://soundcloud.com/tizwildin/alien_ascension-wip?in=tizwildin/sets/ascension&si=7bafa315c44f4874a989b91c42c82cf6&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) · [Banner](assets/banners/alien-ascension-wip-banner.jpg) · [YouTube](https://www.youtube.com/watch?v=nOW9KbpYOkk) |
| Grave Rave Remix feat. TRNDSTR | Monetized | [SoundCloud](https://soundcloud.com/tizwildin/grave-rave-remix-feat-trndstr?si=c8faf5c75976412d887dd5bc8b799f2f&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | [grave-rave-remix-banner.jpg](assets/banners/grave-rave-remix-banner.jpg) | [SoundCloud](https://soundcloud.com/tizwildin/grave-rave-remix-feat-trndstr?si=c8faf5c75976412d887dd5bc8b799f2f&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) · [Banner](assets/banners/grave-rave-remix-banner.jpg) · [Facebook](https://www.facebook.com/61564485196765/videos/tizwildin-grave-rave-remix-feat-trndstrdark-electronic-remix-visualizerofficial-/2401116510387709/) |
| Awaken / Awake | Monetized | [SoundCloud](https://soundcloud.com/tizwildin/awaken?si=6b96b3056ce7439a9faf088c749745c1&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | [awaken-awake-banner.jpg](assets/banners/awaken-awake-banner.jpg) | [SoundCloud](https://soundcloud.com/tizwildin/awaken?si=6b96b3056ce7439a9faf088c749745c1&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) · [Banner](assets/banners/awaken-awake-banner.jpg) · [YouTube](https://www.youtube.com/watch?v=jggVLa8m3Yc) · [Facebook](https://www.facebook.com/61564485196765/posts/first-voxel-audio-visualizer-is-up-on-youtubeawaken-awake-tizwildincinematic-dee/122097660404482839/) |


## Distributed / Submitted Releases

| Release | Artist Persona | Status | Source | Banner |
|---|---|---:|---|---|
| Johnny X Gooch | Johnny Gooch / TizWildin | Submitted / first distributed music-persona release; monetization notification shown on 30 Apr 2026 | [Source](https://soundcloud.com/tizwildin/johnny-x-gooch?in=tizwildin/sets/ascension&si=38e4bdd9c2584181b86d26b6a96701fc&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | [johnny-gooch-banner.jpg](assets/banners/johnny-gooch-banner.jpg) |
| Dubbed Out Of Luck | TizWildin | Distribution release rejected for monetization on 29–30 Apr 2026; keep in distributor tracker | [Source](https://soundcloud.com/tizwildin/sets/dubbed_out_of_luck?si=15ba5c940a7a4e528d11cbb35c8fdca0&utm_source=clipboard&utm_medium=text&utm_campaign=social_sharing) | Pending |
| Genie | TizWildin | Released 13 Dec 2026; ISRC QZTH92540485; free radio submissions sent 24 Dec 2026 — see [releases/genie/RADIO-SUBMISSIONS.md](releases/genie/RADIO-SUBMISSIONS.md) | [Spotify](https://open.spotify.com/track/0mfSrT9EbNdu449RCpyw7h) | Pending |
| Spatial Tides (Splash Master) | TizWildin | Distribution takedown requested 25 Dec 2026 (ticket 5122739, processing pending) after Sent to platforms; ISRC QT6XZ2576974 retired with this release; resubmission held until Gary revises song 26 Dec 2026, then earliest accepted date, new ISRC; SoundCloud listing stays live/Monetizing — see [releases/spatial-tides-splash-master/DISTRIBUTION.md](releases/spatial-tides-splash-master/DISTRIBUTION.md) | [SoundCloud](https://soundcloud.com/tizwildin/spatial-tides-splash-master) | Pending |

## Banner Assets

- [`assets/banners/sangritty-wip-single-banner.jpg`](assets/banners/sangritty-wip-single-banner.jpg)
- [`assets/banners/alien-ascension-wip-banner.jpg`](assets/banners/alien-ascension-wip-banner.jpg)
- [`assets/banners/johnny-gooch-banner.jpg`](assets/banners/johnny-gooch-banner.jpg)
- [`assets/banners/awaken-awake-banner.jpg`](assets/banners/awaken-awake-banner.jpg)
- [`assets/banners/odyssey-of-a-mother-board-banner.jpg`](assets/banners/odyssey-of-a-mother-board-banner.jpg)
- [`assets/banners/tizwildin-entertainment-waveform-banner.jpg`](assets/banners/tizwildin-entertainment-waveform-banner.jpg)
- [`assets/banners/melodic-drip-wip-single-banner.jpg`](assets/banners/melodic-drip-wip-single-banner.jpg)
- [`assets/banners/tizwildin-entertainment-banner-alt.jpg`](assets/banners/tizwildin-entertainment-banner-alt.jpg)
- [`assets/banners/sangritty-wip-banner-red.jpg`](assets/banners/sangritty-wip-banner-red.jpg)
- [`assets/banners/lovesick-wip-banner.jpg`](assets/banners/lovesick-wip-banner.jpg)
- [`assets/banners/grave-rave-remix-banner.jpg`](assets/banners/grave-rave-remix-banner.jpg)

## GitHub Audio / Developer Ecosystem

- [FreeEQ8](https://github.com/GareBear99/FreeEQ8) — Flagship free/open-source EQ8-inspired parametric EQ plugin.
- [TizWildinEntertainmentHUB](https://github.com/GareBear99/TizWildinEntertainmentHUB) — Plugin ecosystem hub and live update dashboard.
- [Voxel Audio](https://github.com/GareBear99/Voxel_Audio) — Free RGB waveform visualizer and audio export tool.
- [awesome-audio-plugins-dev](https://github.com/GareBear99/awesome-audio-plugins-dev) — Free awesome audio dev list and ecosystem visibility hub.
- [ARC-Core](https://github.com/GareBear99/ARC-Core) — Authority/receipts backbone and broader system architecture.

## Suggested GitHub Repo Description

> Official TizWildin Release Vault — monetized SoundCloud releases, distributed tracks, waveform banners, FreeEQ8, Voxel Audio, YouTube/Facebook links, and GitHub audio ecosystem proof.

## Suggested GitHub Topics

`tizwildin` `garebearproductionz` `soundcloud` `soundcloud-monetization` `music-release` `release-vault` `independent-artist` `electronic-music` `underground-music` `audio-visualizer` `waveform-banner` `freeeq8` `voxel-audio` `audio-plugins` `open-source-audio` `juce` `music-producer`

## GitHub Pages Setup

1. Upload to GitHub as `TizWildin-Release-Vault`.
2. Go to **Settings → Pages**.
3. Select **Deploy from branch**.
4. Select branch: `main`.
5. Select folder: `/root`.
6. Save.

Expected URL:

```text
https://garebear99.github.io/TizWildin-Release-Vault/
```

## Rights

All music, artwork, banners, visualizers, and promotional assets are owned by **TizWildin / GareBearProductionz** unless otherwise stated.

Streaming and sharing official links is allowed. Re-uploading, selling, remixing, sampling, AI training, redistributing, or claiming the works is not allowed without written permission.

This repository is a public catalog, release manifest, and promotional proof layer. It is **not** a free-use music dump.


## Release Vault Repo URL

https://github.com/GareBear99/TizWildin-Release-Vault


## Public All-Links Route

Primary public all-links / fan-link route:

https://ffm.bio/no4km87

The generated Release Vault routes now include this link across track pages, search/index pages, JSON-LD `sameAs`, `llms.txt`, and the sourced page-link graph.
