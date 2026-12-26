---
title: AI for Horror Games
summary: "Active · a Neovim plugin to manage building projects."
weight: 3
---

Monster AI for Roblox horror games that patrols the map, listens for noises and hunts players down.
## The inspiration

One of the main reasons I started developing on Roblox was **The Mimic**, a horror game about four beasts created by an evil god in 1621 and sealed across Japan by samurai, until the seals weaken centuries later.
The game has 4 "books" with 4 chapters each, each book tells a story about how one of the beasts breaks free in the modern world and tries to destroy it while the player tries to stop them.
| Book | Beast | Status (December 2026) |
|---|---|---|
| 1. Control | Kintoru | 4 chapters |
| 2. Jealousy | Enzukai | 4 chapters |
| 3. Rage | Netamo | Only Chapter 1 released |
| 4. Rebirth | Yuma | Not started |

What caught my attention was its monster AI. At first it was simple: patrol the map, chase any player it found, and stop only after killing them, losing them or seeing them reach a safe zone. Later the developers added the ability to hear footsteps, open doors, smart anti-stuck and much more. Later, they also added more unique types of AI to the game.

I wanted to build my own, and I've made many versions since.

## The private version

### Patrol and hearing

- Patrols fixed waypoints around the map.
- Hears footsteps and doors opening.

### Anti-stuck

1. If the NPC stays idle for a while, it drops its path and heads to another waypoint.
2. If that fails, it teleports to a random waypoint.

### Chasing

- Keeps a list of the players it has seen within the chase radius and targets the nearest one.
- If the target dies, escapes or reaches a safe zone, it switches to another nearby player on the list.
- If the target leaves the radius, it walks to their last known position with **sharper hearing**, chasing nearby sounds as if they were the target.

## Showcases

{{< youtube dZ-vsRBt7fk >}}

{{< youtube GEJ39Jy06Uk >}}

{{< youtube 1WmXd4Jndh8 >}}

## The public version

I also released a simpler version. I made this setup tutorial some years ago:

{{< youtube 3oclhNOi5jA >}}

### Games using it

- [Lost in the Desert](https://www.roblox.com/es/games/129954712894461/Lost-in-the-Desert-Abu-Fanous)
- [Forsaken - Horror](https://www.roblox.com/games/8703553621/Forsaken)
