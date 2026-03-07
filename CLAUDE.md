# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains two independent Python utility scripts for web scraping/data extraction:

- **`send_to_wechat.py`** — Scrapes student notices from Shandong University's youth portal (`http://www.youth.sdu.edu.cn/333/list.psp`) and pushes new entries to WeChat via the [Server酱](http://sc.ftqq.com) API. Requires campus network access. State is persisted in `data.txt` as JSON.
- **`getUidFromWeiboImgUrl.py`** — Decodes Weibo user IDs from Weibo image URLs using base62/base16 decoding of the filename.

## Running the Scripts

```bash
# Run the WeChat notifier (requires campus network + SCKEY configured)
python send_to_wechat.py

# Run the Weibo UID extractor (interactive, prompts for URL)
python getUidFromWeiboImgUrl.py
```

## Dependencies

No `requirements.txt` exists. Install manually:

```bash
pip install requests beautifulsoup4
```

## Configuration

In `send_to_wechat.py`, replace the placeholder with your Server酱 key:

```python
SCKEY = "XXXX"  # replace your SCKEY here
```

## Architecture Notes

**`send_to_wechat.py` state machine:**
- First run (no `data.txt`): scrapes all notices, sends all to WeChat, saves state
- Subsequent runs: compares scraped notices against `data.txt`, sends only new entries, updates state
- `data.txt` stores a JSON dict mapping notice titles to URLs

**`getUidFromWeiboImgUrl.py` decoding logic:**
- Extracts 8-char filename prefix from `mw690/` image URLs
- If filename starts with `00`: uses base16 decoding; otherwise base62
- Returns a `https://weibo.com/u/<uid>` profile URL
