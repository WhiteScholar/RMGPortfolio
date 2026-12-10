---
title: Micro Red Hood
category: game-design
summary: A small two-stage pixel-art platformer built in microStudio.
cover: /images/projects/micro-red-hood/cover.webp
date: 2026-03-22
featured: true
draft: false
pixelArt: true
role: Designer, artist, programmer
tools:
  - microStudio
itchUrl: https://redmage-gaming.itch.io/micro-red-hood
gallery:
  - image: /images/projects/micro-red-hood/stage-1.webp
    caption: Tile set testing
  - image: /images/projects/micro-red-hood/cover.webp
    caption: Stage one
  - image: /images/projects/micro-red-hood/tileset.webp
    caption: Tile set (16×16)
  - image: /images/projects/micro-red-hood/character.webp
    caption: Red Hood character sprite
---
A small platformer made in the microStudio engine, using 16×16 pixel tiles and character sprites. Red Hood has a full set of idle, walk and jump animations.

## What I did

I designed the tile sets, the character, enemy and collectible sprites. I built the levels with a mix of microStudios tile-based level editor and code: enemies and collectibles are placed programmatically. The Character design was inspired somewhat by a game I remember playing on the PS3, Journey. A hooded figure with an intricately designed cloak and scarf. Deliberately simplified for this NES like graphical design. As the project was to make a platformer after deciding on this 'Red Hood' character, I needed appropriately themed collectables. With the character being a faceless hooded figure, the idea of magic and the supernatural seemed appropriate, so I designed around that with a rune stone collectable, and a rune tablet collectable to represent extra lives. As an enemy I opted for a simple ghost that puffs out of existance when destroyed.

## Sprite work

Red Hood's idle, walk and jump animations:

![Red Hood animation frames](/images/projects/micro-red-hood/anim-player.webp)

Collectible Rune Stone:

![Gem animation frames](/images/projects/micro-red-hood/anim-gem.webp)

Collectible Rune Tablet:

![Card animation frames](/images/projects/micro-red-hood/anim-card.webp)

Enemy Ghost:

![Enemy defeat animation frames](/images/projects/micro-red-hood/anim-enemy.webp)

## What I learned

Most of my time on this project went into a test-and-tweak loop: placing every collectible in both stages by hand-entering coordinates, then playing to check where they landed. It was incredibly tedious, and it gave me a real appreciation for full-featured engines like Godot, Unity and Unreal.

While this project was fun in its current form, the tedium of the microStudio engine, the inability to see my changes without running the game etc. I've decided to rebuild the game using Godot where I can expand on the game more freely.