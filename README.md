# Contra Force (NES) @ 60 FPS

A modified version of the NES game *Contra Force (USA)* with **running @ 60 fps**. The most time-critical parts
were rewritten in 6502 assembly with the help of AI. The game itself is the same: same movement, enemies, difficulty, picture and sound. One bug
of the original was corrected, and the title screen now lets you **choose the stage to start from** and an **EASY** mode with
slower enemy bullets.

## Choosing the stage

The title screen shows `STAGE 1`, next to the difficulty. **Right** or **up** goes to the next stage, **left** or **down** to the previous one, with either
controller. Then start a game with 1 or 2 players as usual.

## EASY and NORMAL

**SELECT** on the title screen switches between `NORMAL` and `EASY`, with either controller. The game starts with `NORMAL` after power on
and reset.

- **NORMAL:** the difficulty of the original.
- **EASY:** everything the enemies and bosses fire (bullets, rockets, grenades) flies at **half speed**, on the same path and just as far.
  The players' own shots and everything else are as fast as in NORMAL.

## Original and current version

Contra Force is written for 60 updates per second, but the original hardly ever gets there: when an update takes longer
than a frame, a whole frame is dropped.

| | Original | Current version |
|---|---|---|
| Dropped frames, 1 player | 40% | **0%** (0 of 12,720) |
| Dropped frames, 2 players | 50% | **0.003%** (1 of 38,160) |
| Processor cycles per update, average | 37,041 | **16,885** (54% less) |
| Dropped frames, complete fight with boss 3 | 48%, 2 players 56% | **0%** |
| Dropped frames, complete fight with boss 5 | 41%, 2 players 51% | **0%** |

A longer and harder test still finds a few dropped frames: 1 of 122,641 with 1 player and 22 of 367,945 (0.006%) with 2.

A frame has about 29,780 cycles. The game therefore **feels faster** than the original: it now runs at the speed it was
made for.

## What changed

- **One picture in advance:** when an update takes too long, a picture that was finished earlier is shown. Only several
  long updates in a row still cause slowdown.
- **Nothing is drawn twice:** background and status bar are only drawn when they have changed.
- **Code in cartridge RAM:** the busiest routines are always reachable, without switching banks.
- **Bank switching:** faster and less often. The ROM is 256 KB instead of 128 KB, to make room for tables.
- **Map checks and scrolling:** the ground and the new background tiles come straight from tables.
- **Sprites:** drawn from pictures that were unpacked beforehand. The most used ones are program code.
- **Bosses of stages 3 and 5:** their split screens use all of these shortcuts too.
- **Rows and columns of the background:** drawn in less than half the time.
- **Movement, collisions, controllers and sound:** shorter code with the same results.
- **A bug of the original, corrected:** after the boss of stage 3, the closing scene could go on forever (mostly with 2
  players) or crash.

## Good to know

- **Played through by a person with 1 player** without problems. Not yet with 2 players. All other tests ran in an emulator
  that was written for them. They include complete fights against all five bosses, won with 1 and with 2 players, the change
  to every next stage and the ending.
- **Very little slowdown is left**, nearly all of it in the busiest moments with 2 players.
- **Needs 8 KB of RAM on the cartridge**, unlike the original. Emulators normally provide it for this mapper. On a real
  cartridge, the board must have it (TSROM or TKROM).
- **Controls react one frame (1/60 second) later** than in the original when nothing slows down, because of the picture in
  advance.
- The ROM uses mapper 4 (MMC3), as the original. A flash cartridge must support 256 KB PRG.

## ROM heatmap

![image](rom-heatmap.png)