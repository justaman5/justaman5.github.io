---
title: Titan Rebellion
---

<style>
  .cover { display: block; width: 100%; border-radius: 16px; margin: 1rem 0; }
  .gallery { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1rem; margin: 1rem 0; }
  .gallery figure { margin: 0; }
  .gallery img { width: 100%; aspect-ratio: 16 / 9; object-fit: contain; border: 1px solid #8884; border-radius: 12px; }
  .gallery figcaption { text-align: center; font-size: .9rem; opacity: .7; }
  .clip { display: block; width: 100%; border-radius: 12px; margin: 1rem 0; }
</style>

<img src="/projects/images/titan-logo.jpg" alt="Titan Rebellion logo" class="cover">

A round-based **Roblox** game inspired by **Attack on Titan**, made by my friend **SynnH**.

## The game

Two teams face each other every round:

- **Soldiers** complete a mission around or outside the **Walls** while fighting Titans.
- **Warriors** fake Soldiers, secretly turn into Titans and try to sabotage the Soilders.

I helped for a few months during September 2025 to January 2026 and then left to move on from Roblox development and focus on learning other things outside Roblox.

## What I made

My main work (DataStores and networking) has little to show on screen, so here are the visual parts.

{{< callout type="info" >}}
Some of this is early-stage work and not final.
{{< /callout >}}

### User interface

UI I made or reworked:

<div class="gallery">
  <figure><img src="/projects/images/ui_quickmenu.jpg" alt="Quick menu"><figcaption>Quick menu</figcaption></figure>
  <figure><img src="/projects/images/ui_selection.jpg" alt="Titan selection (Warriors)"><figcaption>Titan selection (Warriors)</figcaption></figure>
  <figure><img src="/projects/images/ui_soilders.jpg" alt="Soldiers intro"><figcaption>Soldiers intro</figcaption></figure>
  <figure><img src="/projects/images/ui_warriors.jpg" alt="Warriors intro"><figcaption>Warriors intro</figcaption></figure>
</div>

Some UI showcase, recorded by my friend:

<video controls preload="metadata" class="clip">
  <source src="/projects/videos/ui_video.mp4" type="video/mp4">
</video>

### Horse system

A horse system inspired by [this YouTube video](https://www.youtube.com/watch?v=JsrM3M3L1oA). Recorded by my friend.

<video controls preload="metadata" class="clip">
  <source src="/projects/videos/horse.mp4" type="video/mp4">
</video>

### Location markers

Based on the code from [this DevForum post](https://devforum.roblox.com/t/location-marker-system/1586885), which I modified to be more dynamic and easier to use.

<video controls preload="metadata" class="clip">
  <source src="/projects/videos/markers.mp4" type="video/mp4">
</video>

The trees appearing and disappearing in the background are a separate object culling system that I made for the game aswell, since Roblox's built-in options were limited at the time. I later scrapped it because of performance problems I couldn't fix within the engine's limits.

### Admin console (Cmdr)

A command line for development, testing and admin tasks. The UI and framework come from [Cmdr](https://github.com/evaera/Cmdr). I configured it, modified parts of its code and UI, and added custom commands.

<video controls preload="metadata" class="clip">
  <source src="/projects/videos/cmdr.mp4" type="video/mp4">
</video>

### Client-side tweens

A system to animate objects with **TweenService** while saving network traffic:

1. The server asks all players to move a part.
2. Each player animates it on their own machine.
3. The server estimates when it will finish, then moves the part to its final position.

This avoids constantly sending position updates from the server to every player.

<video controls preload="metadata" class="clip">
  <source src="/projects/videos/client_tweens.mp4" type="video/mp4">
</video>

The idea comes from [this YouTube video](https://www.youtube.com/watch?v=ZJnMimf9n5Y). I added stop, pause, resume and non-linear movement.

## What I learned

This was my first project using external tools: **Visual Studio Code** for editing, **GitHub** for version control and [Rojo](https://rojo.space/) to sync local files with Roblox Studio.
