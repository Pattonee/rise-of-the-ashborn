# 🔥 Rise of the Ashborn

A third-person **soulslike action RPG** in **Unreal Engine 5**, with a full **cel-shaded** look done in post process. The world is ruled by monsters; the last survivor of a burned village on the Isle of Valmora sets out to avenge his people.

I write the gameplay code in **C++** (93 files in the game module, plus combat and platforming variants). A 3D artist on the team makes the character, the world and all the animations. This repo is a **showcase** of the project.

![Character turnaround](images/character-turnaround.jpg)

## Systems in the game

| System | Details |
|---|---|
| **Stamina** | 100 max, regen 40/s after 0.9 s; attacks, sprint, dodge, block and climbing all spend it |
| **Dodge roll and backstep** | Roll 4.2 m in 0.6 s with i-frames from 0.05 to 0.45 s; backstep 2.2 m with i-frames from 0 to 0.25 s |
| **Sword combat** | 3-hit combo, tap for light and hold 0.25 s for charged, running / post-dodge / jumping attacks, damage traced along the blade |
| **Block and parry** | Blocks 100% from the front (75° per side), guard break with no stamina; a well-timed block opens a 0.2 s parry window, the stunned enemy takes ×3 damage from the next hit |
| **Lock-on** | Locks within 15 m and 70°, drops past 20 m or after 1.5 s out of sight, flick the stick or mouse to switch to the nearest target on that side |
| **Climbing** | Vault 45–220 cm obstacles, ledge grab, free climbing on walls tagged `Climbable` with stamina cost |
| **Bones (currency)** | Earned from enemies and pickups, half lost for good on death |
| **Bone Cross (checkpoint)** | Rest to heal, set respawn, respawn enemies and save |
| **Progression** | Experience, levels, stat points |
| **Inventory and equipment** | Data-asset items, torso/legs/feet/weapon slots, defense and bonuses, Tab menu |
| **Souls-style save** | Always automatic: bones, level, inventory, equipment, checkpoint, position, opened doors and collected items; one slot with backup |
| **Weapon draw** | No sheath: the blade forms from ash in the hand and crumbles when stowed |
| **Hood** | Goes up after 2 s crouched, drops when sprinting, drawing, taking a hit or dodging |
| **Isle of Valmora** | Tutorial island: loop from the south beach to the pier, 4 checkpoints, 22 hints, climbable tower, escape boat |

Enemy AI uses **StateTree + EQS**. Player turning works like Elden Ring: free camera without lock-on, strafing with it.

## Cel shading

Two-tone light and shadow with a shadow tint per mesh group, real cast shadows and an outline on characters, all in a post-process material. Eyes and highlights follow the main light through a Material Parameter Collection.

![Cel shading](images/cel-shading.jpg)

![Faces](images/character-faces.jpg)

## Tech

Unreal Engine 5 · C++ · Blueprints · Enhanced Input · StateTree + EQS · Niagara · post-process materials

## Source code

The source code is private. This page shows what the project does.
Want something like this for your server or project? I build custom ones on commission: [pattideveloping.web.app](https://pattideveloping.web.app)

---

Made by **Stefano Patti** · Character art and animation by the team's 3D artist · Commissions open: [pattideveloping.web.app](https://pattideveloping.web.app)
