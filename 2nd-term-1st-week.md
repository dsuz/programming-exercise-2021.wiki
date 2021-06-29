# 今回のテーマ

1. 2点間の距離を測る (Vector2.Distance() 関数)
2. オブジェクトを動かす (Transform.Translate() 関数)
3. 巡回させる
4. レイヤー（コリジョンレイヤー）
5. Raycast を使って物体（コライダー）を検出する

# 教材をセットアップする
1. （タームが変わったので）新しいプロジェクトを作り、[2nd_term_1st_week_exercise.unitypackage](https://github.com/dsuz/programming-exercise-2021/raw/master/Unity%20Packages/2nd_term_1st_week_exercise.unitypackage) をダウンロードし、インポートする
   - プロジェクト テンプレートはなんでもよいですが、2D を選んでおくとよいでしょう
2. Project ウィンドウからシーン Assets/2-1 Raycast Patrol/Raycast を探し、ダブルクリックして開く

# 課題

Raycast シーンを実行すると、赤い丸 (RedCircle) と緑の四角 (GreenBox) が動き出します。これらの動きをより高度なものにすることが今回の課題です。

## 課題1（5点）

RedCircle はオブジェクトに追加されている MoveToController コンポーネントの Targets プロパティに設定された GameObject の位置まで移動する。Targets プロパティには複数の GameObject が指定できる。RedCircle が Targets プロパティに設定された複数の GameObject の位置を巡回するようにプログラムを修正せよ。

この問題は以下のようにして解答せよ。

1. MoveToController.Update() 内の MoveToTarget0() を呼び出している箇所をコメントアウトする
2. MoveToController.Update() 内の Patrol() を呼び出しているコメントをアンコメントする
3. 既に定義されている Patrol() 関数にプログラムを書いて回答する

Patrol() 関数の定義にコメントとして課題が説明されているので、そちらも読むこと。

## 課題2（5点）

RedCircle が Targets に設定された GameObject を巡回するが、設定した制限時間内に到達できない場合は移動の目的地を次に設定された目的地に変えるようにプログラムを修正せよ。

課題 1 と同様に、既に定義されている PatrolWithChangeTargetByTimeout() 関数にプログラムを書くこと。


## 課題3（5点）

RedCircle が Targets に設定された GameObject を巡回するが、壁にぶつかった場合は移動の目的地を次に設定された目的地に変えるようにプログラムを修正せよ。

課題 1, 2 と同様に、既に定義されている PatrolWithChangeTargetByCollision() 関数にプログラムを書くこと。

## 課題4（10点）

GreenBox はオブジェクトに追加されている MoveWithRigidbodyController2D コンポーネントによって右に動き、移動方向に壁があると止まる。これを「移動方向に壁があると方向転換し、左に移動するようにプログラムを修正せよ。

この問題は以下のようにして解答せよ。

1. MoveWithRigidbodyController2D.Update() 内の Move() を呼び出している箇所をコメントアウトする
2. MoveWithRigidbodyController2D.Update() 内の MoveWithTurn() を呼び出しているコメントをアンコメントする
3. 既に定義されている MoveWithTurn() 関数にプログラムを書いて回答する

MoveWithTurn() 関数の定義にコメントとして課題が説明されているので、そちらも読むこと。

## 課題5（10点）

GreenBox が前方に床を検出している間は右に移動し、床がない時は方向転換して左に移動するようにプログラムを修正せよ。

課題 4 と同様に、既に定義されている MoveOnFloorWithTurn() 関数にプログラムを書くこと。

## 課題6（10点）

GreenBox が「前方に壁がある時」と「前方に床がない時」に方向転換するようにプログラムを修正せよ。

課題 4, 5 と同様に、既に定義されている MoveOnFloor() 関数にプログラムを書くこと。
