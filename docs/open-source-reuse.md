# 中文润色的开源复用候选

本项目的[语境判断和改写规则](../SKILL.md)负责最终稿。检查工具适合先指出可定位的问题，再由人工或技能结合语境复核。

| 项目 | 许可证 | 可复用部分 | 接入方式 |
| --- | --- | --- | --- |
| [textlint](https://github.com/textlint/textlint) | [MIT](https://github.com/textlint/textlint/blob/master/LICENSE) | Markdown 文本检查与自定义规则接口 | 为已确认的标点、术语和格式规则添加中文规则，输出位置和提示。 |
| [LanguageTool](https://github.com/languagetool-org/languagetool) | [LGPL-2.1](https://github.com/languagetool-org/languagetool/blob/master/COPYING.txt) | 基于规则的语言检查及[中文模块](https://github.com/languagetool-org/languagetool/tree/master/languagetool-language-modules/zh) | 用中文样例先核实规则覆盖，需处理内部原稿时使用本地运行方式。 |

## 可直接使用的回归样例

| 语境 | 输入 | 必须保留的内容与验收口径 |
| --- | --- | --- |
| 个人表达 | 我后来又去看了一次。人还是很多，可我喜欢门口那棵树。 | 保留第一人称、第二次到访和对树的具体偏好。 |
| 商业说明 | 为确保充分发挥该工具的价值，请在周五 18:00 前将 CSV 上传至项目目录。 | 清理空泛措辞，保留周五 18:00、CSV 格式和上传位置。 |
| 正式报告 | 抽查 12 条记录，发现 2 条缺失日期。 | 保留样本数和缺失数，不把抽查结论推广到全部记录。 |

检查器输出作为待复核提示。验收时同时检查语境、原意、数字、专名和证据。当前技能文件无需安装上述工具即可使用。
