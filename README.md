# Claude Motion Studio

> **Zero-Code AI Motion Graphics & Talking-Head Video Editing Workflow for Claude**
>
> Turn raw talking-head footage into high-retention Instagram Reels, YouTube Shorts, and widescreen YouTube Hooks directly inside Claude — paired with **Higgsfield MCP** for custom AI B-roll, **DaVinci Resolve** timelines, and native **After Effects** projects.

[![Skills](https://img.shields.io/badge/Claude%20Skills-2%20Included-blue)]()
[![Formats](https://img.shields.io/badge/Formats-9%3A16%20Reels%20%7C%2016%3A9%20YouTube-green)]()
[![Workflow](https://img.shields.io/badge/MCP-Higgsfield%20Ready-orange)]()
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

*Inspired by and built around the workflow & skills demonstrated by [kaye.creatives (Kareema)](https://www.youtube.com/watch?v=exDMmwHpd7Q) — "How to Make Crazy Video Editing With Opus 5.6 (Claude Motion)".*

---

## Included Skills

| Skill | Best For | Key Outputs | Folder / Package |
| :--- | :--- | :--- | :--- |
| **`motion-skill`** | Vertical Reels/Shorts & Horizontal YouTube Hooks (**Room Look** & **Collage Look**) | Finished H.264 MP4 + DaVinci Resolve timeline (Collage Look) | [`skills/motion-skill`](skills/motion-skill/SKILL.md) / [`motion_skill.skill.gz`](packages/motion_skill.skill.gz) |
| **`talking-short-ae`** | Fast 15–60s vertical talking-head Shorts with kinetic typography & data motion | Finished 9:16 MP4 + Native editable After Effects project (`build.jsx`) | [`skills/talking-short-ae`](skills/talking-short-ae/SKILL.md) / [`talking-short-ae.skill.gz`](packages/talking-short-ae.skill.gz) |

---

## Real-World Benchmark (From the Demo Video)

| Project Type | Total Time | Estimated Token Cost | Key Extra Input |
| :--- | :---: | :---: | :--- |
| **Vertical Reel / Short (9:16)** | ~12 min | ~230K tokens | Style references + Higgsfield MCP B-roll |
| **YouTube Opening Hook (16:9)** | ~17 min | ~360K tokens | Hand-drawn numbered paper storyboard + Higgsfield MCP |

---

## Quick Start (3 Steps)

### Option A: Regular Claude Chat (No Code Required)
1. Open **Claude** (Opus 5.6 or latest frontier model).
2. Connect **Higgsfield MCP** in *Settings → Connectors* (see [`guides/01-setup-and-higgsfield-mcp.md`](guides/01-setup-and-higgsfield-mcp.md)).
3. Upload into one chat:
   - Your raw talking-head video
   - Exact script
   - 2–5 style references (with 1 line explaining what to take from each)
   - Paper storyboard photo (for complex YouTube hooks)
   - One skill file from [`packages/`](packages/) (`motion_skill.skill.gz` or `talking-short-ae.skill.gz`)
4. Paste a prompt from [`prompts/`](prompts/) and hit send.

### Option B: Claude Code / Local CLI
```bash
git clone https://github.com/<your-username>/claude-motion-studio.git
cd claude-motion-studio
python3 skills/talking-short-ae/scripts/short.py doctor
```

---

## Repository Structure

```text
claude-motion-studio/
├── README.md                              # Project overview (EN + BN)
├── A-TO-Z-GUIDE-BN.md                     # সম্পূর্ণ বাংলা A-to-Z গাইডলাইন
├── .claude-plugin/marketplace.json        # Claude plugin manifest
├── skills/
│   ├── motion-skill/                      # Room Look & Collage Look engine + scripts + assets
│   └── talking-short-ae/                  # Vertical Short + After Effects native builder
├── packages/
│   ├── motion_skill.skill.gz              # 1-click upload for Claude chat
│   └── talking-short-ae.skill.gz          # 1-click upload for Claude chat
├── guides/
│   ├── 01-setup-and-higgsfield-mcp.md     # Setup & Higgsfield MCP bridge
│   ├── 02-reference-and-storyboard.md     # Reference library & paper storyboard guide
│   └── 03-github-publish-guide.md         # How to publish & promote this repo on GitHub
└── prompts/
    ├── 01-reel-edit-prompt.md             # Vertical Reel / Short prompt
    ├── 02-youtube-hook-prompt.md          # Horizontal YouTube Hook prompt
    ├── 03-iteration-polish-prompt.md      # Targeted polish & lock-approved-parts prompt
    └── 04-three-golden-motion-rules.md    # Easing, Parallax Depth & Syllable-Locked Sync
```

---

## বাংলায় সংক্ষিপ্ত পরিচিতি

এই রিপোজিটরিতে **Claude AI** দিয়ে কোনো কোড বা After Effects ছাড়াই প্রো-লেভেল মোশন গ্রাফিক্স ভিডিও (Reels, Shorts এবং YouTube Hook) এডিট করার সম্পূর্ণ সিস্টেম রাখা হয়েছে। বিস্তারিত A-to-Z বাংলা গাইডলাইনের জন্য পড়ুন: **[`A-TO-Z-GUIDE-BN.md`](A-TO-Z-GUIDE-BN.md)**।

---

## Credits & Attribution

- Original workflow, video breakdown, and skills by **Kareema (`@kaye.creatives`)** — [Watch the original YouTube breakdown](https://www.youtube.com/watch?v=exDMmwHpd7Q).
- Repository structure, bilingual A-to-Z documentation, and prompt templates organized for creators and AI video editors.
