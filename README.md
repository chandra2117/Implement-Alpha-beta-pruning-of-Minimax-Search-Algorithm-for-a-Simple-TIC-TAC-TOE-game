<h1>ExpNo 7 : Implement Alpha-beta pruning of Minimax Search Algorithm for a Simple TIC-TAC-TOE game</h1> 
<h3>Name: CHANDRAPRIYADHARSHINI C    </h3>
<h3>Register Number : 212223240019        </h3>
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
<h2>Program</h2>

```
import time
class Game:
    def __init__(self):
        self.initialize_game()

    def initialize_game(self):
        self.current_state = [['.' for _ in range(3)] for _ in range(3)]
        self.player_turn = 'X'  # Player X always starts

    def draw_board(self):
        print("\nCurrent Board:")
        for i in range(3):
            print(" | ".join(self.current_state[i]))
            if i < 2:
                print("-" * 5)
        print()

    def is_valid(self, px, py):
        return 0 <= px <= 2 and 0 <= py <= 2 and self.current_state[px][py] == '.'

    def is_end(self):
        # Vertical win
        for i in range(3):
            if (self.current_state[0][i] != '.' and
                self.current_state[0][i] == self.current_state[1][i] and
                self.current_state[1][i] == self.current_state[2][i]):
                return self.current_state[0][i]

        # Horizontal win
        for i in range(3):
            if self.current_state[i] == ['X', 'X', 'X']:
                return 'X'
            elif self.current_state[i] == ['O', 'O', 'O']:
                return 'O'

        # Main diagonal win
        if (self.current_state[0][0] != '.' and
            self.current_state[0][0] == self.current_state[1][1] and
            self.current_state[0][0] == self.current_state[2][2]):
            return self.current_state[0][0]

        # Secondary diagonal win
        if (self.current_state[0][2] != '.' and
            self.current_state[0][2] == self.current_state[1][1] and
            self.current_state[0][2] == self.current_state[2][0]):
            return self.current_state[0][2]

        # Check for empty cells — if any found, game not finished
        for row in self.current_state:
            if '.' in row:
                return None

        # It's a tie
        return '.'

    def max_alpha_beta(self, alpha, beta):
        maxv = -2
        px = None
        py = None

        result = self.is_end()
        if result == 'X':
            return (-1, 0, 0)
        elif result == 'O':
            return (1, 0, 0)
        elif result == '.':
            return (0, 0, 0)

        for i in range(3):
            for j in range(3):
                if self.current_state[i][j] == '.':
                    self.current_state[i][j] = 'O'
                    (m, _, _) = self.min_alpha_beta(alpha, beta)
                    self.current_state[i][j] = '.'

                    if m > maxv:
                        maxv = m
                        px, py = i, j

                    if maxv >= beta:
                        return (maxv, px, py)
                    if maxv > alpha:
                        alpha = maxv

        return (maxv, px, py)

    def min_alpha_beta(self, alpha, beta):
        minv = 2
        qx = None
        qy = None

        result = self.is_end()
        if result == 'X':
            return (-1, 0, 0)
        elif result == 'O':
            return (1, 0, 0)
        elif result == '.':
            return (0, 0, 0)

        for i in range(3):
            for j in range(3):
                if self.current_state[i][j] == '.':
                    self.current_state[i][j] = 'X'
                    (m, _, _) = self.max_alpha_beta(alpha, beta)
                    self.current_state[i][j] = '.'

                    if m < minv:
                        minv = m
                        qx, qy = i, j

                    if minv <= alpha:
                        return (minv, qx, qy)
                    if minv < beta:
                        beta = minv

        return (minv, qx, qy)

    def play_alpha_beta(self):
        while True:
            self.draw_board()
            result = self.is_end()

            if result is not None:
                if result == 'X':
                    print("The winner is X!")
                elif result == 'O':
                    print("The winner is O!")
                else:
                    print("It's a tie!")
                self.initialize_game()
                return

            if self.player_turn == 'X':
                start = time.time()
                (m, qx, qy) = self.min_alpha_beta(-2, 2)
                end = time.time()
                print(f"Evaluation time: {round(end - start, 7)}s")
                print(f"Recommended move: X = {qx}, Y = {qy}")

                while True:
                    try:
                        px = int(input("Enter row (0-2): "))
                        py = int(input("Enter column (0-2): "))
                        if self.is_valid(px, py):
                            self.current_state[px][py] = 'X'
                            self.player_turn = 'O'
                            break
                        else:
                            print("Invalid move! Try again.")
                    except ValueError:
                        print("Please enter valid numbers (0, 1, or 2).")

            else:
                print("AI is making a move...")
                (m, px, py) = self.max_alpha_beta(-2, 2)
                self.current_state[px][py] = 'O'
                self.player_turn = 'X'

def main():
    g = Game()
    g.play_alpha_beta()

if __name__ == "__main__":
    main()
```

<h2>Input and Output:</h2>

<img width="1024" height="594" alt="image" src="https://github.com/user-attachments/assets/d0094a58-db61-43e4-92d6-4b6fa784db6d" />
<img width="719" height="459" alt="image" src="https://github.com/user-attachments/assets/05974ebc-0cf7-4c8b-95ff-48cf8e57dbc3" />
<img width="719" height="445" alt="image" src="https://github.com/user-attachments/assets/a68a30d6-9fb6-47b6-b2b2-2392719a7509" />
<img width="740" height="444" alt="image" src="https://github.com/user-attachments/assets/2efa829e-8036-41b1-8aab-b6fefec3a5e3" />
<img width="840" height="291" alt="image" src="https://github.com/user-attachments/assets/881f008c-255b-4737-b7d4-76b74314266e" />

<h2>Result</h2>
Thus the program was succuessfully executed.
