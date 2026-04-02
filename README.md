# WeChat Article Extractor

Extract WeChat public account (微信公众号) articles to clean Markdown files with images and metadata.

## Why This Exists

WeChat articles are notoriously difficult to archive:
- Direct scraping is blocked by bot detection (环境异常 CAPTCHA)
- HTTP requests get empty JavaScript-rendered shells
- Headless browsers trigger anti-bot measures

This skill works around these limitations by automatically finding mirror copies on aggregator sites, then extracting clean content.

## How It Works

1. Attempts direct fetch (works ~10% of the time)
2. If blocked, searches for mirror copies on aggregator sites (53ai.com, ofweek.com, juejin.cn, etc.)
3. Downloads mirror HTML and extracts article content, images, and metadata
4. Outputs clean Markdown with proper formatting

## Quick Start

### 1. Prerequisites

- **Python 3.8+** (no third-party packages needed)
- **curl** (usually pre-installed)
- An AI agent/bot platform that supports: web fetch, web search, and shell command execution

### 2. Install

Clone this repo and copy the skill directory to your agent's skills folder:

```bash
git clone https://github.com/your-username/wechat-article-extractor.git
cp -r wechat-article-extractor /path/to/your/agent/skills/
```

Or if your agent supports skill installation from a URL:

```bash
# Example: WorkBuddy
# cp -r wechat-article-extractor ~/.workbuddy/skills/

# Example: OpenClaw
# cp -r wechat-article-extractor ~/.openclaw/skills/
```

### 3. Verify

```bash
python3 /path/to/skills/wechat-article-extractor/scripts/extract_wechat.py --test
```

Expected output: `All tests passed ✓`

### 4. Use

Share a WeChat article URL with your agent:

> "Save this article: https://mp.weixin.qq.com/s/example123"

The skill triggers automatically on `mp.weixin.qq.com` URLs.

### Trigger Phrases

- Any `mp.weixin.qq.com` URL
- "extract wechat article" / "提取公众号文章"
- "save wechat article" / "保存公众号文章"
- "archive wechat" / "归档微信文章"

## Standalone Script Usage

The Python extraction script can also be used independently (without the AI agent skill layer):

```bash
# Extract from a downloaded HTML file
python3 scripts/extract_wechat.py article.html output.md

# With source URL included in metadata
python3 scripts/extract_wechat.py article.html output.md --source "https://mp.weixin.qq.com/s/..."

# Run self-tests
python3 scripts/extract_wechat.py --test

# Pipeline: download + extract in one shot
curl -s -L "https://mirror-site.com/article.html" | python3 scripts/extract_wechat.py /dev/stdin output.md
```

### Exit Codes

| Code | Meaning |
|:---|:---|
| 0 | Success |
| 1 | Usage error |
| 2 | File not found or unreadable |
| 3 | Extraction failed (no content found) |

### Script Output

When an output file is specified, the script prints a JSON summary to stdout:

```json
{
  "status": "ok",
  "output": "/tmp/output.md",
  "title": "Article Title",
  "chars": 12345,
  "images": 6
}
```

## Output Format

```markdown
# Article Title

**作者：** Author Name
**来源：** 微信公众号「Account Name」
**日期：** 2024-01-15
**原文：** https://mp.weixin.qq.com/s/...

---

Full article content with images preserved...
```

## Supported Mirror Sites

| Site | Best For | Reliability |
|:---|:---|:---|
| 53ai.com | General articles | ★★★★★ |
| mp.ofweek.com | Tech articles | ★★★★ |
| juejin.cn | Developer content | ★★★★ |
| woshipm.com | Product/business | ★★★ |
| 36kr.com | Tech/business news | ★★★ |

## Integrating with Your Bot

This skill is designed to be platform-agnostic. The `SKILL.md` file contains the full workflow that any AI agent can follow. Key points:

1. **Map your tools** — Your bot's `web_fetch` might be called `read_url`, `http_get`, etc. Map accordingly.
2. **Set `<skill_dir>`** — When the workflow says `python3 <skill_dir>/scripts/...`, replace with the actual install path.
3. **Browser fallback is optional** — Step 4 (Chrome Relay) in the original workflow requires browser automation. If your bot doesn't support it, just skip that step and tell the user to manually save the page.

## File Structure

```
wechat-article-extractor/
├── SKILL.md              # Skill definition & workflow (for AI agents)
├── README.md             # This file
├── CHANGELOG.md          # Version history
├── skill.yml             # Machine-readable skill metadata
├── scripts/
│   └── extract_wechat.py # HTML → Markdown extraction script
└── tests/
    └── test_triggers.md  # Trigger phrase test cases
```

## Limitations

- Mirror sites may not have very new articles (< 1 hour old)
- Some niche/low-traffic articles may not be mirrored at all
- Image URLs from mirrors may expire over time
- Formatting of complex layouts (tables, nested lists) may be imperfect

## License

MIT
