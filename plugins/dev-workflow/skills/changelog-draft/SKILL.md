---
name: changelog-draft
description: 整理 CHANGELOG（自上一版 tag 至 HEAD），依 Conventional Commits 分類、建議版號、產出草稿供使用者 review。結構一律兩層（參考 polhem repo）：主 CHANGELOG 每版只列摘要大綱，每個版本一份明細檔；語言、明細目錄與 ADR 慣例先從該 repo 偵測再沿用。當使用者提到「整理 CHANGELOG」、「準備發版」、「draft changelog」、「發 vX.Y.Z」、「下一版要發了」、「整理 release notes」之類情境時使用。**只產草稿，不 commit、不改版號檔、不打 tag。**
---

# CHANGELOG 整理

整理自上一版 tag 至 HEAD 的所有 commits，產出符合
[Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/) 格式的條目草稿，
由使用者 review 後再走該 repo 的發版流程。

## 設計前提

- **結構一律兩層，以 polhem repo 為範本** —— 主 `CHANGELOG.md` 每版只列**摘要大綱**（幾行 bullet ＋
  一行連到明細），**每個版本一份明細檔**承載完整描述、受影響對象與遷移步驟。
  範本：`polhem-dev/polhem` 的 `CHANGELOG.md` 與 `docs/en/changelogs/<版號>.md`（本機
  `~/Desktop/repos/polhem-dev/polhem`），格式不明時以它最近一版為準
- **其餘沿用該 repo 既有慣例** —— 語言、明細目錄位置、起始版本、ADR 連結一律先偵測（Step 0）
- **不自動 commit / push**、**不改版號檔**、**不打 git tag** —— 那些屬發版流程，
  等使用者 review 完才動手
- 文件分工：CHANGELOG 是**版本差**紀錄；設計決策史屬 ADR；現行行為屬該 repo 的
  對外文件。三者互補 —— CHANGELOG 條目對應重大行為改動時應**連結對應 ADR**（若該 repo 有）

## Step 0：偵測該 repo 的既有慣例

**動筆前先讀既有 CHANGELOG**，把下列四項判定出來。這些是**可從檔案本身讀出的事實**，
不要憑假設，也不要照搬別的 repo。

| 要判定 | 怎麼看 |
|--------|--------|
| **語言** | 有無 `CHANGELOG.<lang>.md` 之類的並存檔？有就是多語，**每份都要改** |
| **明細目錄** | 已有 per-version 明細時，**位置以主檔連過去的路徑為準**。還沒有時依語言決定：多語 repo 用 `docs/<lang>/changelogs/<版號>.md`（主檔各自連到自己語言的明細），單語 repo 用 `docs/changelogs/<版號>.md`；repo 已有 `docs/<lang>/` 結構就跟著它 |
| **起始版本** | 最舊的條目是哪一版？**不回補更早的歷史**，除非使用者明說要 |
| **ADR 連結慣例** | 既有條目有沒有連向 ADR？ADR 目錄在哪（常見 `docs/adr/`，也有 repo 放在 `maintainers/adr/` 之類的維護者目錄）？**沒有該目錄就跳過 Step 4** |

```bash
ls CHANGELOG*.md                      # 語言版本
head -60 CHANGELOG.md                 # 結構、起始版本、ADR 連結慣例
grep -ohE '\]\([^)]*changelogs/[^)]*\)' CHANGELOG*.md | sort -u | head   # 主檔連到的明細檔 = 明細目錄的位置
find . -type d \( -name changelogs -o -name adr \) -not -path '*/node_modules/*' -not -path './.git/*'
```

**偵測不到（全新 repo、或第一次寫 CHANGELOG）才問使用者**，用 `AskUserQuestion` 附選項：單語還是多語？
結構不問 —— 一律兩層。

**既有 repo 還是單層（只有主檔、條目寫完整內容）時，從這一版起改兩層**：

- 這一版照兩層寫：主檔摘要 ＋ 明細檔
- 舊版條目**原樣保留**，不回補明細檔、不改寫（除非使用者明說）
- 主檔開頭的說明改成「自 X.Y.Z 起，每個版本連到 `<明細目錄>` 下的發佈說明」
- 在交付報告中說明這次改了結構

## Step 1：定位範圍與 sanity check

並行執行：

```bash
git tag --sort=-creatordate | head -3              # 取最近三個 tag，確認上版
git log <prev_tag>..HEAD --pretty=format:'%h %s'   # 取 subject 概覽
git log <prev_tag>..HEAD --pretty=format:'%h%n%s%n%b%n---END---'  # 取完整訊息（含 body）
git status                                         # 確認沒有 uncommitted changes
```

有 uncommitted changes → 先告知使用者並停下確認（避免漏掉未進版的變更）。
`<prev_tag>..HEAD` 為空 → 明確告訴使用者「無變更，不需發版」並結束。

## Step 2：依 Conventional Commits 分類

| 前綴 | 分類 | 是否進 user-facing CHANGELOG |
|------|------|------------------------------|
| `feat:` / `feat(scope):` | 新增 | ✅ 必入 |
| `feat!:` 或 commit body 含 `BREAKING CHANGE:` | 變更（breaking） | ✅ 必入，且需寫升級指引 |
| `fix:` | 修正 | ✅ 必入 |
| `perf:` | 變更（效能） | ✅ 必入 |
| `refactor:` | 視情況 | ⚠️ 改到公開 API / 預設行為才入；純內部重構 omit |
| `docs:` / `test:` / `chore:` / `build:` / `ci:` / `style:` | 多半 omit | ⚠️ 除非影響使用者（如發版前升級相依版本、改變預設設定值） |

**核心判斷原則**：這個變更會讓**使用者**需要改他們自己的程式碼 / 設定 / 相依宣告嗎？

- 會 → 列入並寫清楚要改什麼
- 不會 → omit（但在最終報告中列出，讓使用者確認沒誤判）

**模糊情境**：

- 同一個 PR 的多個 commits（feat + 後續 fix）→ 合併成一條 user-facing 描述
- `refactor` 改了 internal 但有公開 API 表面變化 → 列入
- 多 commit 串成同一個邏輯改動 → 看 commit message 群組脈絡判斷

## Step 3：版號建議

| Commits 內容 | 建議升版 |
|--------------|---------|
| 任一 breaking change | major |
| 至少一個 feat（無 breaking） | minor |
| 僅 fix / perf / 內部變動 | patch |

> **pre-stable 例外**：專案若**明文**處於 pre-stable（0.x，或宣告過「尚無外部消費者、
> minor 允許含 API 搬遷」），即使依嚴格 SemVer 應為 major 也可建議 minor ——
> 但**必須附理由讓使用者拍板**，且該破壞性變更要在 CHANGELOG 明列，不可靜默。
>
> 這條政策**從既有 CHANGELOG 或該 repo 的發版規範讀出**，不要自行假設。

## Step 4：連結 ADR（該 repo 有 ADR 目錄時才做）

對重大行為改動（breaking / 新模組 / 架構搬遷），掃 ADR 目錄找對應條目：

```bash
ls <ADR 目錄>/ | grep -i <關鍵字>        # Step 0 判定的目錄
```

找到 → 條目末尾連結該 ADR（相對路徑，與既有條目的寫法一致）。
找不到但屬重大改動 → 標註「⚠️ 建議補 ADR」給使用者，**不自動建立**。

## Step 5：產草稿並寫入檔案

**一律產出兩份：主檔的摘要大綱，與這一版的明細檔**（多語 repo 每種語言各兩份）。

### 主檔：摘要大綱

每版只有一行連結與幾條 bullet，**沒有** `### 新增` / `### 變更` 之類的分節：

```markdown
## [X.Y.Z] - YYYY-MM-DD

Details and migration steps: [<明細目錄>/X.Y.Z.md](<明細目錄>/X.Y.Z.md)

- **Breaking:** <一行：什麼變了>。
- <一行：重點新功能，以使用者看得懂的名稱寫>。
- <一行：重要修正>。
```

- 破壞性變更排最前面，加 `**Breaking:**`（中文版 `**破壞性：**`）前綴；沒有破壞性變更時連結文字只寫
  `Details:`（中文 `詳細內容：`）
- 每條 bullet **一行**，只寫 WHAT；一版通常 4–10 條，把同類功能併成一條（「兩個檢視器支援 A、B、C…」）
- 不寫 WHY、設計權衡、遷移步驟、API 清單 —— 全部進明細檔
- 主檔開頭的說明段落要寫明這個兩層分工（「每個版本只列幾項重點，每個版本都連到 `<明細目錄>` 下的發佈說明」）

### 明細檔：完整發佈說明

一版一個檔，結構依序：

1. 標題 `# <產品名> X.Y.Z — Release Notes`（中文 `— 發佈說明`），下一行是另一語言版本的連結
2. 一句「This file holds the details behind the `[X.Y.Z]` entry in CHANGELOG.md」，連回主檔
3. **主題段落**（一段）：這版的重點與整體脈絡
4. **「What each kind of application has to act on」清單**：依應用類型（所有應用、伺服器、某前端、使用某選項的應用…）
   列出要處理的項目，各自連到下文的小節錨點。沒有需要處理的項目也明說（「No public member is removed or changed」）
5. `## New features and changes`：每項功能一個 `###`，寫行為、新 API、預設值、限制，以及下游（主題變數、相依）的影響
6. `## Breaking changes`：每項一個 `###`，寫**改了什麼、影響誰、怎麼遷移**（可操作的 code block）。
   pre-stable 版本只有行為變更、沒有 API 破壞時，改名為 `## Changes in behaviour` 並用同樣格式
7. `## Fixes`：一條一個修正，可連 PR

**以範本 repo 最近一版的明細檔為準**，不要自創格式。條目引用 PR／issue 時用完整 URL，
引用 ADR 時用相對路徑（明細檔在 `docs/<lang>/changelogs/` 下，記得多三層 `../`）。

**多語規則**：

- 各語言版**條目數必須一致**、逐條對齊翻譯；明細檔的小節也逐節對齊
- 主檔與明細檔的連結各自指向同語言版本；錨點依該語言的標題產生
- 遷移步驟的 code block 各語言完全相同，只翻譯說明文字
- 該 repo 有翻譯過期檢查（例如 polhem 的 `check-docs-i18n.sh` 要求譯文開頭的
  `<!-- source: … blob: … -->`）時照它的規定；沒有就不加這類標頭

**寫入位置**：主檔**插在最新版條目之前**（最新版在最上面），不刪除既有內容；明細檔是新檔。寫完跑該 repo 的連結檢查（如有）。

## Step 6：交付 review

完成後給一份簡短報告：

1. **建議版號** + 理由（Step 3 規則 + pre-stable 考量）
2. **條目數量摘要**（主檔 N 條、明細檔各節的項目數；多語則確認各語言一致）；這次若從單層改為兩層，明說
3. **被 omit 的 commits 清單** —— 讓使用者判斷有無誤判
4. **建議補 ADR 的項目**（若有）
5. **下一步**：review 完依該 repo 的發版流程走（更新版號檔、commit、push tag）

## 不做什麼

- ❌ **不自動 commit / push** CHANGELOG 改動
- ❌ **不改版號檔** —— 版號的單一來源因 repo 而異（`Version.props`、
  `Directory.Build.props`、`package.json`、`pyproject.toml`…），且屬發版流程步驟
- ❌ **不打 git tag**
- ❌ **不回補既有起始版本以前的歷史** —— 除非使用者明說
- ❌ **不為 omit 的 commit 編造 user-facing 描述** —— 誠實標 omit，由使用者決定
- ❌ **不自動建立新 ADR** —— 只標註建議
- ❌ **不把別的 repo 的格式套過來** —— 結構以 polhem 的兩層格式為準；語言、目錄與 ADR 慣例以 Step 0 偵測到的為準
