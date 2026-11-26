# [Problem 3360: Stone Removal Game](https://leetcode.com/problems/stone-removal-game/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The game is completely deterministic: Alice always starts by removing exactly 10 stones, and each subsequent turn removes exactly 1 fewer stone than the previous turn. So the sequence of removals is fixed: 10, 9, 8, 7, … until someone cannot remove the required amount.

Since `n` is at most 50, the game can last at most 10 turns (because 10+9+…+1 = 55 > 50). A simple simulation turn by turn is more than fast enough. We just need to track:
- how many stones remain,
- how many stones the current player must remove,
- whose turn it is.

If the current player cannot remove the required amount, they lose. Alice wins if Bob is the one who gets stuck.

## Refining the problem, round 2 thoughts

Edge cases:
- `n < 10`: Alice cannot make the first move and loses immediately.
- The required removal decreases by 1 each turn. Because `n ≤ 50`, the required amount will never reach 0 before the game ends (the total stones needed for 10 turns is 55, which exceeds the maximum `n`).

Complexity: The loop runs at most 10 times, so time complexity is O(1) and space complexity is O(1).

An alternative mathematical approach would compute the largest `k` such that the sum `10 + 9 + … + (10 - k + 1) ≤ n`, then check parity of `k`. However, simulation is clearer and less error-prone for such tiny constraints.

## Attempted solution(s)
```python
class Solution:
    def canAliceWin(self, n: int) -> bool:
        """
        Simulate the game turn by turn.
        Alice starts with removal = 10. Each turn the removal decreases by 1.
        If the current player cannot remove the required amount, they lose.
        """
        removal = 10
        alice_turn = True  # True means it's Alice's turn, False means Bob's turn
        
        while n >= removal:
            n -= removal
            removal -= 1
            alice_turn = not alice_turn  # switch turns after a successful move
        
        # When the loop ends, the player whose turn it is cannot move and loses.
        # If it's Alice's turn, she loses -> return False.
        # If it's Bob's turn, he loses -> Alice wins -> return True.
        return not alice_turn
```
- **Approach:** Direct simulation of the deterministic removal sequence (10, 9, 8, …). Toggle turns after each successful removal. When the remaining stones are less than the required removal, the current player loses.
- **Complexity:** Time O(1) (at most 10 iterations because `n ≤ 50`), Space O(1).
- **Key detail:** The loop condition `n >= removal` ensures we only make valid moves. After the loop, `alice_turn` indicates who is stuck, so we return the opposite to know if Alice wins.