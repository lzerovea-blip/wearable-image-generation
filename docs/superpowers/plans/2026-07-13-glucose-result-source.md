# Glucose Result Source Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produce an edited Innovation Research app screenshot that identifies the overall glucose research result as sourced from a watch.

**Architecture:** Use the supplied screenshot as the edit target and built-in imagegen for a high-fidelity single-change edit. Normalize the selected output to the reference dimensions, then record visual and text checks in a generation report.

**Tech Stack:** Built-in imagegen, Pillow-based normalization script, PNG inspection.

---

### Task 1: Generate the edited UI

**Files:**
- Read: `运动健康素材/官方设计规范/功能截图/华为创新研究app/血糖健康研究/微信图片_20260609205520_94_99.png`
- Create: `outputs/<timestamp>-image-to-image-glucose-result-source/generated.png`

- [ ] **Step 1:** Inspect the reference screenshot and lock its geometry, visible content, typography hierarchy, colors, and mobile shell.
- [ ] **Step 2:** Use built-in imagegen in edit mode, changing only the primary result card by adding `结果来源：手表` beneath the date with a small flat watch icon.
- [ ] **Step 3:** Check that the result preserves all original visible text and does not add iOS chrome, decorative effects, or unrelated controls.

### Task 2: Normalize and verify the deliverable

**Files:**
- Create: `outputs/<timestamp>-image-to-image-glucose-result-source/final.png`
- Create: `outputs/<timestamp>-image-to-image-glucose-result-source/generation-report.md`

- [ ] **Step 1:** Run `python3 scripts/normalize_to_reference.py --input <generated.png> --reference <reference.png> --out <output>/final.png`.
- [ ] **Step 2:** Verify `final.png` has the same pixel dimensions as the reference and is a readable PNG.
- [ ] **Step 3:** Record the edit target, exact prompt, imagegen usage, visible-copy review, output paths, and any retry or degradation in `generation-report.md`.
