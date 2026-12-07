# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.10 | 0.08 | 1.00 | 947 | 17684 | live |
| base-tool-few | tool | few | 0.28 | 0.27 | 1.00 | 1917 | 13929 | live |
| base-sql-few | sql | few | 0.30 | 0.18 | 0.65 | 471 | 1682 | live |
| adapted-tool-zero | tool | zero | 0.94 | 0.87 | 1.00 | 1052 | 3525 | live |
| adapted-sql-few | sql | few | 0.36 | 0.20 | 0.87 | 471 | 1416 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.8667
 },
 "tokens_per_solved": {
  "base_best": 13929,
  "adapted": 3525
 },
 "regression": {
  "contract": "sql",
  "base": 0.1833,
  "adapted": 0.2,
  "delta": 0.0167
 }
}
```
