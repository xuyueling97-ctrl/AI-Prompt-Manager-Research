# enadorry 角色插画提示词比较 / キャラクターイラスト用プロンプトの比較

[中文版](README_zh.md) · [日本語版](README_ja.md) · [作者署名与贡献 / クレジット](CREDITS.md)

公开发布 / 公開先 — [X 研究帖 / 研究投稿](https://x.com/xuyueling97/status/2128443360621076973) · [bilibili 中文文章 / 中国語記事](https://www.bilibili.com/opus/1277569684709834755)

PC-P1-R1 使用同一 Qwen Image 2.1 Turbo 流程，以 10 个配对种子比较三种提示词，共 30 张。B/C 的编码 Token 比 A 少 63.42% / 62.10%。三组都未达到精确纯白背景要求，B/C 的主观排序随评审者和汇总口径变化。

同一の Qwen Image 2.1 Turbo ワークフローで、10個の共通シードを用い、3形式で30枚を生成しました。B/C の入力トークンは A より63.42% / 62.10%少なく、厳密な純白背景を満たした画像はありません。B/C の主観評価の順位は、評価モデルや集計方法により変わりました。

- [研究报告 PDF（中文）](reports/report-zh.pdf) · [研究報告書 PDF（日本語）](reports/report-ja.pdf)
- [A 组来源](prompts/original-source.md) · [B 冻结正文](prompts/prompt-B.txt) · [C 冻结正文](prompts/prompt-C.txt) · [共用后缀](prompts/shared-context.txt)
- [实验参数](experiment/parameters.json) · [逐图结果](experiment/results.csv) · [三方逐图评分](experiment/reviewer-scores.csv) · [方法与复现](experiment/evaluation-method.md) · [局限](experiment/limitations.md) · [样图](examples/README.md)
- [文件校验 / ファイルの検証](manifest.sha256)

原提示词作者 / 原プロンプト作成者 **enadorry**。[X](https://x.com/scarlet_shuu) · [GitHub](https://github.com/enadorry/-character_prompt.md) · [Prompt Shelf](https://character.prompt.enadorry.dev/) · [原帖 / 元の投稿](https://x.com/scarlet_shuu/status/2127646369011957814)。

研究负责人 / 研究責任者 [xuyueling97-ctrl](https://github.com/xuyueling97-ctrl)。[A 组原文固定版本（a91d07a）](https://github.com/enadorry/-character_prompt.md/blob/a91d07a0232b475e77ff7cbee21768b202ddd020/character-prompt.md) / [A の原文固定版（a91d07a）](https://github.com/enadorry/-character_prompt.md/blob/a91d07a0232b475e77ff7cbee21768b202ddd020/character-prompt.md)

原作者已许可在 GitHub 免费公开本次实验的 B/C 冻结提示词全文、中日双语研究报告、实验数据与对照生成图像。X 和 bilibili 的研究成果公开也在许可范围内。商业使用及第三方再授权须另获授权。

原作者の許諾に基づき、実験時の B/C プロンプト全文、日本語・中国語の研究報告書、実験データ、比較用の生成画像を GitHub で無償公開できます。X と bilibili での研究結果の公開も許諾範囲です。商用利用および第三者への再許諾には別途許諾が必要です。
