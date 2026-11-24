---
name: release
description: .NET / NuGet repo 的發版流程 —— 前置條件檢查、版號判定（含 analyzer 擋不到的破壞性變更兩類自檢）、四個步驟（CHANGELOG、版號檔、出貨基準 Unshipped→Shipped —— repo 有 analyzer 時是兩份不是一份、commit+tag）、以及「push main 與 push tag 分兩次、中間停一下」的不可逆閘門。當使用者要「發版」、「發 vX.Y.Z」、「release」、「準備出版本」、「打 tag 發佈」、「上 NuGet」之類需求時使用。**agent 不自動推送 tag——那步必須由使用者明確同意。**
---

# 發版流程（.NET / NuGet）

適用於以 NuGet 套件發布的 .NET repo。**本 skill 是 .NET 專屬**（`PublicAPI` analyzer、
slnx / sln build、`nuget-publish` workflow），不假裝語言中立。

CHANGELOG 的產出走 **`/dev-workflow:changelog-draft`**（本 plugin 內），它只產草稿、
不 commit、不改版號、不打 tag。

## 前置條件

發版前逐項確認，任一項不成立就先處理：

| 項目 | 檢查方式 |
|------|---------|
| `main` 的 CI 是綠的 | `gh run list --branch main --limit 3` |
| 工作區乾淨 | `git status --short` 無輸出 |
| 距上次 tag 確實有 user-facing 變更 | `git log <last_tag>..HEAD --oneline` |
| 有動到 `src/` | `git diff --stat <last_tag>..HEAD -- src/` |

若只有 `docs:` / `test:` / `chore:` 的異動，**不需發版**。

## 版號判定

| 內容 | 升版 |
|------|------|
| 任一破壞性變更 | major |
| 至少一個 `feat`（無破壞性） | minor |
| 僅 `fix` / `perf` / 內部變動 | patch |

**repo 明文的版號政策優先於上表**。動手判定前先找：CHANGELOG 開頭、README 的安裝段、ADR 目錄裡關於版號／相容性的決策。
常見的兩種：

- **pre-stable**：0.x，或宣告過「尚無外部消費者」。
- **穩定期政策**：例如「1.x 的 minor 版允許破壞性變更，patch 不行，2.0 起嚴格語意化版本」（polhem 的 ADR-052）。

落在這類政策內時，破壞性變更升 **minor** 而非 major——但**必須在 CHANGELOG 明列並附遷移步驟**，不可靜默；
**patch 版仍不得含破壞性變更**。沒有明文政策就照上表，不要因為「看起來沒人用」自行套用例外。

### 破壞性變更的判定

`Microsoft.CodeAnalysis.PublicApiAnalyzers` 只擋「**未申報**」，擋不到「**已申報但不相容**」。
發版前自行檢查兩類：

```bash
# 1. Shipped 檔的「移除」＝ source-breaking
git diff <last_tag>..HEAD -- "**/PublicAPI.Shipped.txt" | grep "^-" | grep -v "^---"
```

2. **二進位不相容但語法相容**的變更，需人工判讀：
   - 對既有 public 建構子增加 optional 參數 → **二進位破壞性**，應改為新增多載
   - public 介面新增成員 → 對外部實作者為 source-breaking，需在 CHANGELOG 標明

## 四個步驟

### 1. CHANGELOG

走 **`/dev-workflow:changelog-draft`**。結構一律兩層（參考 polhem repo）：主 CHANGELOG
每版只列摘要大綱，每個版本一份明細檔；語言與明細目錄沿用該 repo 的慣例。產出草稿供 review。

重大行為改動連結對應 **ADR**；若無對應 ADR 而屬重大決策，**先補 ADR 再發版** ——
決策理由不該只存在於 plan（plan 是階段性文件，公開文件不得引用）。

### 2. 版號

改該 repo 的**版號單一來源**。.NET repo 常見落點：

- repo 根或 `src/` 的 `Directory.Build.props`
- 獨立的 `Version.props`（由各目錄的 `Directory.Build.props` 顯式 import）

```xml
<Version>x.y.z</Version>
<AssemblyVersion>x.y.z.0</AssemblyVersion>
<FileVersion>x.y.z.0</FileVersion>
```

> **「只有一個來源」是結構要求，不是紀律要求。** repo 內若有**不繼承**該檔的可發布專案
> （典型：位於 `tools/` 卻會上 NuGet 的 dotnet tool），它會自帶一份版號，而「記得一起
> bump」沒有任何機制會發現被違反 —— 實際踩過：那份副本停在某版整整十二個 minor。
> **per-project 的版號一致性閘門擋不到**（它只檢查三個屬性彼此一致，而
> `4.8.0` / `4.8.0.0` / `4.8.0.0` 完全自洽）。
> 正解是抽成共用檔，由每個需要的目錄顯式 import。

bump 完掃一次舊版號殘留（CHANGELOG／逐版明細／plan 是歷史紀錄，故排除）。
逐版明細的目錄依該 repo 而定（`docs/changelogs/`，或多語 repo 的 `docs/<lang>/changelogs/`），
以路徑中的 `changelogs/` 一併排除。
`<計畫目錄>` 依該 repo 約定，預設 `docs/plans`；`grep -r` 不理會 `.gitignore`，
計畫目錄在 `local/plans` 這類 gitignored 目錄時同樣會被掃到，一樣要排除：

```bash
grep -rn "<舊版號>" --include="*.md" . \
  | grep -v CHANGELOG | grep -v "changelogs/" | grep -v "<計畫目錄>/"
```

**命中要逐筆判讀，不可無腦清空。** 判別法與「文件不得複寫版號」的通則見
`~/.claude/rules/single-source.md`（常駐規則）。摘要：這個版號在講「本專案現在是哪一版」
還是「當時量到什麼」？前者是複寫 → 改成指路（**不要改成新版號，那下次還會再漂**）；
後者是紀錄 → 保留。

### 3. 出貨基準：Unshipped → Shipped

**要搬的基準不一定只有一份。** 動手前先查這個 repo 有幾份：

```bash
find . -name 'PublicAPI.Unshipped.txt' -not -path '*/bin/*' -not -path '*/obj/*'
find . -name 'AnalyzerReleases.Unshipped.md' -not -path '*/bin/*' -not -path '*/obj/*'
```

第二條有輸出，代表這個 repo 出貨 Roslyn analyzer，**3b 那一份也要搬**。

#### 3a. `PublicAPI.Unshipped.txt` → `Shipped.txt`

每個有異動的套件，把 Unshipped 併入 Shipped 並清空 Unshipped。**不能單純 append** ——
Unshipped 有兩種語意相反的條目：`Foo.Bar() -> void` 是新增（加進 Shipped），
`*REMOVED*Foo.Bar() -> void` 是移除（從 Shipped **刪掉**該行，標記本身**不進** Shipped）。
直接 append `*REMOVED*` 會 build 失敗於
**`RS0024: The shipped API file can't have removed members`**。

腳本隨本 skill 散佈，位於**本 skill 目錄下的 `scripts/merge-public-api-shipped.sh`**
（skill 載入時會告知其 base directory；`${CLAUDE_PLUGIN_ROOT}` 亦可用）：

```bash
bash <本 skill 目錄>/scripts/merge-public-api-shipped.sh <last_tag>
```

腳本已處理兩種條目、`LC_ALL=C` 排序（`~override` 才排對位置）與空移除清單的兜底，
**細節寫在檔頭**。完成後跑一次 clean Release build —— analyzer 通過即證明申報一致：

```bash
dotnet build <方案檔> -c Release --no-incremental
```

#### 3b. `AnalyzerReleases.Unshipped.md` → `Shipped.md`（repo 出貨 analyzer 時）

由 `Microsoft.CodeAnalysis.Analyzers` 的 release tracking 比對，角色與 `PublicAPI.*` 相同，
格式則是 markdown 表格。把 Unshipped 的 `### New Rules` / `### Removed Rules` /
`### Changed Rules` 各節，整併成 Shipped 檔尾的一個新版本節，再把 Unshipped 清回只剩檔頭註解：

```markdown
## Release x.y.z

### New Rules

Rule ID | Category | Severity | Notes
--------|----------|----------|------
（從 Unshipped 原樣搬過來，不要改寫 Notes）
```

**沒有腳本，也不需要寫一支** —— 每次要搬的通常只有幾條，而機械改寫 markdown 區段的風險
比手搬高。

**漏搬不會有任何訊號，這是它與 3a 最大的差別。** `PublicAPI` 漏搬會在下次 build 被
`RS0016` 擋下（成員又成了未申報）；analyzer 這邊不會 —— 規則永遠停在 Unshipped，build
照樣是綠的。代價在另一頭：**`RS2003`（已出貨規則消失卻未申報移除）對空的 Shipped 檔
完全不可能觸發**，所以只要這一步從第一版就沒做過，「規則被悄悄退役」這一半的保護等於
不存在。

> 這不是假想。實際踩過：某 repo 的 `Shipped.md` 從建立起一行都沒有，而 analyzer 早已
> 隨套件出貨十幾個 minor；期間有四條規則在某一版被退役，**沒有任何東西出聲**，直到
> 全面盤點才發現。回填後負向驗證即可確認盲點關上 —— 改掉一條已出貨規則的 id，
> `RS2003` 就該擋下來。

### 4. commit + tag

```bash
git commit -m "chore(release): x.y.z — <一句主題>"
git tag -a vx.y.z -m "x.y.z — <一句主題>"
```

tag 用 **annotated**（`-a`），與既有 tag 一致。

## 推送：分兩次，中間停一下

**`git push origin vx.y.z` 會觸發發佈 workflow，而 NuGet 版本發布後無法刪除**（只能 delist）。

```bash
git push origin main        # 觸發 CI，可逆
# → 等 CI 綠燈，並 review CHANGELOG / ADR 的措辭
git push origin vx.y.z      # 觸發 NuGet 發布，不可逆
```

中間那段停頓的用意：**CI 只驗證程式碼，驗不到文件措辭**。而 CHANGELOG 與 ADR 一旦發布
就是長效紀錄，要改得再發一版。

tag 尚未推送前隨時可重來：

```bash
git tag -d vx.y.z
```

## agent 的行為約束

- **不自動推送 tag** —— 發布是不可逆的對外動作，必須由使用者明確同意。
  （這條同時是常駐規則，見 `~/.claude/rules/releasing.md`，即使沒喚起本 skill 也成立。）
- **不為了讓建置通過而改測試或原始碼** —— 那是 commit 前驗證機制要防的事情本身。
