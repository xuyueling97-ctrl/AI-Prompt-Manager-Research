# enadorry のキャラクターイラスト用プロンプトの比較研究

[中文版](README_zh.md) · [研究報告書 PDF](reports/report-ja.pdf) · [クレジットと許諾範囲](CREDITS.md)

公開先 — [X の研究投稿](https://x.com/xuyueling97/status/2128443360621076973) · [bilibili の中国語記事](https://www.bilibili.com/opus/1277569684709834755)

Qwen Image 2.1 Turbo と ComfyUI 0.42.1 を用い、enadorry 氏の原文 A、短縮版 B、再構成版 C を比較しました。成人の植物学者1人を文章で指定し、10個のシードそれぞれで3形式を1枚ずつ、計30枚生成しました。

| 指標 | A 原文 | B 短縮版 | C 再構成版 |
| --- | ---: | ---: | ---: |
| 生成成功 | 10/10 | 10/10 | 10/10 |
| 画像1枚当たりの入力トークン（テンプレート込み） | 4,232 | 1,548 | 1,604 |
| A に対する削減率 | 0% | 63.42% | 62.10% |
| 描画内容の要件 O06 | 0/10 | 10/10 | 10/10 |
| 7項目の平均点（5点満点） | 1.614 | 4.329 | 4.386 |
| サーバー処理時間の平均（秒） | 27.75 | 16.58 | 16.68 |
| 厳密な純白 O05 / 総合合格 | 0/10 / 0/10 | 0/10 / 0/10 | 0/10 / 0/10 |

10組すべてで B と C の7項目の点数が A を上回りました。C は B に対して5勝3分2敗でした（探索的な両側正確符号検定、Holm 補正後 p = 0.4531）。B/C の順位は評価モデルと集計方法により変わりました。処理時間にはバッチ分割やキャッシュ状態の影響があり得ます。純白からのずれの原因と原作者の生成環境は UNKNOWN です。結果の適用範囲は今回のモデル、ワークフロー、キャラクター、シードです。[方法とデータ](experiment/evaluation-method.md) · [研究の限界](experiment/limitations.md)

原プロンプト作成者は **enadorry** 氏です。研究責任者の [xuyueling97-ctrl](https://github.com/xuyueling97-ctrl) が企画、実験実施、作業調整、最終判断を担当しました。GPT / Codex は研究設計、分析、技術確認、公開資料の編集を支援し、GPT-6.2、Haiku 5.5、Qwen 3.8 Flash が独立採点を担当しました。[クレジット](CREDITS.md)

原作者の公開情報。[X プロフィール](https://x.com/scarlet_shuu) · [GitHub リポジトリ](https://github.com/enadorry/-character_prompt.md) · [配布サイト](https://character.prompt.enadorry.dev/) · [X の元の投稿](https://x.com/scarlet_shuu/status/2127646369011957814)

原作者の許諾に基づき、実験時の B/C プロンプト全文、日本語・中国語の研究報告書、実験データ、比較用の生成画像を GitHub で無償公開できます。X と bilibili での研究結果の公開も許諾範囲です。商用利用および第三者への再許諾には別途許諾が必要です。

実験の A 原文は固定版とのバイト一致を確認済みです。[出典の照合](prompts/original-source.md) · [A の原文固定版（a91d07a）](https://github.com/enadorry/-character_prompt.md/blob/a91d07a0232b475e77ff7cbee21768b202ddd020/character-prompt.md)
