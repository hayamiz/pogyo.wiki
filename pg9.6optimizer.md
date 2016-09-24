PostgreSQL 9.6系 オプティマイザコード読みのメモ。

# 進め方

* まずはdiffを流し読み https://github.com/hayamiz/pogyo/blob/master/hayamiz/pg9.5-9.6optimizer.diff
  * README と 主要ロジックのかたまっている planner.c が中心
* (TODO) 実際に動かしてみる
  * 9.5とで明らかに違いが出るケースはあるか？？

# 9.5 からの主要な変更点

読んだ範囲で目に留まったもの。

* Pathfication（subquery等のPath化）
* Parallel Query Execution 対応
* 冗長なgroup byの削除
* (...)

## Pathification

9.5まではサブクエリやaggの単位でコストベース最適化を行い、結果として得られた単一のプランを使って、それらサブクエリ等を包含する上位のクエリの最適化を行う方式だった。つまり、サブクエリを最適化する過程で得られる様々なプランのパターン(Pathリスト)は破棄され、サブクエリの内外でクエリ最適化のプラン探索は断裂していた。

9.6からは、サブクエリのPathリストを保持したままクエリ全体の最適化を行うように変更が入った（らしい）。

* Path構造体の追加
  * サブクエリ等は今までは`Path`表現がなかったのでその分が追加された
  * SubqueryScanPath, ForeignPath, CustomPath, ResultPath, GatherPath, ProjectionPath, SortPath, GroupPath, UpperUniquePath, AggPath, GroupingSetsPath, MinMaxAggPath, WindowAggPath, SetOpPath, RecursiveUnionPath, LockRowsPath, ModifyTablePath, LimitPath
* エントリポイントのAPI変更: `subquery_planner`関数、`grouping_planner`関数
  * (9.5) コスト最小の`Path`に対応する`Plan`構造体を生成して返す
  * (9.6) 候補となる`Path`のリストを `PlannerInfo`にぶら下がっている`RelOptInfo.pathlist`に追加する
    * サブクエリ等のパスリスト保持用に`RELOPT_UPPER_REL`という新たな`RelOptInfo`の種類が`enum RelOptKind`に追加された
    * upper rel の種類として `enum UpperRelationKind` が定義されている。
      * UPPERREL_SETOP, UPPERREL_GROUP_AGG, UPPERREL_WINDOW, UPPERREL_DISTINCT, UPPERREL_ORDERED, UPPERREL_FINAL
    * UPPERREL_FINALがクエリの一番外側を表すダミー用の`RelOptInfo`。一度しか実行されてないサブクエリは initPlans としてクエリ本体からは切り離されて、最後にクエリプランにattachされるが、initPlansも`UPPERREL_FINAL`で表される。
  * `grouping_planner`
    * `query_planner`関数でbasicなSPJの`Path`が列挙されるので、それに色々施して（LIMIT/OFFSET情報不可、UPDATE/INSERTを表すModyfyTablePath化など）、UPPERREL のパスリストに追加していく
    * 基本的には`query_planner`で上がってきた`Path`は全部そのまま生かす?