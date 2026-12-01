# 相続設計ガイド — 遺産相続を、もめる前に設計する。

生前贈与・遺言書・家族信託という三つの備えと、相続税を軽くする考え方を、読む順番に沿って一ページにまとめた静的Webサイトです。

## このサイトの内容

| 章 | 内容 |
|---|---|
| ※注意 | 死亡届を提出する前にすべきこと — 口座凍結のしくみと「やってはいけないこと」、葬儀・生活費・サブスク(デジタル遺品含む)の準備、契約ごとの扱い一覧表、遺産分割前の預貯金払戻し制度(民法909条の2) |
| 01 基本 | 死亡から10ヶ月のカウントダウン(相続放棄3ヶ月・申告10ヶ月・相続登記義務化)、法定相続分、資産・負債・非課税を細かく棚卸しする「財産目録のつくりかた」 |
| 02 トラブル | もめ・実家の分割・認知症・借金・放置登記・手続き停滞 — ありがちな六つの落とし穴 |
| 03 対策 | 生前贈与(暦年/相続時精算課税)・遺言書(公正証書/法務局保管)・家族信託(自己信託)の三本柱。タブで切替、比較表つき |
| 04 相続税 | 相続税の概算シミュレーター、速算表(税率・控除額)、節税の型 六つ |
| 05 行動 | 40代/50代/60代別のやることリスト、専門家(税理士・弁護士・司法書士・FP)の選び方 |
| [相続登記の手順](souzoku-guide/touki.html) | 2024年から義務化された相続登記を自分で進める6ステップ、必要書類チェックリスト(保存対応)、登録免許税計算機(評価額×0.4%・免税措置つき)、相続人申告登記と遺産分割成立時の追加的義務を収録したQ&A。公的機関(法務省・裁判所)へのリンクを各所に掲載 |

## 特徴

- **依存ゼロの静的サイト** — HTML 1ファイル。ビルドもフレームワークも不要
- **相続税の概算シミュレーター** — 総遺産額・家族構成・相続人数から、基礎控除 → 課税遺産総額 → 法定相続分に按分した速算表計算で相続税総額の概算を表示
- **レスポンシブ対応** — モバイル〜デスクトップ。`prefers-reduced-motion` とキーボード操作(タブの矢印移動)にも対応
- **日本語Webフォント** — Shippori Mincho B1 / Zen Kaku Gothic New / IBM Plex Mono(Google Fonts CDN)

## 税制の根拠

金額・制度は **国税庁タックスアンサー(令和8年4月1日現在法令等)** に基づき、2026年11月時点で整理しています。

- [No.4155 相続税の税率(速算表)](https://www.nta.go.jp/taxes/shiraberu/taxanswer/sozoku/4155.htm)
- [No.4161 贈与財産の加算と税額控除(暦年課税)](https://www.nta.go.jp/taxes/shiraberu/taxanswer/sozoku/4161.htm) — 加算期間は相続開始日により3年/最長7年
- [No.4105・No.4108 相続税がかかる財産/かからない財産](https://www.nta.go.jp/taxes/shiraberu/taxanswer/sozoku/4108.htm)
- [No.4114 相続税の課税対象になる死亡保険金](https://www.nta.go.jp/taxes/shiraberu/taxanswer/sozoku/4114.htm)(500万円×法定相続人)
- [No.4103 相続時精算課税の選択](https://www.nta.go.jp/taxes/shiraberu/taxanswer/sozoku/4103.htm)(2,500万円+110万円基礎控除)
- [No.4508 直系尊属から住宅取得等資金の贈与を受けた場合の非課税](https://www.nta.go.jp/taxes/shiraberu/taxanswer/sozoku/4508.htm)(〜2026年12月31日)
- [No.4510 教育資金の一括贈与](https://www.nta.go.jp/taxes/shiraberu/taxanswer/zoyo/4510.htm)(2026年3月31日に制度終了)
- [相続登記の申請義務化について(法務省)](https://www.moj.go.jp/MINJI/minji05_00599.html) — 3年以内・過料10万円以下・経過措置(〜2027/3/31)、[相続人申告登記](https://www.moj.go.jp/MINJI/minji05_00602.html)、[登録免許税の免税措置](https://houmukyoku.moj.go.jp/homu/page7_000017.html)(〜2027/3/31)

> **免責:** 本サイトは一般的な情報の整理であり、個別の税務・法律判断の代わりにはなりません。税制は改正されるため、最終判断は税理士・弁護士・司法書士など専門家に相談してください。

## ローカルでの確認

ビルド不要です。`index.html` をブラウザで開くだけで動作します。

```bash
# 静的サーバーで確認する場合(任意)
python3 -m http.server 8080
# → http://localhost:8080/souzoku-guide/
```

## ファイル構成

```
.
├── README.md             # このファイル
├── render.yaml           # Render.com デプロイ設定(Blueprint)
├── docs/
│   └── spec.md           # 仕様書(v1.2)
└── souzoku-guide/
    ├── index.html        # メインページ(HTML/CSS/JS 全部入り)
    ├── touki.html        # 相続登記の手順ページ
    ├── favicon.svg       # サイトアイコン(家系図モチーフ)
    ├── favicon-64.png    # アイコン(PNG フォールバック)
    └── apple-touch-icon.png  # iOS ホーム画面用アイコン
```

## Render.comへのデプロイ

[render.yaml](render.yaml) を含めているため、**Blueprint** でそのままデプロイできます。

1. このリポジトリをGitHubにpushする
2. Renderのダッシュボードで **New + → Blueprint** を選択し、リポジトリを接続
3. `render.yaml` が自動検出され、静的サイトとしてデプロイされる

手動で設定する場合は以下のとおりです。

| 項目 | 値 |
|---|---|
| Type | Static Site |
| Build Command | `echo "static site — no build step"` |
| Publish Directory | `.`(リポジトリ直下の `index.html` が公開されます) |

## ライセンス・利用について

コンテンツの著作権は作成者に帰属します。内容は無保証です。税制改正の際は国税庁(https://www.nta.go.jp)の最新情報をご確認ください。
