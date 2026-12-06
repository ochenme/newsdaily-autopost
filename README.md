# newsdaily-autopost

每天 11:30（台北）自動把「每日簡報」濃縮成 5～8 張 4:5 新聞卡片，發到 Instagram 與 Threads（@newsdaily.tw）。

## 流程
1. **Claude 排程（10:45）**：讀 Gmail 最新「每日簡報」→ 依 `SPEC.md` 寫 `content/<date>.json` → push。
2. **GitHub Actions `build-and-post`**（push 觸發）：
   - Pexels 抓背景 → `src/render.py` 用固定模板畫卡 → 存到 `output/<date>/`
   - `publish: true` 時等到 11:30 → 發 IG 輪播 + Threads 輪播 → 記錄在 `output/<date>/posted.json`（重跑不會重複發文）
3. **`refresh-tokens`**：每週一自動續期 IG / Threads 權杖並寫回 Secrets。
4. **`check-setup`**：手動執行，檢查所有 Secrets 是否有效（不會發文）。

## 自動發文開關
`config.json` 的 `"auto_post"`：
- `false`（目前）：每天照常產圖與文案，**不發文**；Claude 排程會把當日素材包（文案＋圖片連結）寄到 Gmail，供手動發文。
- `true`：恢復 11:30 自動發到 IG 與 Threads（發文程式完全沒改）。
權杖續期（refresh-tokens）不受開關影響，持續每週執行。

## Secrets
| 名稱 | 用途 |
|---|---|
| `PEXELS_API_KEY` | 背景照片 |
| `IG_ACCESS_TOKEN` | Instagram API（Instagram 登入）長效權杖 |
| `THREADS_ACCESS_TOKEN` | Threads API 長效權杖 |
| `GH_PAT` | 讓 refresh-tokens 能寫回 Secrets（Fine-grained，只限本 repo，Secrets: Read and write） |

## 手動操作
- 只產圖不發文：Actions → build-and-post → Run workflow → mode = build
- 立即發文：mode = post
- 失敗時 GitHub 會寄信通知。

背景照片來自 [Pexels](https://www.pexels.com)，來源記錄於 `output/<date>/credits.json`。

---

## English

**newsdaily-autopost** turns a daily news brief into a 5–8 card (4:5) carousel and publishes it to Instagram and Threads, fully automated.

**Pipeline**
1. **Claude scheduled task (10:45 Taipei)** reads the latest daily brief from Gmail, writes `content/<date>.json` following `SPEC.md`, and pushes it.
2. **GitHub Actions `build-and-post`** (triggered by the push) fetches background photos from Pexels, renders cards with a fixed template (`src/render.py`) into `output/<date>/`, and, when publishing is enabled, posts the IG and Threads carousels at 11:30. Posting is idempotent (`output/<date>/posted.json`).
3. **`refresh-tokens`** renews the IG / Threads long-lived tokens every Monday and writes them back to repository Secrets.
4. **`check-setup`** validates all Secrets without posting.

Set `"auto_post"` in `config.json` to `true` to publish automatically; with `false`, cards and captions are still generated and emailed for manual posting.

**Required Secrets:** `PEXELS_API_KEY`, `IG_ACCESS_TOKEN`, `THREADS_ACCESS_TOKEN`, `GH_PAT` (fine-grained, this repo only, Secrets read/write).

## License

Source code is released under the [MIT License](LICENSE). Background photos are from [Pexels](https://www.pexels.com) under the Pexels License; per-image credits are in `output/<date>/credits.json`.
