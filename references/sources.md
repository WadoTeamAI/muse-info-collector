# 出典一覧

一次情報（公式・公的・原典・講義・上流）は14本、そのうち Web の公式・公的は11本です。補助は数えていません。

| ID | 種別 | 名前 | URL・所在 | 取得日 | 使った所 |
|---|---|---|---|---|---|
| S1 | 公式 | Google 検索ヘルプ「Create an alert」 | https://support.google.com/websearch/answer/4815696 | 2026-12-07 | knowledge 探す・例外、reference 回し方 |
| S2 | 公式 | Google 検索ヘルプ「Refine Google searches」 | https://support.google.com/websearch/answer/2466433 | 2026-12-07 | knowledge 探す、reference 検索語の組み方 |
| S3 | 公式 | Google 検索ヘルプ「Narrow your search results with filters」 | https://support.google.com/websearch/answer/142143 | 2026-12-07 | knowledge 探す |
| S4 | 公式 | RSS Advisory Board「RSS 2.0 Specification」 | https://www.rssboard.org/rss-specification | 2026-12-07 | knowledge 日付・同じ記事の見分け方 |
| S5 | 公的 | IETF「RFC 9309: Robots Exclusion Protocol」 | https://www.rfc-editor.org/rfc/rfc9309.html | 2026-12-07 | knowledge 取りに行ってよいか、させないこと |
| S6 | 公的 | 総務省「インターネット上に流通する真偽の不確かな情報」（安心・安全なインターネット利用ガイド） | https://www.soumu.go.jp/use_the_internet_wisely/special/fakenews/ | 2026-12-07 | knowledge 確かめる・確かさの6段階 |
| S7 | 原典 | Mike Caulfield「SIFT (The Four Moves)」 | https://hapgood.us/2019/06/19/sift-the-four-moves/ | 2026-12-07 | knowledge 確かめる、SKILL Step 3 |
| S8 | 公式 | Claude Platform Docs「Web search tool」 | https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool | 2026-12-07 | knowledge 日付の採り方（page_age は最終更新）、引用 |
| S9 | 公式 | Claude Code Docs「Run prompts on a schedule」 | https://code.claude.com/docs/en/scheduled-tasks | 2026-12-07 | knowledge 定期で回す、reference 回し方 |
| S10 | 公式 | Claude Platform Docs「Skill authoring best practices」 | https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices | 2026-12-07 | 構成（目次・1段・型・3場面の評価・複数モデル） |
| S11 | 公式 | Claude Code Docs「Extend Claude with skills」 | https://code.claude.com/docs/en/skills | 2026-12-07 | 置き場所・`/名前` で呼ぶ |
| S12 | 講義 | スクール講義（要点） | 非公開（要点のみ） | 2026-12-07 | knowledge 現場の要点・関係の3段階 |
| S13 | 上流 | 上流の原本（比較） | 非公開（要点のみ） | 2026-12-07 | benchmark 上流、knowledge 位置・まとめ方 |
| S14 | 上流 | 上流の共通ナレッジ（要点） | 非公開（要点のみ）。上流 commit 763e29863e | 2026-12-07 | knowledge 個別URL・足りない日は埋めない・日付の基準・提供予定の区別・取れない≠無い |
| S15 | 補助 | 公開スキル「last30days」（SKILL.md） | https://github.com/mvanhorn/last30days-skill | 2026-12-07 | benchmark 上位の事例、knowledge 取れなかった所・材料の中の指示（公開の線引きの例として） |
| S16 | 補助 | おさる式の講座資料（考え方の比較） | 非公開（要点のみ） | 2026-12-07 | benchmark おさる式、knowledge 定期の前に手で回す |
| S17 | 補助 | 公開記事の検索結果（おさる式 AI社員・情報収集の自動化） | 検索のみ（本文は開いていない） | 2026-12-07 | benchmark おさる式「公開情報なし」の確認 |

## 使った所の補足

- 上流ミラー: 候補8件のうち、ニュースまとめの原本と、ネタ選びの審査の参照ファイルの2本を読んだ（commit 763e29863e）。使ったのは判断の基準だけで、社内の数字・人名・固有の手順は入れていない
- 文化庁の引用のページは取得できなかった（404・403）。引用の条件はスキル本文に書かず「公式の最新ページで本人が確かめる」とした
