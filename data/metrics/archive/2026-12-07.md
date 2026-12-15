# 週次メトリクスレポート（2026-12-07）

## データ取得ステータス

- GSC: 取得成功（プロパティ: `https://app.ops-octopus.com/`、期間: 2026-11-09 〜 2026-12-06、行数: 2）
- GA4: 取得成功（ページ数: 2）

## a. ブログ記事別サマリー（GSC・直近28日）

| ページ | クエリ数 | impressions | clicks | 平均CTR | 平均掲載順位 |
|---|---|---|---|---|---|
| https://app.ops-octopus.com/blog/what-is-aeo.html | 2 | 12 | 0 | 0.0% | 65.3 |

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
- バックログ処理：CONTENT_AUTOPILOT.mdの改善バックログを確認したが、唯一の
  未処理項目（OpsOctopus実測データ・レポート画像の記事への挿入）はDeep Scan
  本番稼働待ちで引き続き着手不可のため、処理可能な項目なしと判断。
- 新規記事生成（2本・P2→P1昇格）：KEYWORD_MAP.mdのP2プール（会社沿革ページ／
  パートナー・代理店ページ／ポッドキャストの3件）のうち、既存P1記事との内部
  リンクが特に張りやすい2件を記事化。
  1. `blog/posts/company-history-page-ai-search.md`（会社沿革ページはAIにどう
     参照されているのか）— company-profile-page-ai / press-release-ai-search /
     primary-source-ai-search / brand-name-ai-search へリンク
  2. `blog/posts/podcast-ai-search.md`（ポッドキャストはAIの回答にどう使われる
     のか）— video-youtube-ai-search / employee-interview-ai-search /
     seminar-webinar-ai-search / structured-data-aeo へリンク
  KEYWORD_MAP.mdでP2→P1昇格（2026-12-07）を記録済み。残り1件
  （パートナー・代理店ページ）はP2としてプールに保持。
- WRITING_RHYTHM.mdの点検手順（話題テスト・漏出テスト等）を2記事に実施済み。
- `python build.py` 実行済み・ビルド成功（blog記事48件、sitemap 56件）。
- SNS転用：新規記事2本について、各2案のX投稿ドラフトを`sns/x-queue.md`の
  未投稿セクション末尾に追記。新規記事が2本以上のため、note記事ドラフトを
  `sns/note-drafts/2026-12-07-company-history-and-podcast.md`として新規生成。
  x-queue.mdに`[x]`済み項目がなかったため、x-posted.mdへの移動は実施なし。
  未投稿件数は62件（5件以上）のため補充は不要と判断。

