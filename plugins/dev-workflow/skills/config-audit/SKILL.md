---
name: config-audit
description: 定期健檢 Claude Code 設定檔語料（CLAUDE.md、rules/、skills/、commands/、hooks、plugin、memory）—— 量測常駐 context 成本、抓失效引用與過期量化斷言、偵測跨檔衝突、判定「常駐 vs 按需」錯置、檢查 skill description 觸發重疊、plugin 版本漂移，以及自有 marketplace 兩份資訊清單的一致性。核心判準是「這段會不會改變下一個 session 的行為」，不是「長不長」。當使用者要「整理 CLAUDE.md」、「精簡 rules」、「設定檔健檢」、「config audit」、「skill 太多太亂」、「context 太肥」、「規則互相衝突」、「定期整理 .claude」之類需求時使用。**產出分級報告供逐項確認，不自動改寫規則。**
---

# Claude Code 設定檔健檢

設定檔語料（CLAUDE.md / rules / skills / commands / memory）是**指揮 agent 的憲法**。
它會隨程式碼演進而漂移，但沒有任何機制會告訴你它漂了 —— 編譯器不看它、測試不跑它、
CI 不驗它。這個 skill 提供可重複的體檢方法。

**產出是分級報告，不自動改寫。** 靜默改動規則的風險高於省下的時間：一條被誤刪的規則
不會報錯，只會讓未來每個 session 悄悄做錯事，而你要幾週後才會發現。

---

## 第一原則：判準是「會不會改變行為」，不是「長不長」

**這是本 skill 最重要的一節。** 「精簡」若被機械執行，第一個被砍的往往是最有價值的部分 ——
那些「我們曾經這樣錯過」的踩雷紀錄。它們看起來像贅述，實際上是唯一能阻止重蹈覆轍的東西。

對每一段內容問：**這段在下一個 session 會不會改變 agent 的行為？**

| 類型 | 例 | 處置 |
|------|----|------|
| **指令** | 「一律用 `StringComparison.Ordinal`」 | ✅ 留常駐 |
| **判準** | 「這個字串是拿來比對身分還是呈現給人？」 | ✅ 留常駐 —— 判準比指令更值錢，它處理指令沒列舉到的情境 |
| **反例警示** | 「曾嘗試全域改 `Infer`，結果炸掉 seed」 | ✅ 留常駐，但壓成一句 + 指向按需文件存細節 |
| **推導過程 / 實測數據 / 歷史敘事** | 「37 → 185 筆失敗的對照實驗」 | ⚠️ 搬按需區，常駐只留結論 |
| **已被推翻或已失效的內容** | 指向已刪除檔案、已退役的閘門 | ❌ 刪 |

### 不得砍除（即使冗長）

- **「本節先前寫的是 X，已於 YYYY-MM-DD 推翻」** 這類自我更正 —— 它防止下一個 agent
  從舊資料重新推導出同一個錯誤結論。
- **「留著這段是因為它示範了一個反覆出現的錯法」** 這類明示保留理由的段落 —— 作者已經
  預期到有人會想刪它。
- **誤報清單與判別法**（「這個檢查會有 N 種已知誤報，逐筆判讀」）—— 砍掉會讓後續每次
  執行都重新踩一次。

> 真的要精簡時，**先問能不能搬，再問能不能刪**。搬到按需文件的內容成本歸零但知識不失；
> 刪掉的知識找不回來。

---

## 語料範圍

先確認這個 repo 實際有哪些層，不存在的層直接略過、不要臆造。

| 層 | 位置 | 載入時機 | 成本 |
|----|------|---------|------|
| 全域指引 | `~/.claude/CLAUDE.md` + `~/.claude/rules/`（經 `@import`） | **每 session 常駐** | 高 |
| 專案指引 | `<repo>/.claude/CLAUDE.md` + `<repo>/.claude/rules/` | **每 session 常駐** | 高 |
| Skill 描述 | 所有 skill 的 `description` frontmatter | **每 session 常駐** | 中（只有描述） |
| Skill 本文 | `SKILL.md` 內文、`references/` | 呼叫時才載 | 低 |
| Commands | `.claude/commands/*.md` | 呼叫時才載 | 低 |
| 按需脈絡 | 專案自訂（如 `docs/repo-ops/gotchas/`） | 明確要求時才讀 | 低 |
| 機制 | `settings.json`、`hooks/` | 不進 context，但會執行 | — |
| 記憶 | `~/.claude/projects/<slug>/memory/` | `MEMORY.md` 常駐、個別檔按需 | 低 |

**常駐區是唯一有固定成本的地方，優化火力集中在此。** 其餘只在被叫用時付費。

---

## 執行流程

### 步驟 0 — 量測基線

沒有數字就沒有取捨。先量常駐總量與各檔佔比：

```bash
FILES=$(ls ~/.claude/CLAUDE.md ~/.claude/rules/*.md .claude/CLAUDE.md .claude/rules/*.md 2>/dev/null)
echo "常駐總量：$(cat $FILES | wc -c) 字元（約 $(( $(cat $FILES | wc -c) / 3500 ))k tokens）"
for f in $FILES; do printf "%7d  %s\n" $(wc -c < "$f") "$f"; done | sort -rn
```

換算粗估：中英混排約 **3,500 字元 ≈ 1k tokens**。

把數字與上次健檢比對（若報告有存檔），**趨勢比絕對值重要**。單看 100KB 不知道好壞，
但「三個月從 60KB 長到 125KB」就是明確訊號。

**再量一個決定後續策略的數字：路徑限定比例。** 逐檔問「這條規則的違反者會在哪個目錄工作」，
把答案是**單一目錄樹**的那些加總。這個比例決定步驟 4 值不值得做下沉 ——
實測某 repo 為 77%（一個純改文件的 session 白讀了約 15k tokens），那才是動手的理由。

### 步驟 1 — 失效引用（機械，最高投報）

設定檔會引用檔案路徑、型別名、指令。程式碼改名時它們不會跟著改。

```bash
# 在 repo 根目錄（主工作樹）執行。記憶檔的 slug 由主工作樹路徑而來，worktree 的 slug 不同。
MEM=~/.claude/projects/$(pwd | sed 's#[^A-Za-z0-9]#-#g')/memory
[ -d "$MEM" ] || echo "ℹ 沒有 $MEM —— 這個 repo 沒有記憶，或 slug 規則變了（ls ~/.claude/projects 對一下）"
# 路徑前綴 = 常見目錄 + 這個 repo 實際的頂層目錄（maintainers/ 這類 repo 自訂的目錄靠後者補上）
export PFX=$( { printf '%s\n' src tests docs tools apps samples lib packages maintainers scripts .claude .github
                git ls-tree -d --name-only HEAD 2>/dev/null; } | sort -u | sed 's/\./\\./g' | paste -sd'|' -)
FENCE=$(printf '%c%c%c' 96 96 96)
setopt null_glob 2>/dev/null || { shopt -s nullglob; shopt -s globstar 2>/dev/null; }   # zsh 預設遇到零命中的 glob 會中止整個迴圈
for f in .claude/CLAUDE.md .claude/rules/*.md .claude/**/README.md ~/.claude/CLAUDE.md ~/.claude/rules/*.md "$MEM"/*.md; do
  [ -e "$f" ] || continue
  case "$f" in .claude/worktrees/*) continue ;; esac            # 其他 worktree 的檔案副本，路徑對不上 cwd
  awk -v F="$FENCE" 'index($0,F)==1{s=!s; next} !s' "$f" \
  | perl -nE 'BEGIN{$p=$ENV{PFX}} while(/(?<![\w\/.-])((?:$p)\/[\w.\/-]*?\.(?:csproj|slnx|props|targets|axaml|razor|json|yml|yaml|md|cs|ts|js|py|xml|sh))(?![\w])/g){say $1}' \
  | sort -u | while read -r p; do [ -e "$p" ] || echo "  ${f/#$HOME/~} → $p"; done
done
```

設計要點（**別自己重寫成更簡單的版本，這三個濾網都是必要的**）：

- `awk` 剝掉 code fence —— 範例程式碼裡的路徑是示意，不是引用。
- perl 的 `(?![\w])` 後瞻 —— 否則 `Bee.Definition.csproj` 會被切成 `Bee.Definition.cs` 而誤報。
- 只抓含 `/` 的路徑 —— 裸檔名（`code-style.md`）可能指向另一層的檔案，判不準。

前綴清單**只放寬了「哪些目錄名算路徑開頭」，三個濾網都沒動**。不要為了通用改成
「任何 `xxx/` 開頭都算」—— 散文裡的 `讀/寫`、`user/project`、`Mac/Windows` 會全部變成候選。
改從 `git ls-tree` 補 repo 實際的頂層目錄：只有真的存在的目錄名才會被當成路徑開頭。

> **實例（polhem，2026-12-01）**：前綴清單沒有 `maintainers`，而 polhem 的維護者文件
> （ADR、踩雷誌）全在 `maintainers/`，那批引用整個沒被掃到，是手動補上前綴才驗到的。
> 寫死的清單只涵蓋寫下它那天見過的 repo 結構。

**範圍要含記憶檔**（`MEMORY.md` 與個別記憶檔）。記憶檔裡的路徑是**相對於對應 repo 根目錄**，
所以要在那個 repo 的根目錄跑；在別處跑會整批誤報。`MEMORY.md` 每個 session 都常駐，
指向已搬走目錄的索引會讓 agent 去讀不存在的檔，或更糟 —— 讀到搬家前留下的舊副本。

> **實例（polhem，2026-12-01）**：`MEMORY.md` 還指向已搬到 `maintainers/` 的
> `docs/repo-ops/gotchas/` 與 `docs/adr/`。記憶檔不在當時的掃描範圍，是讀內容時才發現的。

記憶索引本身的連結（`[標題](file.md)`，裸檔名，上面那道不抓）另外驗：

```bash
grep -oE '\]\([^)]+\.md\)' "$MEM/MEMORY.md" 2>/dev/null | sed -E 's/^\]\(//; s/\)$//' \
| while read -r m; do [ -e "$MEM/$m" ] || echo "  MEMORY.md → $m（記憶檔不存在）"; done
```

**範圍要含 `.claude/` 下的所有 `README.md`。** 它們不常駐，但**是 agent 會讀的權威索引**
（`skills/README.md` 就是 skill 清單），一樣會誤導。實測漏過兩筆：一個已改名的 skill
呼叫前綴、一個過期的清點數，都是做別的事時才順手發現的。

**剩下的仍需逐筆判讀**：markdown 引言區（`>`）或 `<!-- ❌ 禁止 -->` 註解內的示意路徑
是合法誤報。實務上噪音很低（個位數），逐筆看得完。
全域規則（`~/.claude/`）泛指「某 repo 的 `.claude/CLAUDE.md`」的句子，在沒有該檔的 repo 跑時也會命中，同屬合法誤報。

兩道護欄同樣是實測補上的（2026-12-01）：zsh 遇到零命中的 glob（沒有 `.claude/rules/` 的 repo）
會**中止整個迴圈**、只印一行 `no matches found`，看起來像掃完了；`.claude/**/README.md`
會鑽進 `.claude/worktrees/`，把每個 worktree 的同一份 README 各報一次。

再檢 `@import` 是否都解得到：

```bash
grep -hoE '^@[A-Za-z0-9~./_-]+' .claude/CLAUDE.md ~/.claude/CLAUDE.md 2>/dev/null | sed 's/^@//' \
| while read -r p; do q="${p/#\~/$HOME}"; [ -e "$q" ] || [ -e ".claude/$p" ] || echo "MISSING import: $p"; done
```

#### 型別與成員：路徑掃描驗不到的那一半

上面那道只驗「含 `/` 的檔案路徑」。**規則裡點名的型別與成員一樣會失效，而且更難察覺** ——
路徑失效時整個檔案不見，成員失效時型別還在原地，只有那個成員沒了。

> **實例（2026-09-05）**：某規則叫 agent 去 `ApiPayloadOptionsFactory.CreateSerializer`
> 查可用清單，而該成員已於前一版移除。路徑掃描全綠，這筆是**手動查符號才找到的**，
> 判為該次健檢唯一的 P0。

```bash
set -- src tests tools                        # 依 repo 調整（用 set -- 而非變數，見下方第 4 點）
CORPUS=$(mktemp)
grep -rh --include='*.cs' -v -E '^[[:space:]]*(//|\*)' "$@" > "$CORPUS"     # 剝掉整行註解
[ -s "$CORPUS" ] || { echo "⚠ 語料是空的 —— cwd / ROOTS / grep 有問題，這次掃描不算數"; rm -f "$CORPUS"; exit 1; }
grep -rhoE '`[A-Z][A-Za-z0-9_]+\.[A-Z][A-Za-z0-9_]+`' \
     .claude/rules/ .claude/CLAUDE.md ~/.claude/rules/ ~/.claude/CLAUDE.md 2>/dev/null \
| tr -d '`' | sort -u | while read -r sym; do
    base="${sym%%.*}"; mem="${sym#*.}"
    grep -rqE "(class|interface|enum|struct|record) +${base}\b" "$@" --include='*.cs' 2>/dev/null || continue
    grep -qE "\b${mem}\b" "$CORPUS" || echo "  ❌ $sym —— 型別 $base 在，但剝掉註解後找不到成員 $mem"
done
rm -f "$CORPUS"
```

（`(class|interface|enum|struct|record)` 與 `--include='*.cs'` 是 C# 的形狀，
換語言時改這兩處，其餘邏輯不變。）

設計要點（**三條都是踩出來的，別簡化**）：

- **拆成型別與成員分別驗，不要拿點號全名去 grep 原始碼。** `X.CreateSerializer` 這種全名
  在 `.cs` 裡**從不字面出現**（宣告處只有成員名），直接 grep 全名會把**每一筆**都報成失效。
- **比對前必須剝掉註解行。** 「註解記載某成員刻意不存在」與「該成員真的存在」在純文字
  比對下**完全相同** —— 第一版就是這樣被騙過去的：原始碼有一句
  `/// NOTE: there is deliberately no <c>CreateSerializer</c> here.`，裸 grep 命中 1 筆、
  判定「還在」，而它其實已被移除。`^[[:space:]]*(//|\*)` 一次蓋掉 `//`、`///` 與 block
  comment 的續行；要更嚴就改成只比對宣告。
- **成員首字限定大寫**（`\.[A-Z]`）。放寬成 `\.[A-Za-z]` 會把**副檔名**當成員：
  `Foo.cs`、`README.md`、`Version.props`、`SystemSettings.xml` 全部進候選。
  公開成員本來就是 PascalCase，這條濾網不花成本。
- **根目錄用 `set --` + `"$@"` 傳，不要用 `ROOTS="src tests tools"` + 裸 `$ROOTS`。**
  **zsh 預設不對未加引號的變數做 word splitting**，那樣寫會把三個目錄當成單一路徑
  `"src tests tools"`，只印一行 `No such file or directory` 就**輸出空白** ——
  看起來像全綠，實際一個檔都沒掃到。`set --` 在 bash 與 zsh 下行為一致。
  **`[ -s "$CORPUS" ]` 那道護欄就是為此而設**，且它同時擋掉 cwd 跑錯、`ROOTS` 填錯、
  `grep` 被 shell function 攔截（實測撞過 ugrep）等所有「語料是空的」情形。
  **這道檢查本身也適用「掃描全綠 ≠ 沒問題」** —— 沒有護欄的空掃描與真的乾淨長得一模一樣。

**型別找不到就跳過，不要報。** 命名空間片段（`Bee.Definition`）與 `Type.Member` 在 regex
下長得一模一樣，靠「型別宣告存不存在」這道閘門隔開；把跳過的也報出來就是滿屏誤報。

已知的兩個方向，判讀時知道即可，**都不必修**：

| 方向 | 樣態 | 判法 |
|------|------|------|
| **誤報** | 佔位符 / 家族通稱，如 `ValueUtilities.Cxxx` 指的是一整族方法而非某個成員 | 看得出不是實際成員名就略過 |
| **漏報** | 成員名在別處也是常見字（`Serializer`、`Id`、`Save`），另一個型別有同名成員就掩護過去 | 這道檢查只保證「報出來的值得查」，不保證抓全 |

> 實測（bee-library，2026-09-05）：40 個候選 → 2 筆命中（1 真 1 誤報），約 11 秒。

#### 工具名：規則叫 agent 呼叫的工具還在不在

規則常寫「用 `get_status` 確認」「呼叫 `start_session`」。**工具會隨 app / MCP server 改版
改名或消失，而規則不會跟著動。** agent 照著叫一個不存在的工具，結果不是報錯就是
自己找替代品 —— 兩種都不是規則要的行為。

> **實例（2026-12-01）**：全域規則叫 agent 呼叫 `subscribe_pr_activity` 與 `get_check_runs`，
> 兩者當時都已不存在（PR 監看已改由 app 的 `ccd_pr` 工具處理）。路徑與符號掃描都驗不到，
> 是讀規則內容時才發現的。

可用的工具清單**只有當前 session 自己知道**（系統提示裡的工具定義 + deferred 工具的名稱清單），
磁碟上沒有權威來源可以 grep。所以分兩步：agent 先把自己看得到的工具名逐行寫進一個檔
（**含 deferred 的，只列名字也算**），再跑比對：

```bash
TOOLS=<scratchpad>/tools.txt        # agent 從自己的系統提示抄出：每行一個完整工具名
[ -s "$TOOLS" ] || { echo "⚠ 工具清單是空的 —— 這次比對不算數"; exit 1; }
FENCE=$(printf '%c%c%c' 96 96 96)
setopt null_glob 2>/dev/null || shopt -s nullglob
for f in .claude/CLAUDE.md .claude/rules/*.md ~/.claude/CLAUDE.md ~/.claude/rules/*.md "$MEM"/*.md; do
  [ -e "$f" ] || continue
  awk -v F="$FENCE" 'index($0,F)==1{s=!s; next} !s' "$f" \
  | grep -oE '`[a-z][a-z0-9]*(_{1,2}[a-z0-9]+)+`' | tr -d '`' | sort -u \
  | while read -r t; do
      # 規則可能寫全名（mcp__srv__tool）、短名（tool）或 server 名（srv），任一段對上就算在
      grep -qE "(^|__)${t}(__|$)" "$TOOLS" || echo "  ${f/#$HOME/~} → \`$t\`"
    done
done
```

候選是「反引號包住的 snake_case」，所以**必然混進非工具的識別字**：資料表名（`st_user`）、
設定鍵（`statement_timeout`）、CI 事件（`workflow_dispatch`）、原生符號（`mono_jit_init`）。
看上下文就分得出來，逐筆判讀；實測一份全域 + 專案規則約二十個候選，看得完。

判讀時知道的兩個邊界：

- **工具清單因 host 而異。** 桌面 app、CLI、網頁版給的工具不同（`ccd_*` 只在桌面 app 有）。
  找不到的工具先問「是這個 host 沒有，還是真的被移除了」—— 前者規則該寫明適用 host，後者才是失效。
- **PascalCase 的工具名不在這道檢查裡**（`SendMessage`、`ToolSearch`）—— 它們與型別名長得一樣，
  放進來就是滿屏誤報。這類只能靠讀內容時留意。

### 步驟 2 — 過期的量化斷言（機械偵測 + 實際重跑）

**寫得越具體的宣稱，過期得越快。** 「目前有 28 處 `[Collection]`」「兩者皆零使用」
「有 6 個直接下游」—— 這些在寫下當天是對的，半年後多半不是。

好消息是它們**可以重跑驗證**。先撈出來：

```bash
grep -rnoE '[0-9]+ (處|筆|個|條)[^。\n]{0,25}|零(使用|caller|孤兒|例外)|(20[0-9]{2}-[0-9]{2}-[0-9]{2})' \
  .claude/rules/ .claude/CLAUDE.md ~/.claude/rules/ 2>/dev/null
```

然後**實際重跑**每個宣稱背後的量測（多半是一行 grep），比對數字。

處置：

| 情況 | 處置 |
|------|------|
| 數字仍正確 | 不動。可選擇性更新日期戳 |
| 數字已變、結論不變 | **優先改寫成不帶數字的定性描述**；更新數字是次選（下次還會再漂） |
| 數字已變且結論翻轉 | **P0** —— 這條規則現在正在誤導 agent |
| 量測方法已不存在（檔案沒了、指令沒了） | 該段落已無錨點，刪或改寫 |

> 帶日期戳的自我更正（「已於 X 推翻」）**不適用本步驟** —— 它記的是歷史事件，不是現況宣稱。
> 判別法：**這句在講「現在是什麼」還是「當時發生了什麼」？** 前者才要重驗。

#### 清點數字一律清掉 —— 包含目前還正確的那些

上表是「已漂的怎麼辦」。更強的一條是：**設定檔本來就不該有 repo 內容的清點數。**
專案數、處數、行數、條數、「零使用」—— 這類數字有兩個問題：**必然漂移且沒有任何機制會發現**，
而且**對 agent 完全沒幫助**（它需要的是「該做什麼」與「怎麼判斷」，不是庫存清單）。

所以**量起來仍正確的也要清** —— 正確只是暫時的，留著就是留一個沒人會發現的漂移源。

判別法：**這個數字是「可執行的閾值／已列舉的程序步數」還是「repo 內容的清點」？**

| 留 | 刪或改定性 |
|----|-----------|
| 閾值：「> 500 行就拆」「連跑 2–3 次判 flaky」「timeout 傳 1 秒」 | 清點：「6 個下游」「28 處」「18 條」「495 行」 |
| 規格：「256-bit」「SHA-256」「縮排 4 個空格」 | 統計：「零使用」「只有 1 處使用」 |
| 已列舉的程序步數：「三處都要改，缺一不可」 | 節標題的項數：「兩個反覆根因」（後來變 3 個） |

**歷史量測不受此限**（「2026-08-10 實測 37 → 185 筆失敗」），理由同上方判別法。

> 附帶效果：清完之後本步驟的「重跑量測比對數字」幾乎無事可做，檢查反轉成
> **grep 有沒有人又寫回清點數字**。**移除漂移源優於定期偵測漂移。**

### 步驟 3 — 衝突與重複

同一主題散在多檔時，結論可能已經分岔。先找出跨檔共同主題：

```bash
for f in .claude/rules/*.md ~/.claude/rules/*.md; do
  echo "### ${f/#$HOME/~}"; grep -E '^#{2,3} ' "$f" | sed 's/^/  /'
done
```

比對重疊的節標題，逐組讀出結論是否一致。三種樣態：

| 樣態 | 處置 |
|------|------|
| **直接矛盾** — A 說必須、B 說禁止 | **P0**。定出哪個為真，另一邊刪除或改為指向前者 |
| **同義重述** — 兩處講同一件事、都對 | 留最完整的一份，另一處改為單行交叉引用 |
| **刻意分工** — 兩檔各管一面，文件已自述邊界 | 不動。**確認那句邊界宣告本身還成立** |

也要檢查**檔案內部**的矛盾：規則常在新增段落時與舊段落打架。特別留意帶「例外」「但是」
「唯一」的句子 —— 出現第二個「唯一」就是訊號。

#### 與程式碼 / 腳本重複（最容易漂，且最難發現）

前面比的是「規則 vs 規則」。**還要比「規則 vs 已有權威來源的實物」** —— 這類重複比跨檔矛盾
更危險：兩份規則打架時讀者會察覺，但規則與程式碼不一致時**讀者只會相信規則**。

逐檔找「在描述某個檔案的內容或行為」的段落，對照該檔是否已自我說明：

| 規則裡的東西 | 權威來源 | 處置 |
|---|---|---|
| 列舉成員清單、API 簽章、參數順序 | 原始碼的 XML doc | 只指路，**絕不複寫** |
| 腳本行為、容器名、環境變數預設值 | 該腳本的檔頭註解 | 指路；檔頭沒寫就補在檔頭 |
| 建置閘門的補救步驟 | 該 analyzer / MSBuild 的**錯誤訊息文字** | 不必記 —— 撞到就看得到 |
| 版號、套件版本 | `Version.props` / `Directory.Packages.props` | 只指路 |
| 抄進規則的多行 bash | 應該抽成可執行腳本 | 抽出，規則只留一行呼叫 |

**留下來的應該只有「權威來源沒有的部分」** —— 判準、已否決的做法（「別再試那四種修法」）、
以及對 agent 的行為要求（「不得為了讓 hook 通過而改測試」）。那些程式碼裡不會有。

> **實例（bee-library，2026-08-12）**：`security.md` 複寫了兩個列舉的成員表，
> 而列舉早已改名加前綴、多了一個值、attribute 的參數順序也不同 ——
> **照抄那段範例會編不過**。同一次掃描還發現規則複寫了 `BEE9001` 錯誤訊息裡的補救步驟、
> `test.sh` 檔頭的容器清單、`ILLink.Descriptors.xml` 檔頭的機制說明。
>
> **這類漂移沒有任何機制會發現**：編譯器不看規則檔、測試不跑它、CI 不驗它。
> 而它與步驟 2（過期的量化斷言）不同 —— 那類至少可以重跑 grep 比對，這類要人去讀兩邊。

### 步驟 4 — 常駐 vs 按需錯置

**這一步通常貢獻最大的減量，且不損失任何知識。**

逐檔掃常駐區，用第一原則的四分類表判每個段落。凡歸類為「推導過程 / 實測數據 /
歷史敘事」者，都是搬家候選 —— 搬到按需區，常駐只留一句結論 + 指路。

搬去哪（依槓桿大小排序）：

1. **子目錄的 `CLAUDE.md`** —— 規則的違反者若集中在某個目錄樹，就搬進該目錄的
   `CLAUDE.md`。**這通常是最大的一筆減量**，詳見下節。
2. 專案若已有按需脈絡目錄（如 `docs/repo-ops/gotchas/`），**沿用既有結構**，不要另立新的。
3. 沒有的話，**先提議建立**（在報告中說明），不要自作主張建目錄。
4. 內容若只服務單一工作流程（「怎麼新增一個 X」），更好的家是 **skill** —— 呼叫時才載。
5. **多行 bash / grep 配方一律抽成可執行腳本**，規則只留一行呼叫。抄在文件裡的命令
   只會靜默過期，抽成腳本至少跑得起來、改一處；把「為什麼要這樣寫」寫進腳本檔頭。

判別捷徑：**這段是不是只有在做某類特定工作時才需要？** 是 → 按需區。
每個 session 都該知道 → 常駐。

#### 路徑限定規則下沉到子目錄 `CLAUDE.md`

**判準不是「這個檔講哪個專案」，而是「違反這條規則的人會在哪個目錄工作」。**
兩者常常不同 —— 某 repo 的「cache 內定義資料不可異動」講的是定義層物件，但違反者是
BO / Repository / UI 的作者，所以它**必須留常駐**。

**先驗機制，再搬。** 子目錄 `CLAUDE.md` 若不是 lazy loading，搬過去的規則會**靜默失效**
—— 不報錯，只是未來每個 session 都少掉那批規則。賭錯的代價不對稱：

| 若機制是 | 後果 |
|---|---|
| 啟動即載全文 | 省 0，無害 |
| 啟動發現、觸及才載 | 真正省下來 ✅ |
| **只認 root `CLAUDE.md`** | **規則靜默消失** |

驗法（**必須在新 session 做** —— session 啟動後才建的檔，「啟動即載」與「不生效」的觀測
完全相同，當下那個 session 分辨不出來）：放一個帶唯一標記的探針 `<dir>/CLAUDE.md`，
新 session 裡問兩次「context 有沒有那個標記」—— 一次在動任何工具前，一次在 Read 過該目錄
下某個檔之後。前否後是 = lazy，可搬。

> **實測（2026-08-12，頂層 session）：是 lazy loading**，且**祖先層也會載入**
> —— 讀 `tests/Bee.Tests.Shared/Foo.cs` 會注入 `tests/CLAUDE.md`。
> **但「只 Write 新檔、沒 Read 任何既有檔」是否觸發仍未驗證**，所以常駐區要留一句
> 「動 `<dir>/` 前先 Read `<dir>/CLAUDE.md`」當保險。

**切分原則：檔內再分一層，不是整檔搬走。** 每支通常只有 3–8 行是「動筆前必須知道、
晚載入就來不及」的設計約束（選錯 fixture、集合要繼承基底、欄位一律 NOT NULL），
那些留常駐；佔絕大多數的踩雷細節與操作程序才下沉。

**只有一個目錄、一種讀者、內容自足的規則才乾淨**（典型是 `tests/`）。其餘多半跨兩三棵樹，
逐節判 audience 後**會有幾支判定不該下沉** —— 那是正確結果，不是失敗。判定不下沉時
**在報告寫下理由**，否則下次健檢會再花一輪重新推導。

### 步驟 5 — Skill / Command / Plugin 健檢

**description 必須解析 frontmatter 取完整值，不能 `grep -m1 '^description:'`** ——
YAML 的折疊 / 字面字串（`description: >` 或 `|`，內容在後續縮排行）會讓 grep 只抓到
`description: >` 那一行，量出十幾個字。**量錯的後果不是少了精度，是判斷整個反過來**：
一支 500 字的 description 會被量成 15 字，於是「該不該壓縮」問不出來，還會被誤讀成
frontmatter 壞掉（實測 2026-09-05，差點把一支正常的 skill 報成缺欄位）。

```bash
python3 - .claude/skills ~/.claude/skills <<'EOF'
import io, os, sys

BLOCK = ('>', '>-', '>+', '|', '|-', '|+')

def frontmatter_description(path):
    """回傳 (description, 錯誤訊息)；支援單行、折疊(>)、字面(|) 與縮排延續行。"""
    lines = io.open(path, encoding='utf-8').read().split('\n')
    if not lines or lines[0].strip() != '---':
        return None, '無 frontmatter'
    try:
        end = lines.index('---', 1)
    except ValueError:
        return None, 'frontmatter 未閉合'
    fm = lines[1:end]
    for i, ln in enumerate(fm):
        if not ln.startswith('description:'):
            continue
        head = ln[len('description:'):].strip()
        parts = [] if head in BLOCK else ([head] if head else [])
        for cont in fm[i + 1:]:
            if cont.strip() == '':
                continue
            if cont[:1] in (' ', '\t'):      # 縮排 = 同一個 scalar 的延續
                parts.append(cont.strip())
            else:                            # 回到頂層 = 下一個 key
                break
        return ' '.join(parts), None
    return None, '缺 description'

def frontmatter_name(path):
    for ln in io.open(path, encoding='utf-8'):
        if ln.startswith('name:'):
            return ln[len('name:'):].strip()
    return None

rows = []
for root in sys.argv[1:]:
    root = os.path.expanduser(root)
    if not os.path.isdir(root):
        continue
    for d in sorted(os.listdir(root)):
        if not os.path.isdir(os.path.join(root, d)):   # README.md 之類非 skill 目錄
            continue
        sk = os.path.join(root, d, 'SKILL.md')
        if not os.path.exists(sk):
            print('缺 SKILL.md: %s' % os.path.join(root, d)); continue
        n = frontmatter_name(sk)
        if n != d:
            print('name 與目錄名不符: %s (name=%s)' % (sk, n))
        desc, err = frontmatter_description(sk)
        if err:
            print('%s: %s' % (sk, err)); continue
        rows.append((len(desc), d, root))

for chars, d, root in sorted(rows, reverse=True):
    print('%5d 字 %s %-40s %s' % (chars, '⚠' if chars > 500 else ' ', d, root))
EOF
```

> 長度以**字元**計（`len`），不是位元組 —— 舊版用 `wc -c`，中文描述會被高估三倍。

檢查項：

- **frontmatter 完整**：`name` 存在且等於目錄名；`description` 存在。
- **description 是常駐成本** —— 它每個 session 都載入。過長的描述要壓縮，但**不要為了短而砍掉觸發詞**：
  description 的工作是讓 skill 在對的時候被叫用，觸發詞漏了等於 skill 等於不存在。
  **建議約 500 字元以內**（上面的腳本會標 ⚠）：保留觸發詞與「不負責 X（見 other-skill）」的劃界句，
  「這支 skill 涵蓋哪些內容、有哪些踩雷」搬進本文 —— 那些是叫用後才需要的。
  過長不只是成本，還可能讓描述根本不出現（見下一項）。
  > 實測（polhem，2026-12-01）：八支過長的描述依此壓到 330–560 字元，觸發詞全數保留。
- **描述有沒有真的出現在 session 的 skill 清單裡。** 上一項只驗 frontmatter 有寫，驗不到
  **載入後描述被拿掉**。做法：用上面的腳本列出所有 skill 名（使用者層、專案層；已安裝 plugin
  的 skill 把 `~/.claude/plugins/cache/<mp>/<plugin>/<生效版本>/skills` 加進腳本參數），逐一對照**當前 session 系統提示裡的 skill 清單**，找出只有名字、沒有描述的那些。
  只有名字的 skill 不會被自動觸發，只有使用者明確點名時才叫得到 —— 等於它的 description 白寫了。
  必須在**以目標 repo 為工作目錄啟動的 session** 裡對照，專案層 skill 只出現在那裡。
  - **session 在 `.claude/worktrees/` 底下時，清單裡的專案層 skill 來自主 checkout，不是 worktree 自己那份。**
    所以驗證 skill 的改動之前，先確認**主 checkout** 已經包含那次改動（`git -C <主 checkout> log --oneline -1`）；
    PR 分支上的改動、或主 checkout 還沒 pull 的 main，清單都看不到。
    主 checkout 有變動時，執行中的 session 清單會中途換新，不一定要開新 session。
  - **哪幾支的描述被拿掉，每個 session 不一樣。** 檔案沒改，換一個 session 缺的就可能是另一批。
    一次對照只代表「這個 session 缺哪幾支」，不是那支 skill 固定的狀態：
    修完要在主 checkout 更新後的 session 裡再對照一次，看缺的有沒有減少，
    不要拿一次「有描述」當作已經修好的證據。
  > **觀察（polhem，2026-12-01）**：五支專案 skill（描述 800–1,100 字元）在清單裡只有名字；
  > 同一份清單裡 `anthropic-skills:docx` / `pptx` / `xlsx` 等也沒有描述。推測是清單總長度有上限、
  > 超過時部分描述被拿掉，**但機制未驗證** —— 哪些被拿掉、依什麼順序，都還不知道。
  > 所以這項不能靠「描述夠短就安全」推論，**每次健檢都要實際對照清單**。
  >
  > **後續（2026-12-02）**：八支描述縮到 330–560 字元並合併之後，第一次驗證的新 session 開在 worktree，
  > 清單仍是舊描述。worktree 的檔案已經是新版，清單卻和主 checkout（還停在合併前）的舊檔一字不差，
  > 這次量測因此無效。主 checkout 快轉後重測，十支專案 skill 都有描述；
  > 缺描述的從 17 支降到 12 支，剩下的都是 plugin 與內建 skill。
  > 被拿掉的是整段描述，139 字元的短描述也會被拿掉，挑中哪幾支仍看不出規律。
- **觸發重疊**：兩個 skill 的觸發情境若大幅重疊，agent 會挑錯。合併，或在各自 description
  末尾明確劃界（「**不負責 X（見 other-skill）**」）。
  **必須把使用者層與專案層合併成一份清單再比對** —— agent 看到的就是合併後的單一清單。
  分層各自比會漏掉跨層的那組（實測漏過一次：兩支都吃「建一個 X 後端」，一支在使用者層、
  一支在專案層）。
- **skill 的歸屬層**：內容若綁定單一專案 / 框架（拿掉它整份失效），該放專案層而非使用者層 ——
  否則它的 description 會在每個 repo 都收常駐費。順手確認**使用者層是否有版控**
  （見「動手改的規則」第 6 條）。
- **SKILL.md 內引用的檔案存在**：套用步驟 1 的同一個檢查，範圍換成 skill 目錄。
- **零使用的 skill**：長期沒被叫用的，通常是 description 觸發不到，不是功能沒用 ——
  **先修描述，不要急著刪**。

#### 生命週期：這個 skill 描述的工作還會不會再發生？

上面那些檢查的是**觸發面**（叫不叫得到、會不會叫錯）。它們回答不了另一個問題：
**這份工作本身是不是已經結束了。** 兩者必須分開問 —— 一支 description 寫得完美、
歸屬層正確、引用全部有效的 skill，仍然可能是為一次性任務寫的，而那個階段早就過去。

依序問三題：

1. **這個 skill 描述的工作還會再發生嗎？**
   - 會週期性再發生（發版、發文、新增模組、每加一個平台頭就重走一次）→ **保留**
   - 一次性完成且成果已落地（某次遷移、某次打包、某個 app 建起來了）→ **候選清理**
   - 分不出來 → **需使用者判斷**，不要猜
2. **內容是「程序知識」還是「踩雷誌」？** 踩雷誌即使那次任務結束仍有價值（下次踩同一個雷），
   但未必該留在 skill —— 見下方降級對照。這種標 **降級**，不是刪除。
3. **description 裡有沒有自己寫下的劃界句？**「X 已非首選」「沒指名時請用 Y」這類句子
   多半是上一輪健檢留下的緩刑，**它本身就是候選清理的直接線索** —— 去查那次緩刑的理由還在不在。

**判定證據在 repo 裡，不在 `SKILL.md` 裡。** skill 內文永遠會說自己有用；要看的是這套做法
現在還有幾個消費者。掃**所有**工作 repo，不只當前這個：

```bash
# 這個 pattern / 技術棧還有幾個消費者？
grep -rl "<該 skill 的標誌性識別字>" <repos 根> --include="*.<ext>" | grep -v "/bin/\|/obj/"
# 對應的技術棧是不是已經被移除過？
git log --oneline -i --grep="<技術棧名>" | head
```

零消費者、或唯一消費者的那次工作已 commit 完成，就是「不會再發生」的實證。

**降級目標對照：**

| skill 的內容性質 | 降級到 |
|---|---|
| 某 repo 專屬的踩雷（症狀 / 根因 / 正解） | 該 repo 的踩雷誌目錄（`docs/repo-ops/gotchas/` 之類）—— 進版控、review 得到、隨程式碼演進 |
| 單一專案的建置 / 打包程序 | 該專案的 `README.md` 或 `docs/` |
| 只有一兩行的結論（「不要改回 X，因為…」） | 直接寫進**原始碼註解**，緊貼被保護的那行 |

分級落在報告的 **P2**（降級與清理都是搬家或移除，不是正在誤導 agent 的 P0 / P1）。
標成「需使用者判斷」的，**必須寫出決定性問題是什麼**（「未來還會不會再有第二個 X？」）
並附上兩邊的證據 —— 只寫「看情況」等於把判斷丟回去卻沒附上判斷所需的資訊。

> **實例：** 某支為某 UI 框架寫的 scaffold skill，該框架六週前已被一個明寫「移除 X」的
> commit 從 repo 整個拿掉，全部工作 repo 對它的建置屬性零命中。上一輪健檢確實掃到它
> 與另一支 skill 觸發重疊，依「先修描述、不急著刪」加了劃界句就收工 —— **而修描述
> 修不掉一個已經消失的使用場景**，它因此又留了六週。

### 步驟 5b — Plugin 版本漂移（有裝 plugin 才做）

**同一個 plugin 會同時存在於四個位置，各自獨立漂移。** 只看其中一兩個必定誤判：

| 位置 | 怎麼看 | 誰更新它 |
|------|--------|---------|
| 開發用 clone | `git -C <plugin-repo> log --oneline -1` 與 `git status` | 你手動 commit / push |
| marketplace clone | `git -C ~/.claude/plugins/marketplaces/<mp> log --oneline -1` | `claude plugin update` 時拉取 |
| 已安裝 cache | `ls ~/.claude/plugins/cache/<mp>/<plugin>/` | `claude plugin update` 時解出新版目錄 |
| **安裝註冊表** | `~/.claude/plugins/installed_plugins.json` | 指向 cache 中的**哪一版**才生效 |

```bash
MP=<marketplace-name>; PLUGIN=<plugin-name>; REPO=<plugin-repo-path>
echo "開發 clone:"; git -C "$REPO" log --oneline -1; git -C "$REPO" status --short
echo "marketplace:"; git -C ~/.claude/plugins/marketplaces/$MP log --oneline -1
echo "cache 目錄:"; ls -1 ~/.claude/plugins/cache/$MP/$PLUGIN/
echo "註冊表（實際生效）:"
python3 -c "
import json,os
d=json.load(open(os.path.expanduser('~/.claude/plugins/installed_plugins.json')))
for k,v in d['plugins'].items():
    for e in v: print(' ', k, '| scope=', e.get('scope'), '| ver=', e.get('version'), '|', e.get('projectPath','-'))
"
```

兩個必知的陷阱：

1. **註冊表對同一個 plugin 會有多筆，user scope 與 project scope 各一。
   project scope 覆蓋 user scope。** `claude plugin update` **預設只更新 user scope**
   （`--scope` 的 default 就是 `user`），即使你人在該 repo 目錄下也一樣 ——
   輸出會明講 `at user scope`。project scope 必須顯式指定：

   ```bash
   cd <目標 repo>                                                # ← 不是選配，見下方警告
   claude plugin update <plugin>@<marketplace> --scope project
   ```

   兩者都要跑。其他 repo 的 project scope 不受影響，得各自到該 repo 下再跑一次 ——
   而且從這個 repo 完全看不出來它們落後了，只有讀註冊表才知道。

   > ⚠️ **`--scope project` 跑錯目錄不會失敗，它會成功地更新別的 repo。**
   > 「project」指的是**當前工作目錄所屬的那個 repo**，不是你心裡想的那個。在 `/tmp`
   > 或另一個 repo 下執行，指令照樣回綠燈，只是括號裡的 `projectPath` 是別人的：
   >
   > ```
   > ✔ Plugin "dev-workflow" updated from 2.5.0 to 2.11.0 for scope project
   >   (/Users/…/另一個 repo)        ← 目標那筆原封不動仍是 2.5.0
   > ```
   >
   > 實測 2026-09-05。**這是「回報成功、目標沒動」，比失敗更難察覺** ——
   > 失敗至少會讓你回頭看，綠燈只會讓你收工。

   **因此更新後必須驗證，而且驗證的對象是註冊表裡 `projectPath` 等於目標 repo 的那一筆，
   不是指令輸出。** 沿用上面那段讀註冊表的 python，加上目標路徑過濾：

   ```bash
   TARGET=<目標 repo 絕對路徑>; PLUGIN=<plugin-name>
   python3 -c "
   import json, os, sys
   target, plugin = sys.argv[1], sys.argv[2]
   d = json.load(open(os.path.expanduser('~/.claude/plugins/installed_plugins.json')))
   hit = [e for e in d['plugins'].get(plugin, []) if e.get('projectPath') == target]
   if not hit:
       print('❌ 註冊表沒有 projectPath=%s 的 %s —— 更新打到別的 repo 去了' % (target, plugin))
   for e in hit:
       print('scope=%s ver=%s %s' % (e.get('scope'), e.get('version'), e.get('projectPath')))
   " "$TARGET" "$PLUGIN"
   ```

   版本沒變就是更新打到別處了，回到目標 repo 目錄再跑一次。
2. **開發 clone 有未 commit 的改動時，後面三個位置永遠拿不到。**
   健檢時第一個要看的是 `git status`，不是版本號 —— 版本號在 `plugin.json` 裡，
   改了但沒 commit 一樣顯示新版，看起來像已經發布了。

> 重開 app **不會**更新任何一層 —— 它只重讀註冊表。正確順序是
> **commit + push → `claude plugin update`（user 與 project 兩次）→ 開一個新 session**。

**「Restart to apply changes」指的是新開 session，不是重開整個行程**（實測 2026-08-12）。
註冊表在 **session 啟動時**讀取，不是行程啟動時 —— 在既有的 Claude Code 行程裡開一個
新 session，就會載到更新後的版本。當前 session 則不會熱更新，改到天亮也看不到。

### 步驟 5c — Plugin 資訊清單的兩份副本（自有 marketplace 才做）

**同一份 plugin metadata 同時存在於兩個檔，而只有 `version` 有閘門。**

`marketplace.json` 的 `plugins[]` 條目與該 plugin 的 `.claude-plugin/plugin.json`
都可以帶 `name` / `description` / `version` 等欄位。Claude Code **只檢查 `version`**
（錯誤訊息：`Version mismatch: plugin.json says "…". plugin.json wins at install time,
so update the marketplace entry to "…"`）。**`description` 沒有任何檢查** ——
改一邊忘了另一邊，不會有任何東西出聲。

**不要用「省略 marketplace 的 description」來消除這份重複。** schema 上它確實是選填
（plugin 條目只有 `name` 與 `source` 必填），但省略的後果不對稱（實測 2026-09-05）：

| | 條目**有** description | 條目**省略** |
|---|---|---|
| 安裝前瀏覽（`plugin list --available --json`） | 顯示它 | **欄位根本不存在** |
| 安裝後（`plugin details`） | 顯示它 | 回退到 `plugin.json` |

安裝前那一格正是別人決定要不要裝的依據。

**兩個欄位的結論相反，別一視同仁：**

- **`version` 乾脆不要寫進 marketplace 條目。** 安裝時本來就是 `plugin.json` 說了算，
  寫在條目裡只是製造一個會漂、且漂了會讓 Claude Code 報錯的副本。省略它 = 重複歸零。
- **`description` 不能省**（省了就沒有安裝前的描述），所以只能靠**每次健檢比一次**：

```bash
MP=<marketplace-repo-path>
python3 - "$MP/.claude-plugin/marketplace.json" <<'EOF'
import json, io, os, sys
mp = sys.argv[1]; root = os.path.dirname(os.path.dirname(mp))
for e in json.load(io.open(mp, encoding='utf-8')).get('plugins', []):
    src = e.get('source')
    if not isinstance(src, str):          # 遠端來源的 plugin.json 不在本 repo，跳過
        print(f"  ·  {e['name']}: 遠端來源，無法就地比對"); continue
    pj = os.path.join(root, src, '.claude-plugin', 'plugin.json')
    if not os.path.exists(pj):
        print(f"  ⚠  {e['name']}: 找不到 {pj}"); continue
    p = json.load(io.open(pj, encoding='utf-8'))
    for f in ('version', 'description'):
        if f not in e:
            print(f"  ·  {e['name']}.{f}: marketplace 未寫" +
                  ("（安裝前瀏覽看不到）" if f == 'description' else ""))
        elif e[f] != p.get(f):
            print(f"  ❌ {e['name']}.{f}: 兩份不一致")
EOF
```

> 這條是踩出來的：2026-09-05 改了 `plugin.json` 的 description 卻沒動 `marketplace.json`，
> 而兩者**在那之前就已經分岔**（少了一句，來自更早的一次改動）。沒有任何機制發現過。

### 驗證載入了什麼：問 peer session，別急著開新的

`ListAgents` 會列出這台機器上其他的 Claude session。**挑一個啟動時間晚於更新的，
用 `SendMessage` 直接問它看得到哪些 skill** —— 它啟動時載入的東西就是答案。
**專案層 skill 例外**：清單來自主 checkout（見步驟 5「描述有沒有真的出現在 session 的 skill 清單裡」），
所以要看的是主 checkout 有沒有那次改動，不是對方的啟動時間。
比起 `start_session`（多開一個 session）或 `claude -p`（另一個行程，且可能因 OAuth 過期而起不來），
這是最輕的一條，且不需要任何人動手。

問話要指定**可分辨版本的探針**，不要只問「有沒有更新」：

- **新增的 skill 名**（只存在於新版）
- **更名前後的兩個名字**（如 `plan-handoff` → `session-handoff`）—— 更名是最好的探針，
  一眼分辨且不受描述改寫干擾

並明講「照你 skill 清單裡實際寫的回我，不要去讀磁碟上的檔案」——
否則對方可能去 `ls` cache 目錄，那回答的是磁碟狀態，不是它載入的狀態，題目就答錯了。

### 步驟 6 — 記憶

**委派給 `anthropic-skills:consolidate-memory`**，不要在這裡重造一套。它已經處理合併重複、
修正過期、修剪索引。

記憶檔的**路徑引用**已在步驟 1 一併掃過 —— 那道要在對應 repo 的根目錄跑，不要假設
`consolidate-memory` 會替你驗 repo 裡的檔案還在不在。
除此之外，本 skill 只負責一件它不管的事：**判斷記憶檔裡有沒有東西該搬進 repo**。
記憶是私有、未入版控、換機器就沒了；凡屬「團隊該共享、該隨程式碼演進、該被 review」的
知識，正確的家是 `rules/` 或按需文件，不是記憶。

---

## 報告格式

寫進 scratchpad（拋棄式產物，不入版控）。決議落地後才改動實際檔案。

```markdown
# 設定檔健檢 — YYYY-MM-DD

## 基線
常駐 XXX,XXX 字元（約 NNk tokens），N 個檔。前次 YYY,YYY（+N.N%）。

## P0 — 正在誤導 agent（建議立即處理）
- [ ] `<檔>:<行>` — <一句問題> → <建議動作>

## P1 — 失效 / 矛盾（應處理）
## P2 — 搬家候選（減常駐成本，不損知識）
- [ ] `<檔>` §<節> — <N> 字元，屬「推導過程」→ 搬 `<目標>`，常駐留一句結論

## P3 — 精簡建議（可選）

## 已檢查且乾淨
<明確列出，讓下次健檢知道哪些不必重看>
```

**「已檢查且乾淨」不可省略。** 沒有它，下次健檢無法區分「這項沒問題」與「這項上次沒查」。

再加一節 **「下次健檢的方法缺口」**：本次有哪些問題是**做別的事時才順手發現的**
（代表某個步驟的掃描範圍不夠），以及哪些判定不下沉／不精簡**及其理由**。
沒有這一節，下次會再花一輪重新推導同樣的結論。

> 產出位置預設 scratchpad（拋棄式）。**使用者若要求進版控**，改寫成該 repo 的 plan
> 文件並附連結 —— 此時它同時是「決議紀錄」與「執行進度」，逐階段更新狀態。

---

## 動手改的規則

1. **逐項確認後才改**，不要拿到報告就整批套用。
2. **一類一次 commit**（失效引用一批、搬家一批），讓每筆改動可獨立回退。
3. **搬家是移動不是重寫** —— 原文照搬到目標檔，常駐區改成結論 + 指路。順手改寫等於
   在沒有測試的情況下重構。
4. **改完驗證雙語同步**：文件若有 `.md` / `.zh-TW.md` 雙版，兩份都要改。
5. **不為了讓數字好看而刪內容** —— 常駐量是指標不是目標。
6. **精簡前先確認回退能力。** 專案層 `.claude/` 通常在 repo 的 git 內，
   但**使用者層 `~/.claude` 很可能完全沒有版控** —— 那裡的規則與 skill 一旦改壞就找不回來。
   動它之前先確認有歷程；沒有就先建立（白名單式 `.gitignore` 只放行設定語料，
   **排除 session 逐字稿、plugin cache 與任何憑證**），並讓**第一個 commit 是精簡前的狀態**。
7. **搬完要驗「指路的目標真的承接了」。** 把內容搬走並在原處改成一行指路之後，
   `grep` 目標檔確認那段真的在裡面。**空指路比留著原文更糟** —— 它看起來已經處理好了。
   實測踩過一次：把一段命令配方指向某按需文件，而那份文件當時並沒有那段。
8. **同一個檔混有別人未 commit 的改動、只想 commit 自己那段時，不能用 `git commit -- <檔>`。**
   帶路徑的 commit 收的是**該檔工作樹的整份內容**，不是 index 裡暫存的那段 ——
   先 `git add -p` 只暫存自己的 hunk 再帶路徑 commit，別人的改動照樣一起進去。正確做法：
   1. `git apply --cached <只含自己 hunk 的 patch>`（或 `git add -p`）暫存自己那段
   2. `git diff --cached` 核對 index 裡只有自己的改動
   3. **不帶路徑** `git commit`
   4. `git show HEAD` 看實際 commit 進去的內容

   > 實測踩過（`~/.claude`，2026-12-01）：健檢修正與另一個 session 未 commit 的改動在同一個規則檔，
   > 帶路徑 commit 把兩邊一起收進去，`git show HEAD` 才發現，在推送前修正。

---

## 反模式

| 反模式 | 為什麼錯 |
|--------|---------|
| 「這段很長，精簡一下」 | 長度不是判準。**先問它會不會改變行為** |
| 砍掉踩雷紀錄與自我更正 | 它們是唯一阻止重蹈覆轍的東西，且作者通常已明示為何保留 |
| 自動套用報告 | 誤刪的規則不會報錯，只會讓未來每個 session 悄悄做錯 |
| 為湊「單一真相來源」硬合併刻意分工的兩檔 | 文件已自述邊界時，分工是設計不是重複 |
| 把所有數字都更新成最新 | 歷史紀錄（「當時量到 37 筆」）本來就該保留舊值 |
| 沒有基線就開始砍 | 沒有前後數字，無從判斷這次健檢有沒有用 |
| 在報告裡建目錄 / 改結構 | 結構決策要先提議、經確認 |
| 把列舉成員 / API 簽章 / 腳本行為抄一份進規則 | 那些有權威來源，複寫必漂而且沒有機制會發現 |
| 拿 `Type.Member` 全名去 grep 原始碼 | 全名在程式碼裡從不字面出現，會把每一筆都報成失效 |
| 沒剝註解就 grep 成員名 | 「刻意不存在」的註解會冒充成「成員還在」，掃描全綠但規則早已失效 |
| 沒驗機制就把規則搬進子目錄 `CLAUDE.md` | 若它不是 lazy loading，規則會**靜默失效**、不報錯 |
| 搬完不驗目標檔真的承接了 | 空指路看起來已處理好，比留著原文更糟 |
| 動使用者層設定前沒確認有版控 | `~/.claude` 常常不是 git repo，改壞就找不回來 |
| 只在同一層內比對 skill 觸發重疊 | agent 看到的是使用者層 + 專案層合併後的單一清單 |
| 只查觸發面、不問工作是否已結束 | description 完美、引用全有效的 skill，照樣可能是為一次性任務寫的 |
| 把踩雷誌型的 skill 直接刪掉 | 雷還在，下次會重踩 —— 該降級到該 repo 的踩雷誌，不是移除 |
| 只驗 frontmatter 有 description 就算數 | 描述可能在載入後被拿掉，只剩名字 —— 要對照 session 實際的 skill 清單 |
| 在 worktree 的 session 驗證專案 skill 的改動，沒先確認主 checkout 已更新 | 清單讀的是主 checkout 那份，看到的是舊版，這次量測不算數 |
| 對照一次清單「有描述」就判定修好 | 被拿掉的是哪幾支每個 session 不同，一次結果只代表那個 session |
| 路徑前綴寫死成某個 repo 的目錄結構 | 別的 repo 的自訂目錄（`maintainers/`）整批漏掃，而且看起來是全綠 |
| `git add -p` 之後 `git commit -- <檔>` | 帶路徑 commit 收的是工作樹整份，別人未 commit 的改動會一起進去 |

---

## 執行頻率

**先手動跑，累積 2–3 次再考慮自動化。** 排程一個還沒驗證過價值的流程，只會產生
沒人看的報告。

有節奏可綁時，最自然的錨點是**發版後**（版本節奏 ≒ 規則漂移節奏），而不是固定日曆週期 ——
沒有變動的月份跑健檢是純浪費。
