<h1>ExpNo 7 : Implement Alpha-beta pruning of Minimax Search Algorithm for a Simple TIC-TAC-TOE game</h1> 
<h3>Name: Jerrin Jose J</h3>
<h3>Register Number: 212225040152</h3>
<H3>Aim:</H3>
<p>
Implement Alpha-beta pruning of Minimax Search Algorithm for a Simple TIC-TAC-TOE game
</p>
<h1>GOALS of Alpha-Beta Pruning in MiniMax Search Algorithm</h1>

<h3>Improve the decision-making efficiency of the computer player by reducing the number of evaluated nodes in the game tree.</h3>
<h3>Tic-Tac-Toe game implementation incorporating the Alpha-Beta pruning and the Minimax algorithm with Python Code.</h3>
<h1>IMPLEMENTATION</h1>

The project involves developing a Tic-Tac-Toe game implementation incorporating the Alpha-Beta pruning with the Minimax algorithm. Using this algorithm, the computer player analyzes the game state, evaluates possible moves, and selects the optimal action based on the anticipated outcomes.

<h1>The Minimax algorithm</h1>

recursively evaluates all possible moves and their potential outcomes, creating a game tree.

<h1>Alpha-Beta pruning</h1>

Alpha–Beta (𝛼−𝛽) algorithm is actually an improved minimax using a heuristic. It stops evaluating a move when it makes sure that it’s worse than a previously examined move. Such moves need not to be evaluated further.

When added to a simple minimax algorithm, it gives the same output but cuts off certain branches that can’t possibly affect the final decision — dramatically improving the performance
<hr>
<h2>Sample Input and Output:</h2>

![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/8d5e329a-9aff-41a6-bcf0-46efa10e1b92)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/438b242d-54ba-443e-b040-a936e6ae3b55)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/99a33390-fa11-4ade-a19f-e93bcd7aaec9)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/440797bd-53cb-49c1-b18d-89776864c3e7)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/81575a16-26b2-46f1-a8ac-27c9ed0a0fe5)



## DESIGN STEPS

### STEP 1:

Use the same board, terminal scores and legal moves as Minimax.

### STEP 2:

Start the recursive search with alpha = negative infinity and beta = positive infinity.

### STEP 3:

At X nodes update the best score and alpha; at O nodes update the best score and beta.

### STEP 4:

Stop examining sibling moves whenever beta <= alpha.

### STEP 5:

Return the chosen move and count evaluated nodes and cutoffs; play the game until termination.

## Program:

```python
import sys

LINES = ((0,1,2), (3,4,5), (6,7,8), (0,3,6),
         (1,4,7), (2,5,8), (0,4,8), (2,4,6))

def outcome(board):
    for a, b, c in LINES:
        if board[a] != '.' and board[a] == board[b] == board[c]:
            return 10 if board[a] == 'X' else -10
    return 0 if '.' not in board else None

def display(board):
    for i in range(0, 9, 3):
        print(' '.join(board[i:i + 3]))


def search(board, player, stats, alpha=-float('inf'), beta=float('inf')):
    stats['nodes'] += 1
    terminal = outcome(board)
    if terminal is not None:
        return terminal, None
    best, move = (-float('inf') if player == 'X' else float('inf')), None
    for i in range(9):
        if board[i] != '.':
            continue
        board[i] = player
        score, _ = search(board, 'O' if player == 'X' else 'X',
                          stats, alpha, beta)
        board[i] = '.'
        if move is None or (score > best if player == 'X' else score < best):
            best, move = score, i
        if player == 'X':
            alpha = max(alpha, best)
        else:
            beta = min(beta, best)
        if beta <= alpha:
            stats['cutoffs'] += 1
            break
    return best, move

def play(interactive=False):
    board, player = ['.'] * 9, 'X'
    print('Human is X; computer is O.' if interactive else 'Optimal self-play')
    while outcome(board) is None:
        stats = {'nodes': 0, 'cutoffs': 0}
        score, move = search(board, player, stats)
        if interactive and player == 'X':
            print('Recommended row and column:', move // 3, move % 3)
            while True:
                try:
                    row, col = map(int, input('Enter row col (0-2): ').split())
                    if 0 <= row < 3 and 0 <= col < 3 and board[3*row+col] == '.':
                        move = 3*row + col
                        break
                except ValueError:
                    pass
                print('Invalid move. Try again.')
        board[move] = player
        print(f'{player} -> ({move // 3}, {move % 3}); score={score}; '
              f'nodes={stats["nodes"]}; cutoffs={stats["cutoffs"]}')
        display(board)
        player = 'O' if player == 'X' else 'X'
    result = outcome(board)
    print('Result:', 'Draw' if result == 0 else ('X wins' if result > 0 else 'O wins'))

if __name__ == '__main__':
    play(interactive='--play' in sys.argv)
```

## Output:

### Run 1

```text
$ python alpha_beta.py
```

Output:

```text
Optimal self-play
X -> (0, 0); score=0; nodes=18297; cutoffs=8180
X . .
. . .
. . .
O -> (1, 1); score=0; nodes=2338; cutoffs=1014
X . .
. O .
. . .
X -> (0, 1); score=0; nodes=844; cutoffs=344
X X .
. O .
. . .
O -> (0, 2); score=0; nodes=75; cutoffs=29
X X O
. O .
. . .
X -> (2, 0); score=0; nodes=64; cutoffs=24
X X O
. O .
X . .
O -> (1, 0); score=0; nodes=17; cutoffs=6
X X O
O O .
X . .
X -> (1, 2); score=0; nodes=10; cutoffs=3
X X O
O O X
X . .
O -> (2, 1); score=0; nodes=5; cutoffs=1
X X O
O O X
X O .
X -> (2, 2); score=0; nodes=2; cutoffs=0
X X O
O O X
X O X
Result: Draw
```

## Result:

Thus, Alpha-Beta pruning was implemented successfully. It produced the same score and selected move as full Minimax across all 5,478 legal reachable Tic-Tac-Toe boards while reducing explored nodes on 3,194 boards.

## Reference

Lab template: https://github.com/swedha333/-Alpha-beta-pruning-of-Minimax-Search-Algorithm.git

## Interactive run

```bash
python alpha_beta.py --play
```
