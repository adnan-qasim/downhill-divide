<div align="center">
<img src="media/dd.svg" width="128" alt="Double D route mark">

# Downhill Divide

**Two lines down the same mountain. One time to beat.**

[Play Daily Challenge](https://downhilldivide.vercel.app/) · [Race friends in Party Mode](https://downhillparty.vercel.app/) · [Changelog](CHANGELOG.md)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-14232e?logo=threedotjs) ![Go](https://img.shields.io/badge/Go-007D9C?logo=go&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-38753A?logo=nodedotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql&logoColor=white)

<img src="media/pack-run.gif" width="760" alt="A group of riders following the Timber Bowl circuit">

*Timber Bowl · in-engine preview with staged riders*
</div>

Downhill Divide is a 3D mountain bike racing game for desktop and mobile browsers. Race the clock on a shared daily mountain or line up alongside friends for a circuit championship.

## Daily Challenge

Everyone gets the same mountain each day. Pick the red or blue line, find a better braking point and chase a ghost through the next hairpin. A faster landing can be worth more than a longer jump.

| Icebreaker | Amber Crossing | Basalt Fan |
| --- | --- | --- |
| ![Icebreaker](media/icebreaker.jpg) | ![Amber Crossing](media/amber-crossing.jpg) | ![Basalt Fan](media/basalt-fan.jpg) |

The rotation includes **100 mountains and 200 routes**. Practice previous courses, compare lines and share an individual ride by link. A shared replay stays available when its rider sets a new personal best.

## Party Mode

Invite **2–8 riders** with a room code or QR code. Choose from **50 circuits**, race once or build a playlist. In Mayhem, a well-timed throw can change the order before the finish.

| Line up a throw | Championship podium |
| --- | --- |
| ![Targeting a rider](media/aim-1280.jpg) | ![Podium and final results](media/podium-1280.jpg) |

Choose **Player Hosted** for a direct connection between friends. The host needs to keep the game open. Choose **Cloud Hosted** when direct connections struggle or the lobby needs to survive a change of host.

## First ride

Open either game in a WebGL-capable browser. On desktop, pedal with **W**, steer with **A/D**, brake with **S** or **Shift**, and hold then release **Space** to jump. Press **F** to recover. On a phone, use the steering pad and touch buttons. Controls can be adjusted in-game.

## Under the hood

| Component | Technology |
| --- | --- |
| Terrain, riders and effects | TypeScript, JavaScript, Three.js, WebGL, Web Audio |
| Riding and collisions | Custom bike simulation, Rapier 3D via WebAssembly |
| Daily API and replay verification | Go, chi, pgx, Node.js |
| Multiplayer | Node.js, WebSockets, WebRTC data channels, Web Workers |
| Storage and hosting | PostgreSQL on Supabase, Vercel, Render |

[How a ride becomes a replay](docs/engineering.md#daily-challenge) · [How multiplayer stays in sync](docs/engineering.md#party-mode) · [Build history](CHANGELOG.md)

This public showcase contains game media and engineering notes. The game source is private. All rights reserved by the respective owners.
