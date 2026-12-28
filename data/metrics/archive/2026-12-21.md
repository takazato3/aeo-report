# 週次メトリクスレポート（2026-12-21）

## データ取得ステータス

- GSC: 取得成功（プロパティ: `https://app.ops-octopus.com/`、期間: 2026-11-23 〜 2026-12-20、行数: 2）
- GA4: 取得成功（ページ数: 2）

## a. ブログ記事別サマリー（GSC・直近28日）

| ページ | クエリ数 | impressions | clicks | 平均CTR | 平均掲載順位 |
|---|---|---|---|---|---|
| https://app.ops-octopus.com/blog/what-is-aeo.html | 2 | 5 | 0 | 0.0% | 57.2 |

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

- 分析結果：GSCは2行（what-is-aeoのみ、impressions 5・clicks 0・平均掲載順位57.2）で、機会クエリ・CTR改善候補・クエリギャップはいずれも該当なし。GA4のブログデータも0件のため、判断ロジック（CTR改善/リライト/新規生成）の発動条件を満たさず、分析不能扱いとしました。
- 改善バックログ：未処理だった「P2候補プール枯渇（2026-12-14発生）」を最優先で処理し、ページ種別の横展開で新規クエリ候補5件をP2へ追加、バックログから消し込み済み。残る「OpsOctopus実測データ挿入」はDeep Scan本番稼働待ちのため保留。
- 新規記事（2本）：`news-announcement-page-ai-search`（ニュース・お知らせページ）、`service-comparison-page-ai-search`（サービス比較ページ）。いずれも追加したP2候補から選定（既存P1のpress-release-ai-search / company-history-page-ai-search / ir-page-ai-search / competitor-ai-search-comparison / pricing-page-ai-search / product-spec-table-ai-search / structured-data-aeo等と内部リンクが張りやすいため）。P2→P1（2026-12-21昇格）をKEYWORD_MAP.mdに記録。残るP2は3件（資料請求・申込導線／リリースノート・更新履歴／無料トライアル・デモ案内）。
- WRITING_RHYTHM.md点検：話題テスト・漏出テスト（禁止語彙の検索、節末の進行予告確認）・拍・境界を実施。問題なし。
- `python build.py`：成功（記事51件、sitemap.xml 59件）。ビルド出力として llms.txt・sitemap.xml・data/build_state.json・blog/index.html が更新されています。
- SNS：X投稿ドラフトを各記事2案（計4案）sns/x-queue.mdに追記。新規記事2本のためnote記事ドラフトを1本生成。x-queue.mdに[x]項目はなく、移動対象なし。
