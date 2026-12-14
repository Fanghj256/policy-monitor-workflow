**中文** · [English](README.en.md)

# 政策监测工作流

把公开通知整理成日、周、月报草稿。从周报里的截止日期，可以查回索引、变更记录和原始快照。**适用性判断、核校和签发由人负责。**

`Python 3.10+` · `离线演示仅用标准库` · `JSON / CSV / Markdown`

![第 46 周虚构样例。智能工厂申报通知从 HTML 快照进入变更表和周报草稿，签发前还要核对 17:00 的提交时限。](assets/readme/hero-zh.svg)

## 一条命令跑通离线演示

在仓库根目录运行，无需联网或安装第三方库。

```bash
python scripts/run_pipeline.py --demo
```

脚本读取 [4 份 HTML 快照](examples/sources/)，解析出 **8 条虚构条目**。演示的基准日固定为 **2026 年 11 月 12 日**，每次重建索引，8 条都记为 `added`。

```text
data/demo/raw/
├── raw.json              # 解析前的记录，含详情 HTML
└── health.csv            # 各信源的采集状态
examples/
├── items/                # 每条一个 JSON，含正文和抽取依据
└── outputs/
    ├── index.json
    ├── changes.csv
    ├── daily/2026-11-12.md
    ├── weekly/2026-W46.md
    └── monthly/2026-11.md
```

**试着核对一个截止时间。** [第 46 周周报](examples/outputs/weekly/2026-W46.md)的第 4 条信号是智能工厂申报通知。按标题在 [索引](examples/outputs/index.json) 中找到这条记录，以下节选自 `items` 数组。

```json
{
  "doc_id": "CITY-2026-57699d4f",
  "title": "关于组织开展2026年度示例市智能工厂梯度培育申报工作的通知",
  "publish_date": "2026-11-09",
  "deadline": "2026-12-05",
  "change": "added",
  "content_path": "examples/items/CITY-2026-57699d4f.json",
  "review": {
    "required": true,
    "reasons": ["核对申报对象、材料清单与截止时间"]
  }
}
```

打开 [条目正文](examples/items/CITY-2026-57699d4f.json)，对照 [HTML 快照](examples/sources/demo-economy-bureau.html) 中的「五、时间安排」。申报单位要在 **12 月 5 日 17:00 前**提交，区主管部门则要在 **12 月 12 日前**完成初审推荐。周报的截止日历只列了前一个日期。

## 从信源到草稿

![信源、原始快照、索引与变更、报告草稿四个阶段。可选导出到工作台，核校与签发由人完成。](assets/readme/pipeline-zh.svg)

### 比浏览器书签多留下什么？

| 回看时的问题 | 可以查什么 |
|---|---|
| 网页打不开了，当时写了什么？ | 在线模式抓到详情页后，`raw.json` 的 `html_path` 指向 `data/raw/html/` 下的快照。仅有列表信息时，先检查条目的 `extraction.html_available`。 |
| 同一份通知改过吗？ | 解析器按 URL 复用已有的 `doc_id`。在线模式对比上次索引，在 [changes.csv](examples/outputs/changes.csv) 的 `changed_fields` 中列出变动字段。标题、发布日期和正文都参与 `content_hash` 计算。 |
| 哪些字段需要复查？ | 沿 `content_path` 打开条目，查看 `extraction` 中的字段来源、置信度和警告，再按 `review.reasons` 核对原文。 |

**要保留历史，请另存每次的产物。** 重新采集同一信源的同一网址会复用快照路径，`changes.csv` 也只保存本次差异。`removed` 表示条目已从本地索引消失，不能据此认定发布机构撤回了文件。详见[数据结构](docs/architecture.md)。

## 导出到工作台（可选）

仓库已附[示例数据包](examples/outputs/workbench/)。演示命令不会刷新它，用以下命令重新导出。

```bash
python scripts/export_workbench.py
```

将 `examples/outputs/workbench/` **里面的内容**复制到 [agent-workbench-template](https://github.com/Fanghj256/agent-workbench-template) 的 `workbench/` 目录。数据包包含 `index.json`、`reports.json`、`annotations.json` 和每条记录的 `items/<id>/content.md`。

人工研判按 `doc_id` 写在输入索引同目录的 `overrides.json` 中。导出会重写 `annotations.json`，直接改它会丢失批注。见[工作台字段映射](docs/workflow.md)。

## 接入真实信源

安装在线模式需要的 `requests` 和 `PyYAML`。将[示例配置](sources/sources.example.yaml)复制为 `sources/sources.local.yaml`，Git 默认忽略该文件。

```bash
python -m pip install -r requirements.txt
```

示例中的 11 个信源均为虚构。先只启用一个，换成允许采集的公开网址，按页面调整链接匹配规则和正文选择器。支持 HTML 列表、JSON 接口和 RSS，标为 `manual` 的信源会跳过。配置完成后运行以下命令。

```bash
python scripts/run_pipeline.py --config sources/sources.local.yaml
```

先查 `data/raw/health.csv`，再抽查 `data/items/` 中的正文和 `outputs/` 下的报告。要导出这批数据，运行 `python scripts/export_workbench.py --index outputs/index.json`，结果写入 `outputs/workbench/`。

- **筛选与分类**　信源的 `keywords` 筛选标题，`taxonomy` 给已采集条目打主题标签。见[信源配置与排错](docs/sources.md)。
- **报告格式与周期**　修改[报告模板](templates/)调整版式。[report.py](scripts/report.py) 中的 `select_items` 默认按首次发现日编日报，按发布日期编周报和月报。见[定制指南](docs/customization.md)。

## 验证结果

在干净的 Git 工作区中运行[仓库 CI](.github/workflows/test.yml) 的离线检查。最后一条命令应无输出，若有差异，请核对示例产物的变化是否符合预期。

```bash
python -m unittest discover -s tests -v
python scripts/run_pipeline.py --demo
git diff --exit-code
```

## 使用边界与安全

- 摘要来自原文，排序依据预设规则。发布前由人核对文号、适用对象、材料和时限，审定措辞。脚本不自动发布，也不提供调度、推送或权限审计。
- 页面改版后需维护选择器。脚本不执行网页 JavaScript，不处理登录、验证码或扫描版 PDF 识别。
- 只加载可信配置。凭据、真实快照和内部批注请留在本地。分享前检查外部链接、嵌入的 HTML 和日志中的个人信息。参阅[安全策略与私密报告渠道](SECURITY.md)和[脱敏清单](docs/desensitization.md)。

## 许可

代码采用 [MIT](LICENSE)，文档、提示词和模板采用 [CC BY 4.0](LICENSE-docs)，示例数据采用 [CC0](LICENSE-data)。采集的网页版权归原权利人所有，使用或再分发前请核对站点条款、robots 规则和适用法律。
