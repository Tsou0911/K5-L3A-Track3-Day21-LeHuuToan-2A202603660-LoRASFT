# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.23 | 0.15 | 1.00 | 947 | 7522 | live |
| base-tool-few | tool | few | 0.40 | 0.40 | 1.00 | 1918 | 9977 | live |
| base-sql-few | sql | few | 0.30 | 0.25 | 0.62 | 471 | 1682 | live |
| adapted-tool-zero | tool | zero | 1.00 | 1.00 | 1.00 | 1037 | 3052 | live |
| adapted-sql-few | sql | few | 0.50 | 0.45 | 1.00 | 471 | 1018 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.4,
  "adapted": 1.0
 },
 "tokens_per_solved": {
  "base_best": 9977,
  "adapted": 3052
 },
 "regression": {
  "contract": "sql",
  "base": 0.25,
  "adapted": 0.45,
  "delta": 0.2
 }
}
```
