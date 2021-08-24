# 今回のテーマ

- UnityEvent

# 教材をセットアップする
1. 前回のプロジェクトがあるなら [2nd_term_4th_week_exercise.unitypackage](https://github.com/dsuz/programming-exercise-2021/raw/master/Unity%20Packages/2nd_term_4th_week_exercise.unitypackage) をダウンロードし、インポートする
   - なければ新しいプロジェクトを作ってダウンロード・インポートする

# 解説

UnityEvent（完全修飾名は UnityEngine.Events.UnityEvent）は Unity が提供している「クラス」である。これを上手に使うと、コードの量を減らし、開発効率を上げることができる。

Unity の UI > Button では、クリックした時に呼び出す GameObject と関数、引数を指定して呼び出すことができる。これは UnityEvent を使って作られている。C# スクリプト コンポーネントに UnityEvent 型のメンバ変数を宣言し、Inspector から設定できるようにする（つまり public にするか [SerializeField] 属性をつける）だけで、Button と同じように Inspector から関数を割り当てられるようになる。

関数を複数割り当てることもできる。しかし割り当てられる変数には以下の制限がある。

- コンポーネントの public 関数であること
  - private 関数は割り当てられない
- 引数なし、もしくは引数が１つであること
- 引数の型が単純な型であること
  - float, bool, string, int などの組み込み型は割り当てられる
  - Vector2/3 は割り当てられない
  - Sprite は割り当てられる
  - Color は割り当てられない

関数と同様にプロパティも割り当てられる。

# 課題

"2 UnityEvent" シーンに対して以下のように機能を修正・追加せよ。

## 課題 1（5点）

黄色いスイッチ (LauncherSwitch) の上に乗ると、黄色い台 (Launcher) の上に乗っているボールが打ち上がる。現状では２つのボールのうちひとつだけが打ち上がる。Launcher コンポーネントを修正して、Launcher の上に乗っているボールが全て打ち上がるように挙動を変更せよ。なお、３つ以上のボールが乗っている場合も全て打ち上がるようにすること。

## 課題 2（5点）

緑色のスイッチ (DoorSwitch) に乗ったら緑色のドア (Door) が開いてその先に行けるようにドアが開く機能を作れ。単純に Door が消えて通れるようにしてもよいが、できればドアが下または上に開くようにできるとよりよい。

## 課題 3（5点）

ピンク色のスイッチ (Elevator) に乗ったら、Elevator が上に移動して上の階 (UpperFloor) に行けるようにせよ。

## 課題 4（5点）

Elevator が上に上がっている時にもう一度 Elevator に乗ったら、Elevator が元の位置に戻るようにせよ。
