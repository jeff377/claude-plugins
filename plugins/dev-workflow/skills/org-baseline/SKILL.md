---
name: org-baseline
description: 稽核並套用 GitHub org 內所有共同維護 repo 的一致設定 —— 合併方式（只允許 squash、合併後刪分支、允許 auto-merge）、main 的 branch protection 與各 repo 的必要檢查、merge queue（ruleset）、CODEOWNERS、CONTRIBUTING 與 agent 指引（CLAUDE.md）是否連到 org 共用指南。基準檔放在 `<org>/.github/repo-baseline.json`（單一權威來源），本 skill 只讀它、比對、在使用者同意後套用。當使用者要「新 repo 照 org 設定」、「檢查所有 repo 設定是否一致」、「org 設定稽核」、「branch protection 對齊」、「新開的 repo 要設什麼」、「協作規則套到所有 repo」之類需求時使用，在 org 新增 repo 時也要主動使用。**改 GitHub 設定是對外動作：每個 repo 先列出差異、取得使用者同意才套用；不為了讓稽核通過而改基準檔。**
---

# Org repo 基準：稽核與套用

一個 GitHub org 裡共同維護的 repo，設定與協作規則應該一致。三樣東西各有位置，**本 skill 只負責第二樣**：

| 內容 | 權威來源 |
|------|---------|
| 協作規則本文（fork 流程、誰來合併） | `<org>/.github/CONTRIBUTING.md`（GitHub 會把它當成 org 的預設 community health 檔案） |
| GitHub 設定（合併方式、保護、必要檢查、merge queue、CODEOWNERS） | `<org>/.github/repo-baseline.json` |
| agent 的行為規則（例如 auto-merge 只用於維護者自己的 PR） | 使用者的常駐 rules（如 `~/.claude/rules/polhem-repos.md`） |

## 基準檔格式

```json
{
  "settings":   { "allow_squash_merge": true, "allow_merge_commit": false, "...": "repos/{repo} 的欄位" },
  "protection": { "strict": true, "enforce_admins": true, "required_approving_review_count": 0, "...": "..." },
  "codeowners": "* @maintainer",
  "repos":      {
    "<repo>": { "required_checks": ["build", "docs"] },
    "<另一個 repo>": {
      "required_checks": ["build"],
      "protection": { "strict": false },
      "merge_queue": { "merge_method": "SQUASH", "max_entries_to_build": 5, "...": "ruleset merge_queue 規則的參數" }
    }
  },
  "excluded":   { "<repo>": "為什麼不套用基準" }
}
```

`settings` 與 `protection` 是共用值；每個 repo 一定不同的是 `required_checks`，因為 job 名稱各自不同。
欄位以該 org 的檔案為準，不在這裡複寫。

各 repo 另有兩個選擇性欄位：

- **`protection`**：覆寫共用的保護值，只寫要改的鍵。典型是開了 merge queue 的 repo 把 `strict` 關掉 ——
  佇列本身就保證合併前測的是最新的組合，再要求 PR 分支同步只會讓每次合併都逼其他 PR 重跑 CI。
- **`merge_queue`**：GitHub merge queue 的設定，內容就是 ruleset `merge_queue` 規則的 `parameters`
  （欄位名照 GitHub REST API）。merge queue 只能用 ruleset 設定，傳統 branch protection 的 API 沒有這一項，
  所以腳本把它放在一個名為 `Baseline merge queue`、套用在預設分支、無人可繞過的 ruleset。
  沒寫這個欄位的 repo，若有同名 ruleset 會被列為差異，`apply` 會刪掉它。
  merge queue 只開放給組織擁有的公開 repo，或使用 GitHub Enterprise Cloud 的私有 repo。

## 腳本

`scripts/org_baseline.py`（需要 `gh` 已登入且對 repo 有 admin 權限、`python3`）：

```bash
python3 <skill 目錄>/scripts/org_baseline.py audit --org <org>             # 列出全部差異，有差異時 exit 1
python3 <skill 目錄>/scripts/org_baseline.py apply --org <org> <repo>      # 只顯示會改什麼
python3 <skill 目錄>/scripts/org_baseline.py apply --org <org> <repo> --confirm
```

audit 的每一行標示修法：`[apply]` 由 apply 經 API 修正；`[commit]`（CODEOWNERS、CONTRIBUTING）要透過該 repo
平常的 commit 流程修正，腳本不改檔案。org 裡不在基準檔、也不在 `excluded` 的 repo 會被列出來 —— 新 repo 漏登記就是這樣被發現的。

## 流程

### 稽核（定期，或使用者問「設定一致嗎」）

1. 跑 `audit`，把結果整理成「repo × 差異」表給使用者。
2. 逐項判讀：差異是**該修**，還是**該登記為例外**（寫進 `excluded` 並附理由）？不確定就問。
3. 不為了讓稽核通過而改基準檔的共用值 —— 那等於改規則，需要使用者明確決定。

### 套用 `[apply]` 的差異

1. **先確認必要檢查在每個 PR 都會啟動。** 被設為必要檢查的 job，所在 workflow 的 `pull_request` 觸發不能有
   `paths-ignore` 或 `paths`：只改文件的 PR 不會啟動那個 job，就會永遠等不到必要檢查而無法合併。要跳過只改文件的
   變更，改在 job 內偵測、跳過步驟並回報成功（job 必須啟動）。
2. **必要檢查的名稱要與實際 check run 完全一致。** matrix job 的名稱帶參數（`build (ubuntu-latest)`、`build (20)`），
   以最近一次 PR 或 main commit 的 check run 為準：`gh api repos/<org>/<repo>/commits/<sha>/check-runs --jq '.check_runs[].name'`。
3. **要開 merge queue 時，先確認每個必要檢查的 workflow 都會在 `merge_group` 事件執行**，而且已經合併進預設分支。
   否則排進佇列的 PR 等不到必要檢查，最後逾時被踢出。判斷模式或「只改文件」的腳本也要認得這個事件；
   SonarCloud 這類以分支為單位的分析，通常要在 `merge_group` 跳過（佇列分支每次名稱都不同）。
4. 跑 `apply`（不帶 `--confirm`）把將要送出的設定給使用者看，**取得同意後**才加 `--confirm`。
5. 套用後再跑一次 `audit` 對帳。
6. 開了保護後，`enforce_admins` 讓維護者也只能走 PR：若該 repo 原本直接 commit 到 main，它的 CONTRIBUTING
   與 agent 規則要一起改。

### 修正 `[commit]` 的差異

- CODEOWNERS：`.github/CODEOWNERS` 放基準的那一行。
- CONTRIBUTING：repo 自有的 CONTRIBUTING 只寫建置、測試與 repo 特有的慣例，共用的協作規則連到
  `https://github.com/<org>/.github/blob/main/CONTRIBUTING.md`，不複寫。沒有自有 CONTRIBUTING 的 repo 由 GitHub 顯示 org 版。
- agent 指引（`.claude/CLAUDE.md` 或根目錄 `CLAUDE.md`）：也要連到同一份 org 指南。協作者的 coding agent 讀的是 repo 裡的
  指引，讀不到維護者個人的 `~/.claude/`；沒有這份檔案的 repo 就新建一份精簡的。
- 依該 repo 的工作流程提交（通常是分支 + PR）。

### org 新增 repo

1. 在 `<org>/.github/repo-baseline.json` 的 `repos` 登記它與必要檢查（第一次 CI 跑完後才知道確切名稱）。
2. 加 CODEOWNERS 與連到共用指南的 agent 指引；CONTRIBUTING 視需要加（同樣連到共用指南）。
3. 確認 CI 的只改文件跳過是在 job 內（見上方「套用」第 1 點）。
4. `apply` → `audit` 對帳。

## 常見錯誤

- ❌ 必要檢查所在的 workflow 用 `paths-ignore` 跳過文件變更 → ✅ 在 job 內偵測，job 一定要啟動
- ❌ 必要檢查寫 `build`，但 matrix 實際回報 `build (ubuntu-latest)` → ✅ 以 check run 名稱為準
- ❌ 稽核有差異就改基準檔讓它通過 → ✅ 先判讀是該修還是例外；改共用值要使用者決定
- ❌ 一次對所有 repo `apply --confirm` → ✅ 逐 repo 給使用者看過、同意後才套用
- ❌ 先開 merge queue，再改 workflow → ✅ 必要檢查在 `merge_group` 會回報、而且已在預設分支上，才開佇列
- ❌ 在 repo 的 CONTRIBUTING 複寫協作規則 → ✅ 連到 org 共用指南
