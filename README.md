# Migration Pulse — Paths of Life

Earth Sensing Technologies「Paths of Life」シリーズの作品。7羽のコウノトリ(White Stork, *Ciconia ciconia*)の実GPS移動記録を、夜の地球儀上に光の軌跡として60秒でループ再生するデータ・アート作品です。「渡り鳥は本当にどのくらいの距離を、どのくらいの速度で飛んでいるのか」を、実測データそのもので見せることを目的としています。

Three.js製、単一の `index.html` で完結する静的サイトです。

## データ出典・ライセンス

- 出典: [Movebank.org](https://www.movebank.org/) — Study **"LifeTrack White Stork SW Germany"**(Study ID 1176017658)
- 研究主体: CASCB(Centre for the Advanced Study of Collective Behaviour)/ University of Konstanz(Fiedler W, Flack A, Wikelski M ほか)
- 対象: 7羽の若鳥、ドイツ→(スペイン・モロッコ経由)→西アフリカ、約10,000km・複数ヶ月分のGPS軌跡
- 本リポジトリの `storks-timeline.json` は上記スタディからこの作品用に抽出・整形した派生データです

**ライセンスについて(2026-07-08 時点で判明した事実)**
- 同スタディ系列(LifeTrack White Stork SW Germany, PI: Fiedler/Flack/Wikelski 他)がMovebank Data Repositoryにアーカイブしたデータパッケージは **CC0 1.0 Universal(パブリックドメイン相当)** であることを確認済みです。DataCite APIで取得したDOIレコード(`10.5441/001/1.ck04mn78` → `https://www.datarepository.movebank.org/handle/10255/move.912`)の `rightsList` に `Creative Commons Universal Public Domain Dedication (CC0 1.0)` の明記があります。
- ただし、本作品が参照している**Movebank上のライブスタディ(Study ID 1176017658)自体の個別ライセンス表示欄**は、Movebank本体の閲覧にログインが必要なため今回は直接確認できていません。**要確認**(同一研究チーム・同一スタディ名のアーカイブ版がCC0であることから、CC0である可能性は高いですが、ライブスタディ側で個別に利用条件が設定されている可能性はゼロではありません)。
- 出典クレジットはUI上(左上の解説文末尾・右下のDataブロック)に常時表示しています。再配布・改変時も出典表示は保持してください。

## ローカル起動

```bash
node server.js
```

`http://localhost:3848` で配信されます(`storks-timeline.json` を `fetch` するため、`index.html` を `file://` で直接開くだけでは動作しません)。

## デプロイ

Vercel等の静的ホスティングにそのままデプロイ可能です(ビルド不要、`index.html` と `storks-timeline.json` のみで完結)。`vercel.json` はタイムラインJSONへの軽いキャッシュヘッダーのみ設定しています。

## データ更新方法

1. Movebankから新しい抽出データを取得し、`storks-timeline.json` と同じスキーマ(`name` / `color`(RGB 0–1) / `domain`(`"sky"` 等) / `points`(`t`(UTC文字列), `lat`, `lon` の配列))で整形する
2. 個体名の表記ゆれ(下記参照)がある場合は、JSON側ではなく `index.html` 内の `NAME_KATAKANA` / `normalizeName()` で吸収する
3. ローカルで動作確認後、コミット

### 個体名の表記ゆれについて

`storks-timeline.json` 内の1羽が `"Luca Grimmelshausen-"`(末尾にハイフン)という名前になっています。これはMovebank側のエクスポート由来の表記ゆれと見られ、データの信頼性(座標・時刻)には影響しないため、**JSONは書き換えず**、表示層(`index.html` の `normalizeName()`)で末尾の空白・ハイフンを除去してから表示するようにしています。将来同様の表記ゆれが増えても、この正規化関数が吸収します。

## 主な構成

- `index.html` — 本番実装(Three.js、CDN経由で `three` / `OrbitControls` / 地球テクスチャ / Google Fonts を読み込み)
- `storks-timeline.json` — 7羽分のGPS軌跡データ(表示用に整形済み)
- `server.js` — ローカル開発用の最小static server(ポート3848)
- `routes.json` — 未使用の旧実験データ(本番から参照なし。現状のブラッシュアップでは対象外としたため残置)

## フォールバック挙動

- `storks-timeline.json` の取得失敗、または three.js のCDN読み込み失敗時は、静かな日英併記のエラーメッセージを画面中央に表示します(致命的エラー)
- 地球テクスチャ画像の読み込みのみ失敗した場合は、地球儀自体はベースカラーで描画を継続し、画面右上に小さく日英併記の注記のみ表示します(非致命的)

## クレジット

- Data: [Movebank.org](https://www.movebank.org/) — LifeTrack White Stork SW Germany(CASCB / University of Konstanz)
- Production: [Earth Sensing Technologies](https://earthsensing.co.jp/)
