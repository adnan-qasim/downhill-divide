# How the game works

[Play Daily](https://downhilldivide.vercel.app/) · [Play Party](https://downhillparty.vercel.app/) · [Back to the showcase](../README.md)

## Daily Challenge

A shared date picks the mountain. Each route has its own line, obstacles and approach to the same finish. Time determines rank. Trick points are recorded separately, so a player can chase a fast line without having to score a trick.

```mermaid
flowchart LR
  A[Date and course] --> B[Browser simulation]
  B --> C[Recorded inputs]
  C --> D[Go API]
  D --> E[Replay verifier]
  E --> D
  D --> F[(PostgreSQL)]
  F --> G[Leaderboard and shared rides]
```

A ride can be reconstructed from its course, simulation version and input history. This keeps a replay small and lets a ghost race alongside the current rider. It also makes physics updates a compatibility problem. Change the way a wheel lands and an old recording could miss its next turn. Earlier simulation versions remain available for replay playback.

When a rider shares a run, a short ID identifies that particular recording. The leaderboard can then update independently. Older links with the ride encoded directly in the URL still work.

## Party Mode

The most important question in a close finish is which machine decides the order. Every room has one authoritative simulation. The host choice determines where it runs.

```mermaid
flowchart TD
  A[Browser clients] <-->|Lobby and signaling| B[Party service]
  A <-->|Cloud race via WebSocket| C[Server simulation]
  A <-->|Direct race via WebRTC| D[Host browser worker]
  B --> E[(Party storage)]
```

In a cloud race the server runs the race. In a player-hosted race a Web Worker on the host device runs it, and the service helps riders connect. Each device draws its own terrain and riders. A direct connection can shorten the trip for nearby friends, but network restrictions or an overloaded host can make cloud hosting the better choice.

### What makes a race feel smooth?

- **Local prediction** lets the bike respond to steering before the next network update.
- **Buffered rider positions** smooth out uneven arrivals from the network. Excess buffering makes nearby riders look farther behind, which matters during contact.
- **Separate measurements** help tell a slow frame from a late packet. Open the performance overlay with F3 or through Controls. Compare frame rate, ping, jitter and corrections while holding the course and rider count constant.

### Testing a close race

The stress test drives eight simulated riders through 6,000 steps on each of 50 circuits with hazards and items enabled. It checks that positions and speeds stay finite. A separate browser test is needed to catch a target marker hidden behind the HUD or a podium that does not fit on a phone.

| Mud hit | Frozen on mobile |
| --- | --- |
| <img src="../media/mud-1280.jpg" width="540" alt="Mud obscures the rider's view"> | <img src="../media/frost-390.jpg" width="150" alt="Frozen effect on a phone"> |

*Images are from staged browser tests.*
