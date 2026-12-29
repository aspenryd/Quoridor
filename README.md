# Quoridor

A mobile-responsive static web implementation of the classic 2-player strategy board game **Quoridor**.

**Play live:** https://aspenryd.github.io/Quoridor/

## Features
- **Full 2-player Quoridor rules:** 9×9 board, 10 walls per player, straight jumping over an adjacent opponent, diagonal sidestepping when straight jumping is blocked, wall overlap/crossing rejection, and BFS pathfinding to guarantee both players always keep an open path to their goal row.
- **Human & AI modes:** Independently set Player 1 and Player 2 to Human or AI (Human vs. Human, Human vs. AI, AI vs. AI with Pause/Resume).
- **Fast client-side AI:** Selectable Easy, Medium, and Hard difficulty using BFS shortest-path distances and tactical wall evaluation.
- **Mobile-first UI:** Responsive board scaling, touch-friendly controls, live valid/invalid wall preview before placing, Undo, Restart, Rules modal, and synthesized sound effects with Mute toggle.

## Controls
- **Move mode (`M`):** Click/tap a highlighted square to move your pawn.
- **Horizontal / Vertical Wall mode (`H` / `V`):** Hover (desktop) or tap (mobile) a groove intersection to preview a wall; click or tap again/confirm to place it.
- **Undo (`U` or `Ctrl+Z`):** Step back.
- **Restart (`R`):** Start a fresh match.

No build step required—host directly with GitHub Pages from the `main` branch root.
