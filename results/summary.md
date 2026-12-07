# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.08 | 1.00 | 946 | 16443 | live |
| base-tool-few | tool | few | 0.29 | 0.27 | 1.00 | 1917 | 13660 | live |
| base-sql-few | sql | few | 0.28 | 0.15 | 0.71 | 471 | 1781 | live |
| adapted-tool-zero | tool | zero | 0.96 | 0.95 | 1.00 | 1052 | 3482 | live |
| adapted-sql-few | sql | few | 0.34 | 0.27 | 0.97 | 471 | 1502 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.95
 },
 "tokens_per_solved": {
  "base_best": 13660,
  "adapted": 3482
 },
 "regression": {
  "contract": "sql",
  "base": 0.15,
  "adapted": 0.2667,
  "delta": 0.1167
 }
}
```
