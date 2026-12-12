# Chessbot-League-2026
# Team name: Neural Knights

**Members:**   
Kaushik M (25B2292)   
Lokesh N S (25B1278)

## Our approach

Our bot uses a **search-based chess-playing algorithm** with iterative deepening, Negamax, alpha-beta pruning, and quiescence search. It evaluates positions using material values and positional features designed to work with Chess960 positions.

### 1. Search algorithm

- **Iterative Deepening:** The bot searches progressively greater depths, starting from depth 1 and increasing up to a maximum depth of 40. The best move found at the last completed depth is retained.
- **Negamax with Alpha-Beta Pruning:** We use the Negamax algorithm to evaluate moves from the current player's perspective. Alpha-beta pruning eliminates branches that cannot improve the current result, reducing the search required.
- **Quiescence Search:** At the end of the normal search depth, the bot continues searching tactical moves to reduce the horizon effect. It considers captures and promotions in non-check positions. When the king is in check, it searches legal evasions instead.
- **Move Ordering:** Moves are arranged to search promising moves earlier:
  - The previously identified best move is prioritised.
  - Captures are ordered using MVV-LVA (Most Valuable Victim – Least Valuable Attacker).
  - Promotions receive high priority.
  - Killer moves, which previously caused beta cutoffs, are prioritised.
  - A history heuristic rewards quiet moves that have caused cutoffs in previous searches.

### 2. Position evaluation

The evaluation function assigns a score in centipawns from the perspective of the side to move.

It considers the following features:

- **Material:** Pawns, knights, bishops, rooks and queens are assigned values of 100, 320, 330, 500 and 900 respectively.
- **Piece centralisation:** Knights, bishops, rooks and queens receive bonuses for occupying central squares.
- **Central pawns:** Pawns on central files receive additional bonuses, with further bonuses for advancing.
- **King safety:** The bot examines squares surrounding each king. Squares attacked by the opponent but not defended by friendly pieces contribute to a king-safety penalty.
- **Rook placement:** Rooks receive bonuses for occupying open and half-open files.
- **Bishop pair:** Keeping both bishops provides an additional bonus.

### 3. Endgame evaluation

The evaluation changes according to the amount of non-pawn material remaining.

- As the game approaches the endgame, the king receives a bonus for moving towards the centre.
- When a side has a sufficiently large material advantage, a mop-up bonus encourages its king to approach the opponent's king and push it towards the edge of the board.

### 4. Time management and draw detection

- The bot uses a time limit for each move and sets its internal deadline to 70% of the available time.
- It also stops iterative deepening when 35% of the available time has elapsed, avoiding starting another search depth that may not finish in time.
- The search checks for the 50-move rule, the 200-ply game limit, insufficient material and repeated positions.
- A fallback legal move is maintained so that the bot can return a move if its search encounters an exception.

The implementation uses `python-chess` for legal move generation, board operations, attack detection, and other chess-rule handling.

## AI tools used

Claude and ChatGPT were used during development as AI assistance tools. They helped us understand chess programming concepts, explore search and evaluation techniques, debug code, improve the bot's implementation, and prepare documentation. We used both tools during development and reviewed the final implementation to understand its working.
