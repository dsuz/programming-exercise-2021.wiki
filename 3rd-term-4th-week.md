# 授業の流れ
1. 前回当てられた発表者は、前にでて質疑をする
0. 当てられた発表者が欠席したり、課題をやってこなかった場合は別の者が前に出て質疑をする
0. 質疑が終わったら次回の課題を出する
0. 残りの時間は「今回の課題」もしくは「次回の課題」を解く時間とする
0. 「今回の課題」の提出締切はチャイムが鳴るまでとする

# 評価基準
1. 課題を解いたら一問3点
0. 質疑をしたら一問10点

# 課題
以下を Unity のプロジェクトにインポートする。

- ProBuilder
- Cinemachine
- [3rd_term_4th_week_exercise.unitypackage](https://github.com/dsuz/programming-exercise-2021/raw/master/Unity%20Packages/3rd_term_4th_week_exercise.unitypackage)

インポートしたら、Linq Exercise シーンを開く。このシーンでは Crystal と Block をドラッグで移動できる。

# 課題

ObjectManager スクリプト コンポーネントで「ドラッグした後の動き」を制御している。以下の課題を作成せよ。
ただし、すべての課題で **Linq とラムダ式を使って処理を記述する**こと。

## 課題 1

PaintFurthestBlock 関数に「Crystal から最も遠いブロックを指定した色に変える」処理を記述せよ。

## 課題 2

NumberBlockOrderByDistance 関数に「Crystal から近い順に Block のラベルに番号を振る」処理を記述せよ。

## 課題 3

PaintHighestBlock 関数に「最も高い位置にあるブロックに色を着ける」処理を記述せよ。

## 課題 4

PaintBlocksInRange 関数に「Crystal からの距離が "指定した距離" より近いブロックに色を着ける」処理を記述せよ。

## 課題 5

ShowDistance 関数に「ラベルに Crystal からの距離（ただし小数点第一位まで）を表示する」処理を記述せよ。