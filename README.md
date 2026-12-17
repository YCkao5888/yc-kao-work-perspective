# YC Kao Work Perspective

**將 YC Kao 過往的工程經驗、決策邏輯與工作方法，轉化為 AI Agent 可重複使用、驗證及持續維護的 Skill。**

目前版本：**v0.1**（初版，2026-12-17）

## 1. 專案定位

本專案參考 [Nuwa Skill](https://github.com/alchaincyf/nuwa-skill) 的蒸餾方法，從實際工作對話、決策情境及對 AI 產出的修正紀錄，萃取可應用於新任務的心智模型、操作方法、決策規則與經驗案例。

這不是模型微調或 Knowledge Distillation，不會修改 LLM 權重，也不是獨立的 AI 應用程式。它是一份供 AI Agent 按需載入的工作方法 Skill，應與使用者當前需求、專案資料及相關專業 Skill 搭配。

核心原則：

- 先釐清真正的問題、決策目的及當前階段。
- 先確認既有能力與實際限制，再提出有增量價值的改善。
- 透過分階段驗證降低不確定性，避免過早投入或過度設計。
- 區分假設、規劃、實作、測試及已驗證成果。
- 將反覆出現的有效經驗沉澱成可重用、可維護的工作方法。

### 適用情境

| 領域 | 可協助的工作 |
| --- | --- |
| 需求分析 | 需求訪談整理、釐清待確認事項、功能範圍及優先序 |
| 技術評估 | AI 技術選型、PoC、硬體及工時評估、部署限制 |
| 產品化規劃 | MVP、Roadmap、Milestone、功能範圍及驗收條件 |
| RD 管理與協作 | 既有平台改善、資源評估、工作分工及開發交付 |
| 研究與成效評估 | 資料需求、現況基準、評估方案與續做判斷 |
| AI Agent 協作 | 可直接執行的 Prompt、Skill 維護、版本管理與迭代 |
| 工作交付 | 技術簡報、需求文件、績效及進度報告 |

此 Skill 是個人化的**決策輔助框架**，並非 YC Kao 本人或替本人作出承諾的代理人。它不能取代專業領域的知識、現場資料或實際驗證。

## 2. Repository 結構

```text
yc-kao-work-perspective/
├── README.md                 # 使用及維護說明（給人閱讀）
├── SKILL.md                  # Agent 核心指令與工作方法
├── FIDELITY.md               # 保真度、A/B 測試及迭代紀錄
└── references/
    ├── casebook.md           # 工作決策案例
    ├── voice.md              # 溝通風格與表達偏好
    └── research.md           # 調研底稿、來源、萃取依據及盲區
```

| 檔案 | 何時使用 |
| --- | --- |
| [SKILL.md](SKILL.md) | Agent 執行任務時的主要規則；包含心智模型、操作方法、決策準則及能力邊界 |
| [casebook.md](references/casebook.md) | 需要類比過往決策、了解原則的來源及失效條件時 |
| [voice.md](references/voice.md) | 需要依據實際表達偏好調整輸出時 |
| [research.md](references/research.md) | 維護者需要回查資料、來源、推論、反例及萃取限制時 |
| [FIDELITY.md](FIDELITY.md) | 驗證 Skill 是否有增量、辨識弱點並記錄測試結果時 |

日常使用以 `SKILL.md` 為主，按任務需要讀取參考資料；不需要每次載入全部歷史案例。README 與 FIDELITY 是給使用者和維護者的說明及評估資料，非必要執行指令。

## 3. 如何使用

### 方式 A：直接交給 AI Agent（推薦先測試）

先將本 Repository clone 至 Agent 可讀取的環境：

```bash
git clone https://github.com/YCkao5888/yc-kao-work-perspective.git
```

再將下列指令交給 Agent：

```text
請讀取 yc-kao-work-perspective/SKILL.md，
並將其作為本次任務的工作方法與決策輔助框架。

依照當前任務需要，按需參考 references/ 中的案例與資料，
區分已知事實、合理推論及待確認事項。

若 Skill 與我本次的明確要求不一致，以目前的要求為優先。
先完成本次任務，不要自行修改 Skill。

本次任務：
[在這裡填入你的需求、現況、限制與期望交付成果]
```

此方式不依賴 Agent 自動探索 Skill 的功能；任何可讀取資料夾及 Markdown 文件的 Agent 都可以嘗試使用。

網頁版 AI 若不具檔案系統存取能力，可上傳 `SKILL.md` 及必要的 `references/` 檔案，請它完成上述任務。只提供 GitHub 網址不代表 AI 一定能存取私有 Repository。

### 方式 B：安裝至支援 Agent Skills 的環境

保留整個資料夾及相對路徑，將 Repository clone 或複製到使用環境的 Skill 目錄。以下為常見位置：

| Agent | 專案層級（限指定專案） | 使用者層級（跨專案） |
| --- | --- | --- |
| Claude Code（含 VS Code 使用情境） | `.claude/skills/yc-kao-work-perspective/` | `~/.claude/skills/yc-kao-work-perspective/` |
| Codex | `.agents/skills/yc-kao-work-perspective/` | `~/.agents/skills/yc-kao-work-perspective/` |
| Hermes Agent | 依版本、Profile 及 Skill 設定 | `~/.hermes/skills/yc-kao-work-perspective/`（預設位置） |

例如，在 Windows PowerShell 的既有專案根目錄安裝到 Claude Code：

```powershell
New-Item -ItemType Directory -Force .claude\skills | Out-Null
git clone https://github.com/YCkao5888/yc-kao-work-perspective.git .claude/skills/yc-kao-work-perspective
```

安裝後建立新的 Agent 對話並確認 Skill 能被辨識，再明確指定：

```text
請使用 yc-kao-work-perspective Skill 評估本專案，
先讀取既有程式碼，找出真正的缺口並提供下一步建議。
```

- 只需要在指定專案使用時，優先選擇專案層級。
- 私有 Repository 需由使用者自行配置 Git 存取權限，勿在 Prompt、Skill 或 README 中寫入 Token。
- 實際目錄、呼叫方法及自動觸發機制，請以安裝時的 Agent 版本及配置為準。本 Skill 尚未逐一完成各平台整合測試。
- 安裝 Skill 不會授予 Agent 額外工具權限，也不表示 Agent 可以自行執行不可逆操作或發布內容。

參考文件：[Claude Code Skills](https://code.claude.com/docs/en/skills)、[OpenAI CLI Skill 安裝位置（Codex/Claude Code）](https://developers.openai.com/api/reference/cli)、[Hermes Agent Skills System](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/skills.md)。

### 使用範例

**範例 1：改善既有 RD Resource Platform**

```text
請使用 yc-kao-work-perspective Skill。
目前 RD Leader 填寫資源資料仍較耗時。
請先查看既有程式碼及資料流程，確認已支援的功能，
再提出真正能減少填寫負擔的改善，列出優先序及驗證方式。
```

**範例 2：AI 技術可行性與 PoC**

```text
請使用 yc-kao-work-perspective Skill。
目前有一個新的邊緣 AI 需求，人力有限，現場資料尚未取得。
請先評估是否值得做 PoC，列出最小驗證範圍、必要前置條件、
暫不開發項目及繼續／調整／停止的判定依據。
```

**範例 3：準備與業務確認的簡報**

```text
請使用 yc-kao-work-perspective Skill。
本次簡報只需讓業務確認近期可交付內容，不是給 RD 的詳細規格。
請產出一頁簡報的大綱，區分已確認、待確認及外部依賴。
```

## 4. 如何持續維護

本 Skill 應隨真實工作經驗更新，但不應將每一次單獨的工作需求或修正都當成永久規則。一般專案內部的具體需求應留在該專案；可跨任務重用的工作原則，才適合沉澱至本專案。

### 維護流程

```mermaid
flowchart TD
    A[新工作經驗或 AI 產出問題] --> B[整理情境、原始要求及實際決策]
    B --> C{是否具跨情境重用價值？}
    C -->|否| D[留在原專案或個別任務]
    C -->|有或待確認| E[補充案例與調研依據]
    E --> F{是否支持或修正既有方法？}
    F -->|僅個別案例| G[更新參考資料，不改核心]
    F -->|需要調整| H[最小幅度修改核心規則]
    G --> I[測試相關任務與邊界]
    H --> I
    I --> J{驗證與維護者審查}
    J -->|通過| K[更新紀錄、版本並發布]
    J -->|未通過| L[修正或回復]
    L --> I
```

### 哪個檔案需要修改？

| 新增或問題類型 | 優先修改 | 原則 |
| --- | --- | --- |
| 新的專案決策、成功／失敗經驗 | `references/casebook.md` | 保留情境、決策、結果和可類比條件 |
| 新證據、反例、未確定或互相矛盾的資訊 | `references/research.md` | 標示來源、觀察與推論，不直接固化為規則 |
| 一致且長期的溝通偏好 | `references/voice.md` | 依實際表述更新，不單純模仿語氣 |
| 跨案件出現的共通決策方法或明確修正 | `SKILL.md` | 先查既有規則，僅改必要部分，避免重複與矛盾 |
| 新測試結果、缺陷與修正 | `FIDELITY.md` | 保留通過、失敗及限制，不只保留好結果 |
| 安裝方式或檔案結構改變 | `README.md` | 與實際版本、路徑和使用說明同步 |

新增案例建議使用下列欄位：

```markdown
## Cxx — 案例名稱

- 日期／情境：
- 當時的需求與限制：
- 可選方案：
- 實際決策與理由：
- 觀察到的結果（未知請直接標示）：
- 可轉移的工作方法：
- 失效條件／反例：
- 證據及來源：
- 信心程度：
```

### 給 AI Agent 的維護 Prompt

當發現 AI 有不符合預期的產出，或有新的工作經驗，可以直接使用以下 Prompt：

```text
請擔任 yc-kao-work-perspective Repository 的 Skill 維護助手。

本次新增經驗或需要修正的問題：
[填寫情境、原始要求、Agent 產出、實際決策或期望結果]

請依序處理：
1. 閱讀目前的 SKILL.md、相關 references/ 與 FIDELITY.md，
   確認是否已有對應規則及案例。
2. 區分已確認的事實、我的明確回饋、你的推論與待確認事項。
3. 判斷本次資訊是一次性專案條件、一般案例，
   還是有跨任務重用價值的工作方法修正。
4. 先提出應修改的檔案、原因及預期影響；
   如果既有方法已涵蓋本次需求，不必新增核心規則。
5. 僅對有明確依據的部分提出最小修改，
   保留原有案例、反例、來源與版本資訊；
   不把尚未驗證的結果描述成事實。
6. 設計至少一個不同情境的測試題及必要的邊界題，
   若可以則執行有／無 Skill 的對照測試。
   如未實際測試，明確標示「未驗證」。
7. 提供修改摘要、測試結果、待確認事項及 Git diff，
   由我確認後再合併或發布。
8. 不得自行修改無關項目、上傳公司機密或私人資料，
   不得未經授權 commit、push 或變更存取權限。

以繁體中文給出精簡、可執行的結果。
```

## 5. 驗證與品質控管

目前版本已完成 Markdown/YAML 基本檔案結構檢查及初步對照測試。初稿（v0.1-rc）的測試包含四個情境：

| 測試條件 | 分數 |
| --- | ---: |
| 一般 Agent | 11 / 16 |
| 載入 YC Work Perspective 初稿的 Agent | 13 / 16 |

測試顯示初稿在部分決策情境有改善，但並非所有題目都更好。交付的 v0.1 已依初稿反例修正範圍控制及承諾邊界，尚未使用新題完成獨立重測。上述分數只代表該次小規模測試，不是準確率、成效改善百分比或全面的保真度證明。

後續驗證建議：

1. 選取未被納入 Skill 的真實工作情境，先記錄本人預期的決策與評分準則。
2. 使用同一模型與相同問題，比較有／無 Skill 的輸出；必要時重複多次。
3. 評審不知道答案是否載入 Skill；檢查需求貼合、真實性、範圍、實務可行性及能力邊界。
4. 記錄日期、Skill 版本、模型、測試條件、結果及失敗案例，更新 `FIDELITY.md`。
5. 以本人回饋和實際工作結果為主要依據，而非單純追求 AI 評分。

詳細結果與限制請參考 [FIDELITY.md](FIDELITY.md)。

## 6. Git 版本管控

建議維持一份主 Repository 作為來源，其他 Agent 使用的副本定期同步。除非已取得權限及審查確認，Agent 不應直接發布變更。

### 貢獻及審查

```bash
# 先確認目前版本、遠端與是否有未完成修改
git status
git remote -v
git pull --ff-only

# 為本次維護建立分支
git switch -c skill/update-scope-control

# 修改後檢查差異
git diff
git status
```

確認變更、測試與資料授權無虞後，才選擇性加入修改的檔案並提交。範例（本次若僅修改核心規則及測試紀錄）：

```bash
git add SKILL.md FIDELITY.md
git commit -m "skill: refine scope control and record validation"
git push -u origin skill/update-scope-control
```

可依 Repository 的維護方式建立 Pull Request，由維護者審查及合併。

### 更新使用中的副本

在已安裝的 Skill 資料夾中：

```bash
git status
git pull --ff-only
```

如果有未提交的本機修改，請先確認保留方式，再合併新的版本；不要強制覆蓋。同步後於新的 Agent 對話確認該 Skill 能被載入並符合最新規則。

### 版本建議

- `v0.x`：初期探索、實際使用與校正。
- `v1.0.0`：當核心方法經本人確認並完成足夠測試，可建立第一個穩定版本。
- 後續可採語意版本管理：patch 修正不改變主要行為的小問題；minor 增加相容的新能力；major 代表核心行為或結構有重大不相容變化。

發布新版本時同步更新核心版本標示、README 與測試紀錄；若使用 Git tag，應在實際審查、合併後建立，不將 Roadmap 規劃寫成已發布的版本。

## 7. 使用限制與資料保護

- 本專案萃取的是過去可觀察到的工作方法，並不代表 YC Kao 的全部人格、私人資訊或對新問題的真實立場。
- Skill 建立在有限素材上，可能隨角色、組織、技術及工作環境發生變化。當前明確需求及最新證據優先於歷史偏好。
- Skill 不會自行學習、修改模型權重或自動更新；新的經驗需經過整理、審查及驗證後再更新文件。
- 不得因載入此 Skill 而代替本人批准採購、作出商業承諾、變更正式系統或宣稱未驗證的成果。
- 案例、歷史對話及調研資料可能涉及公司、客戶或個人資訊。若需公開或共享，應先確認授權、匿名化及 Repository 可見性；未確認則維持私有。
- 使用及再散布須依本 Repository 實際授權條款；本 README 不另行宣告開源授權。

## 8. 方法論與致謝

本專案受到 [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill) 啟發，採用經驗蒐集、決策方法萃取、案例化、Skill 生成及對照驗證的概念，依個人工作情境獨立建立。它不是 Nuwa 官方產物，也未直接執行 Nuwa 的完整原版蒸餾流程。

相關標準：[Agent Skills](https://agentskills.io/)。
