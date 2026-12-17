# Claude-Duet-Free

Collaborative prompt canvas and multi-turn co-editing runtime for **Anthropic Duet** desktop workflows (`v17.12`)—providing side-by-side canvas synchronization, regional US/UK/EU gateway routing, and structured artifact diffs.

<p align="center">
<img width="554" height="554" alt="images1" src="https://github.com/user-attachments/assets/7a678d0f-22ab-493c-96b4-ee279317362e" />
<img width="1536" height="1024" alt="images2" src="https://github.com/user-attachments/assets/0bc68872-335c-4e2a-9a96-8dc571732354" />

## Duet Co-Editing Canvas and Session State
- **Paired revision deltas**: maintains deterministic canvas snapshots across collaborative edits in [`canvas_sync.ts`](files/src/canvas_sync.ts).
- **Turn-based lock resolution**: arbitrates simultaneous contributor edits via [`duet_session.ts`](files/src/duet_session.ts).

<p align="center">
<img width="320" height="180" alt="images3" src="https://github.com/user-attachments/assets/68169f7b-2bd8-4421-9b09-1e39d92b7ff2" />
<img width="780" height="438" alt="images4" src="https://github.com/user-attachments/assets/9a2fe6a4-e775-4571-b095-da84ac99d7e9" />

## Regional US and UK Gateway Routing
1. Automatically selects the lowest-latency US/UK/EU relay edge for long-context Duet threads inside [`region_router.ts`](files/src/region_router.ts).
2. Verify TypeScript declarations under [`files/package.json`](files/package.json).

<img width="1066" height="600" alt="images5" src="https://github.com/user-attachments/assets/7c36a17c-a22c-496b-b78b-ef61a4b8f2ec" />
<img width="739" height="415" alt="images6" src="https://github.com/user-attachments/assets/d1de62e2-e837-429c-a961-35329d6c0f08" />
