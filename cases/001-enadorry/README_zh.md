# enadorry 角色插画提示词比较研究

[日本語](README_ja.md) · [研究报告 PDF](reports/report-zh.pdf) · [贡献与权限范围](CREDITS.md)

对外发布 — [X 研究帖](https://x.com/xuyueling97/status/2128443360621076973) · [bilibili 中文文章](https://www.bilibili.com/opus/1277569684709834755)

在同一 Qwen Image 2.1 Turbo、ComfyUI 0.42.1 文生图流程中，使用原创成年植物学者的文字设定和 10 个配对种子，比较 enadorry 原版 A、精简版 B 和重构版 C。每个种子为每组生成一张，合计 30 张。

| 指标 | A 原版 | B 精简 | C 重构 |
| --- | ---: | ---: | ---: |
| 生成成功 | 10/10 | 10/10 | 10/10 |
| 每图编码 Token（含模板） | 4,232 | 1,548 | 1,604 |
| 相对 A 缩减 | 0% | 63.42% | 62.10% |
| 内容限制 O06 | 0/10 | 10/10 | 10/10 |
| 七维均分（满分 5） | 1.614 | 4.329 | 4.386 |
| 平均服务端耗时（秒） | 27.75 | 16.58 | 16.68 |
| 精确纯白 O05 / 完整验收 | 0/10 / 0/10 | 0/10 / 0/10 | 0/10 / 0/10 |

B、C 在本轮 10 组配对中七维汇总都高于 A。C 对 B 为 5 胜、3 平、2 负，探索性双侧精确符号检验经 Holm 调整后 p = 0.4531。三位评审对 B/C 的排序不一致。计时受分批和缓存影响，纯白偏差成因及作者原始生成环境均为 UNKNOWN。结果的适用范围为本次模型、工作流、角色与种子。[方法和数据索引](experiment/evaluation-method.md) · [局限](experiment/limitations.md)

原提示词由 **enadorry** 创作。研究发起、实验执行、任务调度和最终决策由研究负责人 [xuyueling97-ctrl](https://github.com/xuyueling97-ctrl) 负责。GPT / Codex 参与研究设计、分析、技术复核和公开资料编排，GPT-6.2、Haiku 5.5 和千问 3.8 Flash 提供有效的独立评分。[贡献记录](CREDITS.md)

作者来源。[X 主页](https://x.com/scarlet_shuu) · [原始 GitHub 仓库](https://github.com/enadorry/-character_prompt.md) · [提示词网站](https://character.prompt.enadorry.dev/) · [原帖](https://x.com/scarlet_shuu/status/2127646369011957814)

原作者已许可在 GitHub 免费公开本次实验的 B/C 冻结提示词全文、中日双语研究报告、实验数据与对照生成图像。X 和 bilibili 的研究成果公开也在许可范围内。商业使用及第三方再授权须另获授权。

实验 A 组正文已与作者仓库固定版本逐字节核验。[来源校验](prompts/original-source.md) · [A 组原文固定版本（a91d07a）](https://github.com/enadorry/-character_prompt.md/blob/a91d07a0232b475e77ff7cbee21768b202ddd020/character-prompt.md)
