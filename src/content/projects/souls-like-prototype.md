---
title: Souls-like Combat Prototype
order: 2
kind: Personal project · 3D action · Unity
tagline: A 3D boss fight where the boss decides what to do with a behaviour tree, and attacks with a state machine.
tech: [Unity, C#, Behaviour tree, Finite state machine, ScriptableObjects, Animation events]
highlights:
  - Boss AI — the boss decides what to do with a behaviour tree, and attacks with a state machine.
  - Self-made 3D animation — I made all the boss animation in Blender, e.g. idle, walk, strafe and attack.
  - Attack combos as data — each attack is a ScriptableObject with its own turn window, chain window and next attacks. A new combo needs no new code.
  - Animation-driven hitboxes — events inside the attack animations switch the weapon's hitbox on and off.
why:
  points:
    - I can build complex enemy AI, like the bosses in souls-like games.
    - "I can work with 3D animation: I create it in Blender, export it to Unity, and implement it in a real game."
itch: https://switftkeyx.itch.io/souls-like-prototype
github: https://github.com/SwiftkeyX/Game-Project-Elden-Ring-Inspired
itchUploadId: "19072122"
accent: "#5a2e2a"
---

## How the pieces fit

1. **See:** the boss checks whether it can see the player.
2. **Decide:** the behaviour tree picks a tactic: retreat, attack, chase or circle.
3. **Commit:** to attack, the tree hands over the control to a state machine, which plays a attack combo. The tree stays locked until the combo ends, so it can't cancel a swing halfway.
4. **Hit:** events inside the attack animations switch the weapon's hitbox on and off.

## How the boss decides: the behaviour tree

<figure class="diagram">
<svg viewBox="0 0 760 350" role="img" aria-labelledby="slbt-t">
<title id="slbt-t">Behaviour tree: Root leads to First that works, which tries All in order and then Idle. All in order runs See player, then a second First that works with Retreat, Melee, Ranged, Chase and Circle.</title>
<defs><marker id="slbt" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="arrow" d="M0 0L10 5L0 10z"/></marker></defs>
<path class="edge" d="M380 48 V82" marker-end="url(#slbt)"/>
<path class="edge" d="M380 120 V137 H265 V154" marker-end="url(#slbt)"/>
<path class="edge" d="M380 120 V137 H545 V154" marker-end="url(#slbt)"/>
<path class="edge" d="M265 192 V209 H150 V226" marker-end="url(#slbt)"/>
<path class="edge" d="M265 192 V209 H380 V226" marker-end="url(#slbt)"/>
<path class="edge" d="M380 264 V282 H80 V300" marker-end="url(#slbt)"/>
<path class="edge" d="M380 264 V282 H230 V300" marker-end="url(#slbt)"/>
<path class="edge" d="M380 264 V300" marker-end="url(#slbt)"/>
<path class="edge" d="M380 264 V282 H530 V300" marker-end="url(#slbt)"/>
<path class="edge" d="M380 264 V282 H680 V300" marker-end="url(#slbt)"/>
<rect class="box hl" x="325" y="10" width="110" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="380" y="34">Root</text>
<rect class="box" x="305" y="82" width="150" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="380" y="106">First that works</text>
<rect class="box" x="200" y="154" width="130" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="265" y="178">All in order</text>
<rect class="box" x="490" y="154" width="110" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="545" y="178">Idle</text>
<rect class="box" x="90" y="226" width="120" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="150" y="250">See player?</text>
<rect class="box" x="305" y="226" width="150" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="380" y="250">First that works</text>
<rect class="box" x="20" y="300" width="120" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="80" y="324">Retreat</text>
<rect class="box" x="170" y="300" width="120" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="230" y="324">Melee</text>
<rect class="box" x="320" y="300" width="120" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="380" y="324">Ranged</text>
<rect class="box" x="470" y="300" width="120" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="530" y="324">Chase</text>
<rect class="box" x="620" y="300" width="120" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="680" y="324">Circle</text>
</svg>
<figcaption>Read it top to bottom, left to right.</figcaption>
</figure>

A behaviour tree is a list of choices that the boss checks again and again. Each node answers "that worked" or "that didn't work", and the node above it uses that answer to decide what to do next.

### The nodes that control the order

- **Root:** where every check starts.
- **First that works (Selector):** tries its children from left to right and stops at the first child that works.
- **All in order (Sequence):** runs its children from left to right and stops if one child doesn't work.
- **See player?:** works if the player is close enough and nothing blocks the view. If not, the boss falls back to Idle.

### The nodes that do something

The boss has a mood, either **aggressive** or **cautious**. Some of these nodes depend on it.

- **Retreat:** every 8 seconds, there's a 30% chance that the boss turns cautious. Otherwise it turns aggressive. If it turned cautious and the player is in melee range, it jumps back.
- **Melee:** needs the player in melee range. An aggressive boss starts a melee combo. A cautious one circles the player.
- **Ranged:** needs the player within 8 m, and can be picked once every 17 seconds. An aggressive boss starts a ranged attack. A cautious one circles the player.
- **Chase:** an aggressive boss walks to the player.
- **Circle:** the fallback. It always works, and the boss strafes left or right around the player.
- **Idle:** the boss stands still.

### Interrupt

Boss getting hit always makes the boss aggressive. Visually the boss will start the attack back immediately.

## How the boss attacks: the state machine

<figure class="diagram">
<svg viewBox="0 0 760 390" role="img" aria-labelledby="slfs-t">
<title id="slfs-t">State machine: Melee leads to SideSwing 1, UpperSwing 1, UpperSwing 3 solo or DashAttack. SideSwing 1 chains to 2 and 3. UpperSwing 1 chains to 2a then 3, or 2b then 2c. Ranged leads to JumpSwing. Retreat leads to RetreatJump.</title>
<defs><marker id="slfs" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="arrow" d="M0 0L10 5L0 10z"/></marker></defs>
<path class="edge" d="M100 143 H130 V29 H160" marker-end="url(#slfs)"/>
<path class="edge" d="M100 143 H130 V117 H160" marker-end="url(#slfs)"/>
<path class="edge" d="M100 143 H130 V189 H160" marker-end="url(#slfs)"/>
<path class="edge" d="M100 143 H130 V245 H160" marker-end="url(#slfs)"/>
<path class="edge" d="M320 29 H380" marker-end="url(#slfs)"/>
<path class="edge" d="M540 29 H590" marker-end="url(#slfs)"/>
<path class="edge" d="M320 117 H350 V91 H380" marker-end="url(#slfs)"/>
<path class="edge" d="M320 117 H350 V143 H380" marker-end="url(#slfs)"/>
<path class="edge" d="M540 91 H590" marker-end="url(#slfs)"/>
<path class="edge" d="M540 143 H590" marker-end="url(#slfs)"/>
<path class="edge" d="M100 311 H160" marker-end="url(#slfs)"/>
<path class="edge" d="M100 363 H160" marker-end="url(#slfs)"/>
<rect class="box hl" x="10" y="124" width="90" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="55" y="148">Melee</text>
<rect class="box hl" x="10" y="292" width="90" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="55" y="316">Ranged</text>
<rect class="box hl" x="10" y="344" width="90" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="55" y="368">Retreat</text>
<rect class="box" x="160" y="10" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="240" y="34">SideSwing 1</text>
<rect class="box" x="380" y="10" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="460" y="34">SideSwing 2</text>
<rect class="box" x="590" y="10" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="670" y="34">SideSwing 3</text>
<rect class="box" x="160" y="98" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="240" y="122">UpperSwing 1</text>
<rect class="box" x="380" y="72" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="460" y="96">UpperSwing 2a</text>
<rect class="box" x="590" y="72" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="670" y="96">UpperSwing 3</text>
<rect class="box" x="380" y="124" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="460" y="148">UpperSwing 2b</text>
<rect class="box" x="590" y="124" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="670" y="148">UpperSwing 2c</text>
<rect class="box" x="160" y="170" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="240" y="194">UpperSwing 3 solo</text>
<rect class="box" x="160" y="226" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="240" y="250">DashAttack</text>
<rect class="box" x="160" y="292" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="240" y="316">JumpSwing</text>
<rect class="box" x="160" y="344" width="160" height="38" rx="8"/>
<text class="t" text-anchor="middle" x="240" y="368">RetreatJump</text>
</svg>
<figcaption>Each box is one attack. An arrow points to what can come next.</figcaption>
</figure>

A state machine is always in exactly one state. Here, each state is one attack.

### The nodes

- **Melee, Ranged, Retreat:** where a state machine starts. The behaviour tree picks one of the three node. If that node have several choices, the next node is random.
- **Continue to next node:** Some node has a chain window near its end of the animation. For attack node, if the player is still in melee range during that window, the boss continue to the next attack node.

## How does behaviour tree and state machine work together?

<figure>
<img class="shot" src="/media/boss-handover.png" alt="Four panels: the behaviour tree picks Melee, hands control to the state machine, is locked while the state machine plays the attacks, then gets control back and loops from the start." loading="lazy" width="2448" height="1140">
</figure>

- Behaviour tree pick what to do: attack, retreat, chase, circle, idle.
- If one of the \[Melee, Ranged, Retreat\] node was picked and have a correct mood, hand control to state machine.
- Then, behaviour tree lock itself from running during that duration so the behaviour tree doesn’t pick a new decision while the state machine is already running.
- State machine play the animation to the end and there’s no next node available. Then, hand over the control back to behaviour tree. Lastly, loop from start.

## Inside one attack: SideSwing 1

The node is scriptable object: Time runs from 0 (start of the animation) to 1 (end).

| Time | Window | What it means |
| --- | --- | --- |
| 0.36 – 0.43 | Turn | The boss can still turn toward the player |
| 0.45 – 0.47 | Hit | The weapon's hitbox is on |
| 0.64 – 1.00 | Chain | The boss may move on to the next attack |

- While the boss is playing animation, if he is in turn window, he’ll also rotate his front toward the player too. Else the player will able to dodge the attack just by walking in circle around the boss.
- Hitbox only turn on when the impact point of the animation is played. So the hitbox window is short. Impact point is when the attack visually hit the player.
- Each node has a chain window near its end of the animation. For attack node, if the player is still in melee range during that window, the boss continue to the next attack node.

Turn window and chain window live in SO but the hitbox window live in animation event.

<div class="hero-grid clip-row">
<div class="hero-cell">
<img src="/media/boss-turn-window.gif" alt="Turn window: the boss turns toward the player." loading="lazy" width="720" height="405">
<p>Turn window: the boss turns toward the player.</p>
</div>
<div class="hero-cell">
<img src="/media/boss-hitbox.gif" alt="Hit window: the hitbox (red) is on for about 0.1 s." loading="lazy" width="720" height="405">
<p>Hit window: the hitbox (red) is on for about 0.1 s.</p>
</div>
<div class="hero-cell">
<img src="/media/boss-chain.gif" alt="Chain window (yellow): SideSwing 1 chains into 2, then 3." loading="lazy" width="720" height="405">
<p>Chain window (yellow): SideSwing 1 chains into 2, then 3.</p>
</div>
</div>
