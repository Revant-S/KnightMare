# Building KnightMare: from perft to a Lichess bot that kept losing

KnightMare is a chess engine I wrote in C++ to learn how engines work. This is the story of how it went from generating moves, to playing, to getting beaten 48 times on Lichess, and what I changed after that. The numbers are real. Where I'm guessing, I say so.

## The board

The board is a set of bitboards: one 64-bit integer per piece type per colour, so `bitboards[WHITE][KNIGHT]` has a bit set for every white knight. Three more bitboards hold white, black and all occupied squares. Next to that sits a mailbox array, where `mailBox[square]` tells you what is on a square without scanning twelve bitboards.

Knight, king and pawn attacks never change, so they are computed once at startup and stored in tables indexed by square.

## Move generation and perft

Move generation came first and took the longest. I generate pseudo-legal moves (moves that ignore whether your own king ends up in check) and then filter them. The first version of the filter was simple: make the move, check if the king is attacked, undo the move. Correct, but slow, and it matters later.

The only way to know a move generator is right is perft: count every position reachable at depth N and compare with the published numbers. KnightMare passes the standard suites:

| Position | Depth | Nodes |
|---|---|---|
| Starting position | 6 | 119,060,324 |
| Kiwipete | 5 | 193,690,690 |
| Position 3 | 5 | 674,624 |
| Position 4 | 4 | 422,333 |
| Position 5 | 4 | 2,103,487 |

Kiwipete is the one that hurts. It is built to break castling, en passant and promotion code, and it broke mine several times. I wrote a small tool that pipes positions to a local Stockfish and compares per-move node counts, so a wrong total could be narrowed down to one move at depth 1.

Perft also caught a bug much later. While debugging something else I had changed the rook ray loop to stop at `nextRank < 3`, so rooks and queens could not see past the third rank. It shipped in a commit. The engine still played "legal" chess (it just thought rooks were very short-sighted), and perft found it in seconds once I ran it again. Run perft after every change to move generation. Every one.

## The first search, and two embarrassing bugs

The first search was plain minimax. It played badly, and for a long time I blamed the evaluation. The real reasons were dumber:

1. The search never switched sides after making a move. `makeMove` does not toggle the side to move; perft did it by hand and the search did not. So every ply was searched as if the same player moved twice.
2. The piece-square tables are written the way you read a board, rank 8 at the top. White was reading them with the raw square index, which is upside down. White pawns on their starting rank were getting the +50 meant for pawns about to promote.

There was also an endgame check that added up material including the king's 1,000,000 value, so it never fired.

## Search

The search now is a fairly standard alpha-beta engine:

- Iterative deepening: search depth 1, then 2, then 3, until time runs out. Each iteration's best move is searched first in the next one.
- A transposition table keyed by a Zobrist hash. The hash is updated incrementally in `placePiece` and `removePiece`, plus castling rights, the en passant file and side to move. I checked it against a full recompute on 7 million positions before trusting it.
- Quiescence search at the leaves, so the engine does not stop in the middle of a capture sequence and misjudge the position.
- Move ordering: transposition table move first, then captures sorted by most valuable victim and least valuable attacker, then killer moves, then quiet moves by history score.
- Principal variation search, late move reductions, and a one-ply extension when in check.
- Draws by repetition and the fifty-move rule, tracked with a history of position hashes.

## Evaluation

The evaluation is hand-written and tapered: every term has a middlegame and an endgame value, blended by how much material is left. It covers material, piece-square tables, doubled, isolated and passed pawns, mobility (squares a piece can reach that are not covered by enemy pawns), rooks on open files and the seventh rank, a pawn shield and attackers near the king, and a mop-up term that pushes a lone king to the edge when you are winning. It is all guessed weights. None of it is tuned yet.

## "It's strong" (it wasn't, not the way I thought)

I tested it against Stockfish with `UCI_LimitStrength`, 24 games per level at 20 seconds plus 0.2 per move:

| Stockfish setting | KnightMare score |
|---|---|
| 1500 | 23.5 / 24 |
| 2100 | 18.5 / 24 |
| 2500 | 10 / 24 |

So I told myself it was somewhere around 2300 to 2400 and put it on Lichess as a bot, running on a small Azure VM through lichess-bot.

A day later it had played 65 games: 15 wins, 2 draws, 48 losses. Blitz rating down 397, bullet down 851.

## Reading the losses

My first guess was that it was losing on time in bullet, since the engine kept only a 30 ms margin per move and network lag to Lichess is often more than that. I downloaded the games and checked. Zero time losses. Zero crashes. It finished most games with 20 to 90 seconds still on the clock. All 48 losses were checkmates, because lichess-bot had resigning turned off.

The rating drop was mostly an artefact. Its early games were against humans rated 881 to 1500, including my own test account, and beating them while the rating was provisional pushed it to about 3000. Matchmaking then paired it with bots actually rated 2750 to 3060, and the rating corrected. The part that was not an artefact: in bullet it went 1 win, 1 draw, 12 losses against bots rated only 2150 to 2300.

To find where the games went wrong I ran every loss through Stockfish at depth 14 and marked the first move that dropped the evaluation by 1.5 pawns or more from a position that was not already lost:

| What happened | Games |
|---|---|
| Slowly outplayed, no single big mistake | 29 |
| A clear blunder in the middlegame | 13 |
| A blunder by move 12 | 5 |
| A blunder in the endgame | 1 |

The blunders had a pattern. `Nxb2`, `Nxa2`, `Qxh6`, `Nxf7`, `Qxe4`, `axb4`: greedy captures where the punishment came a move or two past what the engine could see. And it could not see far. In a middlegame it reached depth 7 in three seconds, searching 150k to 300k positions a second. Bots at that level usually search millions. The slow losses are the same problem from a different angle.

So the problem was not the evaluation first. It was speed, and a search missing the standard pruning tricks.

## Making it faster

I profiled before changing anything. The baseline, a fixed depth-8 search over four test positions, took 6.35 seconds at 333k positions per second.

### Magic bitboards

Sliding pieces (rooks, bishops, queens) were the slow part of move generation: the old code walked four or eight rays per piece, found the first blocker on each and cut the ray there. Magic bitboards replace that with a lookup. For each square you take the occupied squares that could block the piece, multiply by a precomputed "magic" number, shift, and use the result as an index into a table of attack sets. One multiply, one shift, one load.

The magic numbers have to be found by trial: random sparse 64-bit numbers until one maps every blocker pattern without a bad collision. My first version searched at startup with a fixed seed. It worked, but took about half a second, around ten million attempts. Every engine I have looked at hardcodes them, so I printed the ones my search found and put them in `constants.h`. Startup went to 1 ms.

### Legality without make/unmake

The old filter made and unmade every pseudo-legal move. Now I compute two things once per position: which enemy pieces give check, and which of my pieces are pinned to my king. With those, most moves are legal by a couple of bit tests:

- A king move is legal if the target square is not attacked, computed with the king removed from the board so it cannot hide behind itself along a ray.
- A pinned piece may only move along the line through the king and the pinning piece.
- In check, a move must capture the checker or step between it and the king. In double check only the king can move.
- En passant still uses the old make/unmake test. It has a rare case where removing two pawns from the same rank exposes the king sideways, and it is not common enough to be worth special code.

### Smaller things that added up

- Every `MoveList` was constructing all 256 of its moves on creation, about 6 KB of writes, several times per node. It is now a union, so nothing is written until a move is added.
- The piece, colour and move type enums are one byte each now, which shrank `Move` and the board snapshot copied on every move.
- One-line getters like `getPieceBitBoard` lived in `Board.cpp`, so they were never inlined. They were being called 94 million times in one short search.
- Pawn structure only changes when a pawn moves or is taken, so it is cached by the pawn bitboards.

| | Before | After |
|---|---|---|
| Perft, starting position, depth 6 | 29.2 s | 1.5 s |
| Perft, Kiwipete, depth 5 | 33.5 s | 2.1 s |
| Search speed | 333k positions/s | 1.44M positions/s |

After the pawn cache the fixed-depth search visited exactly the same number of nodes as before, which is a cheap way to confirm an optimisation did not change the evaluation.

## Searching smarter

Speed buys depth. Pruning buys more.

- Null move pruning: if I could skip my turn and still be above beta, the real position is almost certainly good enough, so cut it off after a shallow search. Skipped when in check or with only pawns left, where zugzwang makes passing a bad assumption.
- Reverse futility pruning: near the leaves, if the static evaluation is far above beta, return early.
- Static exchange evaluation: play out every capture on one square, cheapest attacker first, and see who comes out ahead. Losing captures are dropped from quiescence search and sorted last everywhere else. This is the thing that should stop `Nxa2`-style grabs.
- In quiescence search, when in check, search every evasion instead of "standing pat" on the static evaluation.
- Aspiration windows: from depth 5, search a narrow window around the previous score and only widen it if the result falls outside.

Static exchange evaluation had a bug worth describing. I copied the early-exit test from the Chess Programming Wiki, and three of my eight test positions came out wrong. That shortcut only keeps the sign of the answer right (good capture or bad capture), not its value, and I was using the value for move ordering. Capture chains are at most 32 long, so I dropped the shortcut.

The same depth-8 test that took 6.35 seconds at the start now takes 0.29 seconds.

## Did it help

I played the new version against the one running on Lichess with fastchess, at 10 seconds plus 0.1 per move, using an SPRT test (it stops once the result is statistically clear). One thing I learned here: my old test setup started every game from the initial position, and two nearly deterministic engines just replay the same few games. I generated 300 opening positions from random moves and kept the ones Stockfish rated within half a pawn.

Result after 154 games: 146 wins, 6 draws, 2 losses. That is about +590 Elo, with an error margin of plus or minus 154. It is a number against its own previous version, not against the Lichess pool, and self-play gaps are always bigger than gaps against other engines. I have not seen it play on Lichess yet.

## Next: NNUE

The next big step is replacing the hand-written evaluation with NNUE, the small neural network that Stockfish and most strong engines use now. Every weight in my current evaluation is a guess, and tuning guesses only goes so far. A network learns the weights from millions of positions instead.

NNUE works in a CPU alpha-beta engine because of how it is built. The first layer takes which piece is on which square, relative to each king, and most moves only change two or three of those inputs. So the engine keeps that layer's output around and adds or subtracts a few columns per move instead of recomputing it. The layers after it are tiny. That is what makes it fast enough to call at every node.

The plan, roughly in order:

1. Generate training data with KnightMare itself: self-play games at a fixed small depth, saving positions with the search score and the final result. It will be weak data at first, which is fine.
2. Train a small network (768 inputs, one hidden layer of a few hundred neurons, both sides' perspectives) with an existing trainer such as bullet, rather than writing my own.
3. Add the incremental update to `makeMove` and `unmakeMove`, and quantise the weights to integers so inference stays fast.
4. Test it against the current evaluation with the same fastchess SPRT setup, then retrain on data from the stronger engine and repeat.

What I do not know yet: how much data a first network needs before it beats the hand-written one, and how much the extra cost per node slows the search on the Azure VM. I will measure both rather than guess.

Smaller things I still want to do along the way: give lichess-bot an opening book, limit matchmaking to opponents within about 300 points, and add checks to quiescence search.

Two practical notes from testing. A GPU would not have made any of the testing so far faster: the engine and the test matches run on the CPU, one core per engine. More cores, shorter time controls and a varied opening set are what speed up testing. Training an NNUE network is different, and that is where a GPU starts to matter. And run perft after every move generation change. I will keep saying it because I keep needing to hear it.
