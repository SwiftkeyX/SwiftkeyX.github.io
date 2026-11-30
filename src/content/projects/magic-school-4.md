---
title: Magic School 4
order: 1
kind: Personal project · Auto-chess · Unity 6 (URP 2D, UI Toolkit)
tagline: An auto-chess game. Buy heroes, place them on a hex board, then watch them fight on their own. I built the combat loop and the skill system that all 41 heroes' skills are built from.
tech: [Unity 6, C#, UI Toolkit, Assembly definitions, A* on hex grid, State machine, ScriptableObjects]
highlightsTitle: What I built technically
highlights:
  - Combat loop — auto-attacks on an attack-speed cooldown, an active skill when mana caps, and passives that react to what happens in the fight.
  - Hex movement — a hero picks the nearest enemy by steps, asks A* for one step, decides whether to take it, then reserves the hex and walks.
  - Skill system — every hero's skill is its own class, built from shared parts (projectiles, AOEs, moves, buffs) played in a named order.
why:
  lead: "It's a working base for a PvE auto-chess."
  points:
    - The hex movement is iterated enough that it was working correctly most of the time.
    - The skill system is reusable so a new hero is one new class built from existing parts, so heroes are quick to make.
    - The skill system is also flexible so it’s easy to make a hero skill different from existing one which is essential for making a auto-chess not feel redundant.
itch: https://switftkeyx.itch.io/magicschool4
github: https://github.com/SwiftkeyX/Magic-School-4
itchUploadId: "20926535"
clip: /media/ms4-battle.mp4
poster: /media/ms4-battle.jpg
accent: "#3c4a8a"
---

> Some heroes in the examples below aren't in the [playable version](https://switftkeyx.itch.io/magicschool4).

## What the skill system can do

Ten heroes, each showing one thing the system can do. Click a name for the code.

<div class="hero-grid">
<div class="hero-cell">
<p class="hero-name"><a href="https://github.com/SwiftkeyX/Magic-School-4/blob/bf8234d/Assets/Scripts/Skills/Library/Build/KnightSkill.cs"><b>Knight</b></a></p>
<img src="/media/ms4-skill-knight.gif" alt="Knight: Leaps into the densest enemies and stuns everyone where he lands." loading="lazy" width="640" height="360">
<p>Leaps into the densest enemies and stuns everyone where he lands.</p>
</div>
<div class="hero-cell">
<p class="hero-name"><a href="https://github.com/SwiftkeyX/Magic-School-4/blob/bf8234d/Assets/Scripts/Skills/Library/Build/ShieldKnightSkill.cs"><b>Shield Knight</b></a></p>
<img src="/media/ms4-skill-shieldknight.gif" alt="Shield Knight: Braces, then slams the ground when the brace ends." loading="lazy" width="640" height="360">
<p>Braces, then slams the ground when the brace ends.</p>
</div>
<div class="hero-cell">
<p class="hero-name"><a href="https://github.com/SwiftkeyX/Magic-School-4/blob/bf8234d/Assets/Scripts/Skills/Library/Build/CentaurSkill.cs"><b>Centaur</b></a></p>
<img src="/media/ms4-skill-centaur.gif" alt="Centaur: The hitbox rides along with the charge, hitting everyone on the way." loading="lazy" width="640" height="360">
<p>The hitbox rides along with the charge, hitting everyone on the way.</p>
</div>
<div class="hero-cell">
<p class="hero-name"><a href="https://github.com/SwiftkeyX/Magic-School-4/blob/bf8234d/Assets/Scripts/Skills/Library/Build/RogueSkill.cs"><b>Rogue</b></a></p>
<img src="/media/ms4-skill-rogue.gif" alt="Rogue: Dash to a random side, then charge the enemy line. Three times." loading="lazy" width="640" height="360">
<p>Dash to a random side, then charge the enemy line. Three times.</p>
</div>
<div class="hero-cell">
<p class="hero-name"><a href="https://github.com/SwiftkeyX/Magic-School-4/blob/bf8234d/Assets/Scripts/Skills/Library/Build/FencerSkill.cs"><b>Fencer</b></a></p>
<img src="/media/ms4-skill-fencer.gif" alt="Fencer: Vanishes and strikes the closest enemy: 3 hits, +1 per 10% crit." loading="lazy" width="640" height="360">
<p>Vanishes and strikes the closest enemy: 3 hits, +1 per 10% crit.</p>
</div>
<div class="hero-cell">
<p class="hero-name"><a href="https://github.com/SwiftkeyX/Magic-School-4/blob/bf8234d/Assets/Scripts/Skills/Library/Build/WerewolfSkill.cs"><b>Werewolf</b></a></p>
<img src="/media/ms4-skill-werewolf.gif" alt="Werewolf: Transformed, his auto attack is a combo: box, triangle, circle." loading="lazy" width="640" height="360">
<p>Transformed, his auto attack is a combo: box, triangle, circle.</p>
</div>
<div class="hero-cell">
<p class="hero-name"><a href="https://github.com/SwiftkeyX/Magic-School-4/blob/bf8234d/Assets/Scripts/Skills/Library/Build/GoblinArcherSkill.cs"><b>Goblin Archer</b></a></p>
<img src="/media/ms4-skill-goblinarcher.gif" alt="Goblin Archer: Each auto attack picks a new random enemy, no repeats." loading="lazy" width="640" height="360">
<p>Each auto attack picks a new random enemy, no repeats.</p>
</div>
<div class="hero-cell">
<p class="hero-name"><a href="https://github.com/SwiftkeyX/Magic-School-4/blob/32f6a40/Assets/Scripts/Skills/Library/Build/TrollSkill.cs"><b>Troll</b></a></p>
<img src="/media/ms4-skill-troll.gif" alt="Troll: When an ally on his mark kills an enemy, he gains bonus health and heals." loading="lazy" width="640" height="360">
<p>When an ally on his mark kills an enemy, he gains bonus health and heals.</p>
</div>
<div class="hero-cell">
<p class="hero-name"><a href="https://github.com/SwiftkeyX/Magic-School-4/blob/bf8234d/Assets/Scripts/Skills/Library/Build/BigSlimeSkill.cs"><b>Big Slime</b></a></p>
<img src="/media/ms4-skill-bigslime.gif" alt="Big Slime: Splits into Small Slimes when he dies." loading="lazy" width="640" height="360">
<p>Splits into Small Slimes when he dies.</p>
</div>
<div class="hero-cell">
<p class="hero-name"><a href="https://github.com/SwiftkeyX/Magic-School-4/blob/bf8234d/Assets/Scripts/Skills/Library/Build/ImpSkill.cs"><b>Imp</b></a></p>
<img src="/media/ms4-skill-imp.gif" alt="Imp: Gains attack speed whenever an enemy takes a burn tick." loading="lazy" width="640" height="360">
<p>Gains attack speed whenever an enemy takes a burn tick.</p>
</div>
</div>

## Background

In an auto-chess game the player never presses "cast". Heroes fight on their own, so every skill has to
describe **when** it fires, **what** it spawns, **who** it hits and **what happens next**, all without any
input. With 41 heroes, writing each skill as its own hand-written MonoBehaviour would mean 41
copies of the same targeting, timing and damage code.

So I split a skill into small reusable parts and made each hero's skill a class that puts those parts together.

## How a skill is put together

Every hero's skill is a class that inherits from **`SkillDefinition`**. It is built from **parts**: each part
says what it spawns, where it starts, where it aims, and what it does to whoever it touches.

A **flow** puts the parts in order with named slots: **`onStart`**, then **`onHit`** when it hits or
**`onExpired`** when it ends. When something happens in the fight, such as mana filling up or an enemy dying,
the hero calls a **hook** on its skill, and each skill overrides only the hooks it needs.

<a class="btn" href="/projects/magic-school-4/skill-system/">How a skill is put together, step by step →</a>

## Hex movement

How a hero moves across the hex board during a fight: pick a target, ask A\* for one step, decide whether to take it, then reserve and walk.

**One-line version:** pick the nearest enemy by steps → A\* gives one step around anything reserved → take it, unless an enemy is coming to you or it's a detour worth waiting a moment for → reserve the hex → slide there → ask again.

<a class="btn" href="/projects/magic-school-4/pathfinding/">How the A* pathfinding works, step by step →</a>
