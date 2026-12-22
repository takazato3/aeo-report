# 週次メトリクスレポート（2026-12-14）

## データ取得ステータス

- GSC: 取得成功（プロパティ: `https://app.ops-octopus.com/`、期間: 2026-11-16 〜 2026-12-13、行数: 2）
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

- 分析結果：GSCは2行（what-is-aeoのみ、impressions 12・clicks 0）で、機会クエリ・CTR改善候補・クエリギャップはいずれも該当なし。GA4のブログデータも0件のため、判断ロジック（CTR改善/リライト/新規生成）の発動条件を満たさず、分析不能扱いとしました。
- 改善バックログ：未処理で着手可能な項目はなし（残る「OpsOctopus実測データ挿入」はDeep Scan本番稼働待ちのため保留）。
- 新規記事（1本）：`partner-agency-page-ai-search`（パートナー・代理店ページはAIの回答にどう使われうるか）。KEYWORD_MAP.mdのP2から選定（既存P1の case-study-ai-citation / company-profile-page-ai / contact-support-page-ai-search / review-site-ai-search / structured-data-aeo と内部リンクが張りやすいため）。P2→P1（2026-12-14昇格）を記録。
- P2プールが空になったため、次回の候補棚卸しをCONTENT_AUTOPILOT.mdの改善バックログに追記。
- WRITING_RHYTHM.md点検：話題テスト・漏出テスト・拍・境界を実施。問題なし。
- `python build.py`：成功（記事49件、sitemap.xml 57件）。
- SNS：X投稿ドラフト2案を sns/x-queue.md に追記。新規記事は1本のためnote記事は生成せず。x-queue.mdに[x]項目はなく、移動対象なし。
