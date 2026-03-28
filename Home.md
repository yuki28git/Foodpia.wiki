# ガチャゲーム開発Wiki

## 開発の流れ

1. 画面設計/UI設計
2. Scene開発
3. 実装

## 仕様
* 操作：マウス
* フォント：MSゴシック 標準
* [[コンセプト]]
* データ管理: 一旦CSVで進める。複雑化したらJSONも可
  * CSV
  * JSON

## 開発するうえでの命名規則

* シーン：○○Scene（例:LobbyScene, GachaScene, CollectionScene）
* スクリプト：○○Script, ○○Manager, ○○Controller
* ボタン：○○Button
* 画像：○○Image
* パネル：○○Panel
* テキスト：○○Text

## Unity Wiki

* [[シーン遷移のためのボタン実装方法]]
* [[シーンを作成せずに前面に画面を表示する方法]]
* スライドバーの追加方法
<pre>
UI → Slider
Min Value : 0
Max Value : 1
Value     : 0.5
</pre>
* [[物体同士がぶつかったときの処理]]
* ランダム
<pre>
Random.Range(int min, int max)は、min以上max未満（maxは含まない）の整数を返します。
</pre>

* 移動前のシーンの状態を保持したまま別シーンの表示するためのコード
<pre>
using UnityEngine.SceneManagement;

// 既存シーンを残したまま新しいシーンを読み込む
SceneManager.LoadScene("SceneName", LoadSceneMode.Additive);
</pre>

メモ用
* [[吉野]]
* [[茂木]]