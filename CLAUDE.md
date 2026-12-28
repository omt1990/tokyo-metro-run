# 東京メトロラン — セッションの入口

⚠️ **このリポジトリは PUBLIC です。** 個人情報・他プロジェクトの内部事情・参加者の氏名を書かないこと。

## 最初に読む

| ファイル | 中身 |
|---|---|
| **`DOCS.md`** | 仕様と設計の正本（ゲームルール／技術スタック／データモデル／デプロイ手順） |
| **`docs/product-mission.md`** | ★ **このプロダクトが何のためにあるか。**機能の優先度を決めるときはここに戻る |

## 用語の注意

★ 「**ミッション**」はこのプロダクトで**2つの意味**を持つ。混同しないこと。

| 語 | 意味 | 場所 |
|---|---|---|
| **ミッション（ゲーム内）** | プレイヤーが達成するお題。ミッションビンゴのマス | `DOCS.md` §1, §4 |
| **プロダクトミッション** | このプロダクトの存在理由 | `docs/product-mission.md` |

## 原則の文書（作業の前に読む）

- 誰の何のための物か・やらないこと: @docs/PRODUCT.md
- 見た目と言葉の原則: @docs/DESIGN.md
- 守るもの: @docs/SECURITY.md
- 変更を確かめるとき: `.claude/skills/verify/SKILL.md`

## 現在地（2026-12-28）

- 2026-12-28 原則の文書（`docs/PRODUCT.md`・`docs/DESIGN.md`・`docs/SECURITY.md`）と、確かめ方のスキルを足した。コードは変えていない
- **2026-10-20 SEO/Search Console**：`index.html` に canonical・OGP（`assets/og.jpg`）・Twitter カード、`robots.txt`・`sitemap.xml`（トップ・terms・privacy）を追加し `firebase deploy --only hosting` で反映。Search Console（omata.yusuke1990）に `https://tokyo-metro-run.web.app/` を登録。検証メタは index.html にあり、**このプロパティ専用の値**（vercel.app の4サイトとは別の値。削除すると所有権が失効する）

- 検収で見つかった致命2件（作成画面の時刻初期値が UTC で即終了／全体上書き保存で同時操作時に記録消失）を修正。
  状態変更はすべて `fbUpdate`（transaction）経由に統一した
- あわせて：終了・離脱の確認、終了後の順位と優勝表示、盤の文字拡大とピンチ拡大の解禁、375px のヘッダー折返し、
  状態表示の日本語化、効かない設定（ゴールペナルティ・ミッション選択）の撤去、CDN のバージョン固定、
  招待コード6文字保証、`?code=XXXXXX` での参加リンク
- デモ（?demo=1）で到着・ミッション記録・375px 表示・参加リンクを確認。transaction 経路の実機2台テストは未実施
- Firebase へのデプロイは手動（`firebase deploy`）。push とデプロイは別
- 残課題は `~/ai-projects/audits/2026-10-13-tokyo-metro-run/AUDIT.md`（ルール判断が要る5点・データ作り直し・NORI 版）

## 現在のフェーズ

**仲間内で遊ぶ MVP。** 将来的に一般化・アプリ化したい、という位置づけ。
→ 機能を足すか迷ったら `docs/product-mission.md` の「現フェーズの判断基準」を見る。

## 受容済みリスク（2026-09-06 全体監査 B-10）

`database.rules.json` は `games_v6/$code` を `auth != null` で読み書き許可している。
匿名認証を有効にしてあるため、**Firebase に匿名サインインできる人なら誰でも、
6桁コードを総当たりして他人のゲーム状態を読み書きできる**。

これを直さないと決めた理由：格納しているのは友人同士で遊ぶ一時的なゲーム状態だけで、
個人情報も課金もなく、荒らされても新しい部屋を作り直せば済むため。
直すとしたら「部屋の作成者 uid を持たせて書き込みを本人に限る」または「匿名認証を切る」。

`index.html` の Firebase Web API キーが公開されている件は**別の話で、こちらは問題ない**。
Firebase の Web API キーは公開前提の識別子であり、アクセス制御はルール側が担う設計。
週次スキャンの警告は `audits/.secscan-baseline.txt` に登録して止めた（2026-09-06）。
