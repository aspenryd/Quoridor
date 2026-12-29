# Quoridor

A mobile-responsive static web implementation of the classic 2-player strategy board game **Quoridor**.

**Play live:** https://aspenryd.github.io/Quoridor/

## Features
- **Full 2-player Quoridor rules:** 9×9 board, 10 walls per player, straight jumping over an adjacent opponent, diagonal sidestepping when straight jumping is blocked, wall overlap/crossing rejection, and BFS pathfinding to guarantee both players always keep an open path to their goal row.
- **Named AI Opponents** (selectable independently for Player 1 and Player 2):
  - **AI-Sam (Casual):** Forgiving runner with occasional light wall play.
  - **AI-Paul (Tactician):** Iterative-deepening alpha-beta search (up to depth 3) with dynamic wall conservation, edge-anchored detours, and anti-repetition guard.
  - **AI-Lisa (Master):** Deeper iterative-deepening alpha-beta search (up to depth 4) with a transposition table, pawn mobility and edge-trap pressure evaluation, jump-threat awareness, and tactical counter-walls.
  - **AI-Ellen (8-ply · Very Wall-Conservative):** Deep iterative-deepening alpha-beta search (up to 8 ply) with killer-move ordering, selective deep-ply pruning, ultra-conservative wall valuation, and a verified Quoridor **opening book** (**Center Rush**, **Standard**, **Shiller**, **Ala**, and **Tempo Sidestep** — with automatic fallback to 8-ply search if the opponent deviates).
- **Natural Replay Variety:** Score-band softmax selection and light tie-breaking jitter keep repeated matches distinct without blundering winning lines or immediate wins.
- **AI vs. AI & Mobile-First UI:** Pit any pair of AIs against each other with Pause/Resume, live thinking indicator, depth/book/timing telemetry, responsive board scaling, touch-friendly wall preview/confirmation, Undo, Restart, Rules & AIs modal, and synthesized sound effects with Mute toggle.

## Controls
- **Move mode (`M`):** Click/tap a highlighted square to move your pawn.
- **Horizontal / Vertical Wall mode (`H` / `V`):** Hover (desktop) or tap (mobile) a groove intersection to preview a wall; click or tap again/confirm to place it.
- **Undo (`U` or `Ctrl+Z`):** Step back.
- **Restart (`R`):** Start a fresh match.

No build step required—host directly with GitHub Pages from the `main` branch root.
