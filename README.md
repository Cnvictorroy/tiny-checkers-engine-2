[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Cnvictorroy/tiny-checkers-engine-2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Cnvictorroy/tiny-checkers-engine-2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# 4 KB 跳棋引擎

[make.fun 悬赏页](https://make.fun/bounty/tiny-checkers-01-run-20261201)

英式跳棋引擎，使用 Python 3.13 标准库。`main.py` 由 kit 打包，共 2658 字节。走法生成覆盖强制吃子、完整连跳和升王即停。

迭代加深的 negamax 使用 alpha-beta 剪枝、置换表、杀手与历史排序，以及后续走法降深。搜索在深度边界继续处理强制吃子。每步使用固定节点预算。估值考虑子力、中心、底线防守、升王和残局追击，接近和棋时降低估值权重。

## 本地练习成绩

| Trial | 胜–和–负 | Elo |
| --- | --- | ---: |
| 0 | 4–15–5 | 1273 |
| 1 | 4–16–4 | 1269 |
| 2 | 3–15–6 | 1322 |
| 3 | 3–17–4 | 1333 |
| 4 | 5–16–3 | 1314 |
| 5 | 3–19–2 | 1309 |
| 6 | 5–17–2 | 1303 |

源码版平均 1303.3 Elo，最慢单步 540 毫秒。压缩版逐步复现了源码版 trial-0 和 trial-5 的所有出手。独立实跑使用新对手变体，分别得到 1265 和 1281 Elo，最慢单步 561 毫秒。上述实跑均打满 24 局，无超时或通信错误。
