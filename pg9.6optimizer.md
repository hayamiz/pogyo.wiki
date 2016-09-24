PostgreSQL 9.6系 オプティマイザコード読みのメモ。

## 9.5 からの主要な変更点

読んだ範囲で目に留まったもの。

* Pathfication（subquery等のPath化）
* Parallel Query Execution 対応
* (...)

## 進め方

* まずはdiffを流し読み https://github.com/hayamiz/pogyo/blob/master/hayamiz/pg9.5-9.6optimizer.diff
  * README と 主要ロジックのかまっている planner.c が中心
