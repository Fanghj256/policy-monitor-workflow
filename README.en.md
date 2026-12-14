[中文](README.md) · **English**

# Policy Monitor Workflow

Turn public notices into daily, weekly and monthly report drafts. Trace a deadline in a weekly report back to the index, change log and original HTML. **People decide what applies, check the facts and sign off.**

`Python 3.10+` · `Offline demo · no dependencies` · `JSON / CSV / Markdown`

![Fictional week 46 example. A smart factory notice goes from HTML snapshot to change log to weekly draft. A reviewer checks the 17:00 cutoff before sign-off.](assets/readme/hero-en.svg)

## Run the offline demo

From the repository root, run one command. No network connection or third-party packages are required.

```bash
python scripts/run_pipeline.py --demo
```

The demo reads [four HTML snapshots](examples/sources/) and extracts **eight fictional items**. The reporting date defaults to **November 12, 2026**. Each demo run rebuilds the index from scratch, so all eight items appear as `added`.

```text
data/demo/raw/
├── raw.json              # Records with embedded HTML
└── health.csv            # Fetch status by source
examples/
├── items/                # One JSON file per item with text and extraction details
└── outputs/
    ├── index.json
    ├── changes.csv
    ├── daily/2026-11-12.md
    ├── weekly/2026-W46.md
    └── monthly/2026-11.md
```

**Check a deadline.** The fourth highlight in the [week 46 draft](examples/outputs/weekly/2026-W46.md) is a call for smart factory applications. Look up the title in the [index](examples/outputs/index.json). Here are selected fields from its `items` array. The sample data, report templates and linked guides are in Chinese.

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

Compare the [full record](examples/items/CITY-2026-57699d4f.json) with section five (时间安排) of the [HTML snapshot](examples/sources/demo-economy-bureau.html). Applicants must submit **before 17:00 on December 5**. District officials have a separate **December 12** deadline for preliminary review. The weekly calendar lists only the first date.

## From sources to drafts

![Sources, raw snapshots, index and diffs, then report drafts. An optional branch exports to the workbench. Review and sign-off stay with people.](assets/readme/pipeline-en.svg)

### What a bookmark leaves out

| Question | Where to look |
|---|---|
| What did the page say before the link broke? | When the fetcher retrieves the full page, `html_path` in `raw.json` points to the snapshot under `data/raw/html/`. Check `extraction.html_available` in the item to see whether the parser had HTML to work with. |
| Has this notice changed? | The parser reuses the existing `doc_id` for the same URL. Live runs compare against the previous index and list differences in the `changed_fields` column of [changes.csv](examples/outputs/changes.csv). The title, publication date and body all contribute to `content_hash`. |
| Which fields need a second look? | Follow `content_path` to the item file. Its `extraction` object records field sources, confidence and warnings. Use `review.reasons` to guide the check against the original. |

**Save a copy of each run if you need a history.** Fetching the same URL from the same source reuses the snapshot path. The CSV contains only the latest comparison. A `removed` row means the item left the local index. It does not establish that the publisher withdrew the notice. See the [data model](docs/architecture.md).

## Export to the workbench (optional)

The repository includes a [sample package](examples/outputs/workbench/). The demo leaves it untouched. Use this command to rebuild it.

```bash
python scripts/export_workbench.py
```

Copy the **contents** of `examples/outputs/workbench/` into the `workbench/` directory of [agent-workbench-template](https://github.com/Fanghj256/agent-workbench-template). The package includes `index.json`, `reports.json`, `annotations.json` and one `items/<id>/content.md` per item.

Keep decisions in `overrides.json` next to the input index, keyed by `doc_id`. The exporter rewrites `annotations.json`, so direct edits there will be lost. See the [workbench field mapping](docs/workflow.md).

## Connect live sources

Install `requests` and `PyYAML` for live runs. Copy the [sample configuration](sources/sources.example.yaml) to `sources/sources.local.yaml`, which Git ignores.

```bash
python -m pip install -r requirements.txt
```

All 11 example sources are fictional. Start with one enabled source, enter a public URL you have permission to fetch and adapt its link pattern and body selector. The fetcher handles HTML listings, JSON APIs and RSS. It skips sources marked `manual`. Run the pipeline with your edited configuration.

```bash
python scripts/run_pipeline.py --config sources/sources.local.yaml
```

Check `data/raw/health.csv` first, then spot-check the text in `data/items/` and drafts under `outputs/`. To export these results to `outputs/workbench/`, run `python scripts/export_workbench.py --index outputs/index.json`.

- **Filtering and tagging.** Source-level `keywords` filter titles. The `taxonomy` assigns topics after collection. See the [source guide and troubleshooting steps](docs/sources.md).
- **Layout and reporting periods.** Edit the [report templates](templates/) for layout. By default, `select_items` in [report.py](scripts/report.py) groups daily items by the date first seen and weekly and monthly items by publication date. See the [customization guide](docs/customization.md).

## Verify the results

Run the [CI checks](.github/workflows/test.yml) offline in a clean Git working tree. The last command should produce no output. If it shows a diff, check whether the changes to the sample files were intentional.

```bash
python -m unittest discover -s tests -v
python scripts/run_pipeline.py --demo
git diff --exit-code
```

## Limits and security

- The scripts take summaries from the source text and rank items using fixed rules. Before publication, verify document numbers, eligibility, required materials and deadlines, then approve the wording. Publishing, scheduling, notifications and access auditing are outside the workflow.
- Maintain selectors as sites change. The scripts do not run page JavaScript, handle logins or CAPTCHAs, or perform OCR on scanned PDFs.
- Load only trusted configurations. Keep credentials, live snapshots and internal notes local. Check external links, embedded HTML and personal data in logs before sharing. See the [security policy and private reporting instructions](SECURITY.md) and [redaction checklist](docs/desensitization.md).

## Licenses

[MIT](LICENSE) covers code, [CC BY 4.0](LICENSE-docs) covers documentation, prompts and templates, and [CC0](LICENSE-data) covers example data. Rights to fetched pages remain with their respective owners. Check site terms, robots directives and applicable law before use or redistribution.
