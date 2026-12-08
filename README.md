# Project 3: Tic Tac Toe

**Author:** Timur Zafesov

**GitHub username:** tzaf01-star

**Agent name for the tournament:**  Alpha



### Getting started

You will write a Tic Tac Toe board, an agent that plays it by searching ahead, and a tournament that plays agents against each other. Run everything from this top folder:

```bash
cargo run -- human random                   # play against a random agent, 3x3
cargo run -- human minimax                  # play against your agent, once it exists
cargo run -- minimax greedy --board walls   # your agent against Greedy, 5x5 with walls
cargo run -- tournament --board walls       # everyone against everyone
cargo run --bin arena                       # your heuristics against each other
cargo run -- --help                         # the full list of options
```

Until you write the board, every one of these stops with `not yet implemented`.

### The files

```
src/board.rs        checkpoint 1. The board: moves, apply and undo, score, game over
src/minimax.rs      checkpoint 2, then 3. Your agent
src/tournament.rs   checkpoint 3. The round robin
tests/my_tests.rs   checkpoint 1. Your tests of the board
src/bin/arena.rs    checkpoint 3. A playground for pitting heuristics against each other

src/agent.rs        the Agent trait, and FirstMove, Random, Greedy, and Human
src/game.rs         plays one game between two agents, with a clock
src/layout.rs       starting boards: bigger, with or without walls
src/player.rs       X and O
src/main.rs         the command line
tests/cp1.rs, cp2.rs, cp3.rs   the checkpoint tests
```

**Change only those five files**, plus the writeup at the bottom of this one. Your agent has to compile against our copy of everything else when it enters the tournament, so anything you change outside `minimax.rs` won't come with it. The arena is a scratch pad and isn't graded.


### Running your tests

There is one test file per checkpoint, plus your own. Run them from this top folder:

```bash
cargo test --test cp1        # the board
cargo test --test my_tests   # your tests of the board
cargo test --test cp2        # Minimax on 3x3
cargo test --test cp3        # 5x5, the heuristic, and the round robin
cargo test                   # all of them
```

Add part of a test's name to run just the matching ones: `cargo test --test cp1 undo`.

**If a test hangs**, your search is looking too far ahead. Full minimax on a 5x5 board never finishes, which is what checkpoint 3's depth limit is for. Press Ctrl-C and run the one test on its own.

## Your writeup

Answer the questions from the project handout here, under the headings below. Leave the headings where they are, and leave everything above this line alone. Answers should be about 2-3 sentences per question unless the handout says otherwise.

**Write the answers yourself.** AI can help you understand a question, but the words here have to be yours. The AI citation at the end is required: what you used, for what, and how. If you used none, say so.

### 1. Clone or undo
Cloning the board for every potential move requires additional memory allocation and computational time. Applying and undoing moves allows Minimax to reuse the same board throughout the recursive search. Cloning takes O(n²) time, whereas applying and undoing a move takes amortized O(1) time.

### 2. One trait, many agents
The Agent trait defines a common set of behaviors that different agents must implement, regardless of their individual strategies. This allows the game runner to interact with Minimax, Greedy, Random and other agents through the same interface without modifying the game runner itself.

### 3. Why `Vec<Box<dyn Agent>>`
A vector requires all its elements to have the same type and size. Since different agents may have different concrete types and sizes, Box<dyn Agent> provides uniformly sized owning handles to these agents. This allows us to store multiple agent implementations in a single vector.

### 4. How big is the tree
The number of possible move sequences grows factorially when searching the entire game. Since searching the entire game tree on a 5×5 board is computationally expensive, we limit the search depth and use a heuristic to evaluate unfinished positions.

| Board size | Depth 2 | Depth 3 | Depth 4 |
|---|---:|---:|---:|
| 5×5 | 0.000 s | 0.010 s | 0.127 s |
| 7×7 | 0.003 s | 0.081 s | 2.690 s (forfeit) |

Number of theoretical search leaves
| Board size | Depth 2 | Depth 3 | Depth 4 |
|---|---:|---:|---:|
| 5×5 | 600 | 13,800 | 303,600 |
| 7×7 | 2,352 | 110,544 | 5,085,024 |

Increasing depth from 3 to 4 increased computation time by 12.7 times on the 5×5 board and approximately 33.2 times on the 7×7 board.

Alpha won five of the six games.

Depth 4 on the 7×7 board exceeded the one-second time limit, resulting in a forfeit.

Approximate time complexity: O(n^(2d+2)), where n is the board's side length and d is the search depth.

### 5. Your heuristic
My heuristic evaluates both completed sequences and potential scoring opportunities. It assigns positive values to X and negative values to O, allowing Minimax to consider future opportunities rather than only the current board score.

Heuristic weights
| Sequence | Weight |
|---|---:|
| Three X marks | +4 |
| Two X marks and one empty cell | +1 |
| Two O marks and one empty cell | -1 |
| Three O marks | -4 |
| Other combinations | 0 |

Arena tournament result
| Rank | Agent | Points | Wins | Draws | Losses | Win rate |
|---:|---|---:|---:|---:|---:|---:|
| 1 | mine (depth 4) | 139 | 46 | 1 | 1 | 95.8% |
| 2 | mine (depth 2) | 99 | 31 | 6 | 11 | 64.6% |
| 3 | score only (depth 4) | 58 | 15 | 13 | 20 | 31.3% |
| 4 | score only (depth 2) | 41 | 11 | 8 | 29 | 22.9% |
| 5 | Greedy | 7 | 1 | 4 | 43 | 2.1% |

### 6. Process
I initially increased the Minimax search depth from 2 to 4 independently, significantly improving the agent’s performance, before exploring additional strategies through online research, experimentation, and AI-assisted debugging.

### AI citation
I used ChatGPT to help generate implementation code, understand Minimax, develop the heuristic, implement the tournament, and clarify Git commands and project requirements.