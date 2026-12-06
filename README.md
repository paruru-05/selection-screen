# セレクション・スクリーン

ブラウザのテキスト選択ハイライト（`::selection`）そのものをピクセルにして映像を再生する実験。
Custom Highlight API は使わない。選択を 1 回だけ作り、以後は各文字の `opacity` / `visibility` / 位置だけを書き換えて絵を出す。

2 方式を並べてある。既存の `index.html` はそのまま残し、DOM 移動版として `move.html` を追加した。

## iOS の結論（実機検証済み）

iOS Safari では `::selection` を任意の2D模様にするのは**不可能**。

- ユーザーのロングプレスで選択アシスタントを起こせば、JS から差し替えた Range もハイライトされる（長押しフローで解決）
- ただし iOS は選択 Range を**全体を囲む1つの矩形**で塗る。`bbox.html` / `static.html` / `scanline.html` で確認:
  - 四隅の4文字 → 間隔は見えるが、同じ行の2点を選ぶと**全体が青**になる
  - 市松 / 十字 / 四隅だけ / 右半分 → 全部青 または 表示なし
- 複数レンジは Firefox しか対応していないため、1矩形を複数に分割する手段もない

つまり Chrome の「フラグメントごとに分けて塗る」挙動が特殊で、iOS では 1 選択 = 1 矩形までが限界。
`index.html` は Chrome / Android 向けの完成版として残す。

## 開く

PC: http://localhost:8000/index.html

iPhone（同じ Wi-Fi）: `http://<PCのLAN IP>:8000/index.html`（IP は環境に合わせて置き換える）

## 手順

### PC / Android

1. 「選択して再生」を押す
2. チェッカー / バウンス / 波 / 球（ディザ）/ アニメ を切り替える
3. 「カラー ON」でピクセルごとに別の `::selection` 色を試せる
4. 「画像/動画を読み込む」で画像・動画を 32x18 の 1 ビットディザに変換して再生

### iOS

iOS は JS の `addRange()` だけでは `UITextInteractionAssistant` が起動せず、`::selection` が描画されない。
ユーザー自身のロングプレスでアシスタントを起動してから範囲を差し替える方式にしている。

1. **「ここを長押しして選択を有効化」を長押し**する（HUD の `長押し` が `ok` になる）
2. 自動的にピクセル範囲へ差し替わる。出なければ「選択して再生」を押す
3. 選択が消えたら再度長押し、または「再選択」を押す
4. ハイライトは出るが**点滅する／模様にならない**場合は `move.html` を使う

## DOM 移動版 `move.html`

`http://<PCのLAN IP>:8000/move.html`

- 選択範囲は固定したまま、光らない文字を `left/top` でステージ外へ移動させて描画させない
- `opacity` / `visibility` を一切触らないので、iOS でハイライト全体が点滅する問題を回避できる
- セルピッチは canvas 実測の「文字幅 + 空白幅」に合わせているので、追加の `scaleX` 補正は不要
- 長押しによる選択有効化フローは `index.html` と同じ

## 実装のポイント

- 複数レンジ非対応の Chromium でも動くよう、1 つの連続 Range で全ピクセルを選択し、絶対配置でバラバラに見せる
- Chrome の選択ハイライトは文字幅 + 直後の空白幅ぶん描かれることがあるため、canvas で実測して `scaleX` で補正
- ピクセル色は `.col1::selection` など要素ごとに `::selection` を分けて実現（`background-image` は無視される）
- iOS only: ロングプレスを `selectionchange` で検出し、`assistantReady` になってから Range を差し替える

## サーバー

```sh
cd /home/harut/selection-screen
python3 -m http.server 8000 --bind 0.0.0.0
```
