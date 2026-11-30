# 週次メトリクスレポート（2026-11-30）

## データ取得ステータス

- GSC: 取得成功（プロパティ: `https://app.ops-octopus.com/`、期間: 2026-11-02 〜 2026-11-29、行数: 2）
- GA4: 取得成功（ページ数: 2）

## a. ブログ記事別サマリー（GSC・直近28日）

| ページ | クエリ数 | impressions | clicks | 平均CTR | 平均掲載順位 |
|---|---|---|---|---|---|
| https://app.ops-octopus.com/blog/what-is-aeo.html | 2 | 11 | 0 | 0.0% | 65.0 |

## b. 機会クエリ（impressions >= 10 かつ 掲載順位 11〜20）

該当するクエリはありませんでした。

## c. CTR改善候補（impressions >= 20 かつ ctr < 2.0%）

該当するクエリはありませんでした。

## d. クエリギャップ（GSCに出るが対応記事がないクエリ／KEYWORD_MAP.mdのP2と突合）

簡易的な文字列一致による突合のため、参考情報として扱うこと（記事化の要否は人間またはClaudeの判断で最終確認する）。

該当するクエリはありませんでした。

## e. GA4データ（直近28日）

ブログページ（/blog/配下）のデータがありませんでした。

### detail.htmlの参考値

注記: GA4の標準Data APIでは「どのブログ記事からdetail.htmlへ遷移したか」というセッション内の経路（ファネル）は取得できない（BigQueryエクスポートまたはExploreのファネル探索が必要）。以下はdetail.html単体のセッション数・エンゲージメント率の参考値。
- detail.htmlのデータが見つかりませんでした。

## 今週の実施アクション

- データ状況：GSC・GA4とも取得成功だが、機会クエリ（b）・CTR改善候補（c）・
  クエリギャップ（d）のいずれも該当なし。CTR改善/リライト/新規生成の通常判断
  ロジックから実施できるアクションが0件だったため、改善バックログを確認。
- バックログ処理（最優先・1件）：KEYWORD_MAP.mdのP2候補プール枯渇
  （2026-11-23時点で記録された項目）を処理。ページ種別の横展開で新規P2候補
  5件（会社沿革ページ／パートナー・代理店ページ／ポッドキャスト／料金ページ・
  価格表／お問い合わせ・サポートページ）を棚卸しし追加。詳細はCONTENT_AUTOPILOT.md
  の改善バックログを参照。
- 新規記事生成（2本・P2→P1昇格）：内部リンクが特に張りやすい2件を記事化。
  1. `blog/posts/pricing-page-ai-search.md`（料金ページ・価格表はAIにどう
     参照されているのか）— product-spec-table-ai-search / structured-data-aeo /
     faq-pages-ai-search / competitor-ai-search-comparison へリンク
  2. `blog/posts/contact-support-page-ai-search.md`（お問い合わせ・サポート
     ページはAIにどう参照されているのか）— company-profile-page-ai /
     faq-pages-ai-search / author-profile-ai-search へリンク
  KEYWORD_MAP.mdでP2→P1昇格（2026-11-30）を記録済み。残り3件はP2としてプールに保持。
- WRITING_RHYTHM.mdの点検手順（話題テスト・漏出テスト等）を2記事に実施済み。
- `python build.py` 実行済み・ビルド成功（blog記事46件、sitemap 54件）。
- SNS転用：新規記事2本について、各2案のX投稿ドラフトを`sns/x-queue.md`の
  未投稿セクション末尾に追記。新規記事が2本以上のため、note記事ドラフトを
  `sns/note-drafts/2026-11-30-pricing-and-contact-support-pages.md`として新規生成。
  x-queue.mdに`[x]`済み項目がなかったため、x-posted.mdへの移動は実施なし。

