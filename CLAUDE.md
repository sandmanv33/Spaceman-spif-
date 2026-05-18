# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

A single-file Pong game written in Python with pygame. The entire program lives in `pong.py` — there is no package layout, no module split, no test suite, no linter config, and no `requirements.txt`.

## Commands

- Install the only dependency: `pip install pygame`
- Run the game: `python pong.py`

There are no build, lint, or test commands configured. If introducing any tooling (pytest, ruff, a requirements file, etc.), it must be added from scratch rather than wired into an existing setup.

## Architecture

`pong.py` is a flat script that runs a single infinite `while True` loop after `pygame.init()`. Each iteration:

1. Drains `pygame.event.get()` and exits on `QUIT`.
2. Reads the keyboard state via `pygame.key.get_pressed()` — `W`/`S` move the left paddle, `Up`/`Down` move the right paddle. Movement is clamped against the window edges inline.
3. Advances the ball by `ball_speed_x`/`ball_speed_y`, flips `ball_speed_y` on top/bottom collision, flips `ball_speed_x` on paddle collision (`Rect.colliderect`), and re-centers the ball when it leaves the left/right edge.
4. Redraws the frame (`WINDOW.fill`, two paddles, ball ellipse, center line) and calls `pygame.display.flip()`. The frame rate is capped at 60 FPS via a `pygame.time.Clock()` instantiated each tick.

State is held in module-level globals (`left_paddle`, `right_paddle`, `ball`, the speed variables). There is no scoring, no AI, no menu, and no game-over handling — extending any of these means adding state and branches inside the main loop, not new modules.

## Conventions

- Constants (`WIDTH`, `HEIGHT`, `PADDLE_WIDTH`, colors, etc.) are `UPPER_SNAKE_CASE` at the top of the file; mutable state uses `lower_snake_case`. Follow this split when adding values.
- Positions and collisions use `pygame.Rect`; prefer `Rect` arithmetic (`.top`, `.bottom`, `.colliderect`) over manual coordinate math to stay consistent with the existing code.

## Git workflow

Active development branch for Claude sessions: `claude/add-claude-documentation-2CSRZ`. Push work there, not to `main`, unless explicitly told otherwise.
