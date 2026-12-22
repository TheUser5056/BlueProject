# BlueProject
An original C++17 UCI chess engine with a custom 6-bucket NNUE and context-aware search (~3200 Elo).
# BlueProject 1.0 Release

**BlueProject** is an original, open-source UCI chess engine written from scratch in C++17 by **TheUser5056**.

The entire engine—from board representation and search algorithms to NNUE inference—was coded, compiled, and tested directly on an **Honor X7c** smartphone (Snapdragon 685) via Termux, using Google Colab solely for large-scale self-play data generation and NNUE training.

## Estimated Strength
* **~3200 Elo**(only on my phone) 

## Key Features
* **Board Representation:** Hybrid `0x88` mailbox and Magic Bitboards (`uint64_t`) for fast move generation, attack detection, and Static Exchange Evaluation (SEE).
* **Evaluation (NNUE):** Custom `(768x6 -> 256)x2 -> 1` architecture featuring 6 King Buckets with horizontal mirroring, SCReLU activation, lazy accumulator updates, and ARM NEON SIMD intrinsics optimization. Includes a handcrafted evaluation fallback if no `.nnue` network is loaded.
* **Original Context-Aware Search:**
  * **Relative Score-Gap Pruning (`cpGap`):** Tracks normalized relative evaluation gains (`score - staticEval`) per piece-square (`moveCpHint`) to measure how far a quiet move trails the node's best quiet candidate, dynamically scaling LMP thresholds, Futility margins, and LMR reductions.
  * **Pressure-State Modulation (`underPressure`):** Detects defensive or critical positions (eval drops, deep deficits, or endgames) and automatically relaxes `cpGap` penalties and pruning aggressiveness to preserve tactical resilience.
  * **3-Stage Dynamic Pruning (`gameStage`):** Classifies positions into Opening, Middlegame, and Endgame (via piece count and undeveloped minor pieces) to modulate pruning margins (`STAGE_MARGIN`) and move limits (`STAGE_LMP`).
  * **Core Search Techniques:** Principal Variation Search (PVS) with Aspiration Windows, Lockless Transposition Table, Singular & Check Extensions, Null Move Pruning (with verification), ProbCut, Continuation History (1-ply & 2-ply), and Pawn-Structure Correction History.
* **Built-in Opening Book & Datagen:** Zobrist-hashed internal opening book supporting transpositions, plus a built-in multithreaded `datagen` command.

## Open-Source Assets & Training Data
All source code, network weights (`blueproject.nnue`), and the binary self-play training dataset (`.bin`) are publicly released in this repository and the [Releases](../../releases) page to support open research and reproducibility.

## UCI Options
* `Threads` (default: `2`, min: `1`, max: `256`)
* `Hash` (default: `64`, min: `1`, max: `65536` MB)
* `OwnBook` (default: `true`)
* `Move Overhead` (default: `50` ms)
* `EvalFile` (default: `blueproject_6b.nnue`)

## Building from Source

**PC (x86_64):**
```bash
g++ -std=c++17 -O3 -march=native -pthread blueengine.cpp bluesearch.cpp blueevaluate.cpp bluennue.cpp -o BlueProject
```

**Android / Termux (ARM64):**
```bash
clang++ -std=c++17 -O3 -march=armv8-a -flto -DNDEBUG -pthread blueengine.cpp bluesearch.cpp blueevaluate.cpp bluennue.cpp -o BlueProject_android_arm64
```
