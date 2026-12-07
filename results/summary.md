# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.19 | 0.13 | 1.00 | 948 | 9314 | live |
| base-tool-few | tool | few | 0.37 | 0.33 | 1.00 | 1922 | 10996 | live |
| base-sql-few | sql | few | 0.24 | 0.07 | 0.67 | 471 | 2063 | live |
| adapted-tool-zero | tool | zero | 0.97 | 0.93 | 1.00 | 1027 | 2986 | live |
| adapted-sql-few | sql | few | 0.30 | 0.17 | 0.94 | 471 | 1702 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.3333,
  "adapted": 0.9333
 },
 "tokens_per_solved": {
  "base_best": 10996,
  "adapted": 2986
 },
 "regression": {
  "contract": "sql",
  "base": 0.0667,
  "adapted": 0.1667,
  "delta": 0.1
 }
}
```
