# agent-team-game

一個可重複使用的**遊戲開發**多代理人團隊**專案模板**。以成熟產品公司的完整分工為標準**對照復刻**一個開發團隊：從功能規格書、UI design guideline 到實作、測試、審查，每個環節都有專責角色與對應文件。本專案同時支援 **Claude Code** 與 **Antigravity (`agy`) / 通用 Agent**（基於 `AGENTS.md` 標準）。

---

## 團隊結構

以成熟產品公司的團隊為對照，映射到遊戲開發角色：

| 產品公司標準角色 | 本團隊角色 | 產出 |
|----------------|-----------|------|
| Product Manager（功能規格書） | **game-designer** | `docs/gdd/GDD.md`、`docs/specs/` 功能規格書 |
| UX/UI Designer（web design guideline） | **ui-designer** | `docs/design/ui-design-guideline.md`、wireframe |
| Software Architect | **architect** | 模組切分、介面定義、技術選型、效能預算 |
| Backend Engineer | **gameplay** | 核心玩法邏輯、遊戲系統、存檔、伺服器端邏輯 |
| Frontend Engineer | **client** | 渲染、UI/HUD、輸入、動畫、音效整合 |
| QA Engineer | **tester** | 把驗收條件轉成可執行測試，覆蓋紅線與邊界 |
| Senior Reviewer | **reviewer** | 最終把關：紅線、效能、一致性，直接修正 |

```
AI（Tech Lead / 協調者）
│
├── game-designer ← 玩法/系統/數值設計的第一站；玩法爭議的仲裁者
├── ui-designer   ← 維護 UI 設計規範與 wireframe，規範不足先補規範
├── architect     ← 新系統/重構時啟動；技術邊界爭議的仲裁者
├── gameplay      ← 實作與渲染無關的核心玩法邏輯，可被直接測試
├── client        ← 實作畫面與輸入，狀態一律來自 gameplay API
├── tester        ← 撰寫並實際執行測試，逐條驗證規格書驗收條件
└── reviewer      ← 直接修改問題並重跑測試，留下修改紀錄
```

在 Claude Code 中使用 `.claude/agents/` 定義角色；在 Antigravity (`agy`) / 通用 Agent 中使用 `.agents/skills/` 定義角色。

## 派工規則

| 任務類型 | 委派順序 |
|---------|---------|
| 新玩法 / 新系統 / 重構 | game-designer → ui-designer（涉及介面）→ architect → gameplay（+ client）→ tester → reviewer |
| Bug fix | gameplay 或 client → tester → reviewer |
| 純畫面 / UI 改動 | ui-designer（需調整規範時）→ client → reviewer |
| 數值 / 平衡調整 | game-designer → gameplay → tester → reviewer |
| 安全 / 效能 / 作弊疑慮 | reviewer（直接） |

順序不是單向的：tester 測試失敗時，Tech Lead 會把完整失敗輸出帶回 gameplay/client 修正，循環直到全數通過才進 reviewer；tester 發現規格缺漏時回流 game-designer 補規格；reviewer 修改程式碼後也必須重跑測試確認綠燈才結案。

## 文件驅動

規格與規範是團隊的單一事實來源（single source of truth）：

- **`docs/gdd/GDD.md`** — 遊戲設計總綱：核心循環、系統總覽、全局紅線（game-designer 維護）
- **`docs/specs/`** — 功能規格書，一功能一檔，含數值公式與驗收條件（game-designer 撰寫，模板：`_template.md`）
- **`docs/design/ui-design-guideline.md`** — UI 設計規範：色彩、字級、元件、HUD 佈局、三態定義（ui-designer 維護）

工程角色不猜規格：規格模糊就回流補規格；規範不足就先補規範，不做一次性特例。

## 協作機制

- **跨角色協商**：角色遇到職責邊界模糊時回報「立場 + 理由」，Tech Lead 居中傳話（最多 2 回合），
  無共識時依類型仲裁——玩法/產品方向由 game-designer、技術歸屬由 architect、其餘由 Tech Lead，
  結果記入 `.claude/logs/decisions.md`，之後同類爭議直接沿用前例。
- **Tech Lead 先行調整**：typo 級的小修改 Tech Lead 可先動手，標記待確認，
  由負責角色在下次委派時確認並補 log，每筆都記入 `decisions.md`。
- **共享記憶**：`.claude/logs/` 是團隊的共享記憶——7 個角色各有一份執行紀錄，
  `decisions.md` 存跨角色共識；委派時附摘要、爭議時查前例，都以此為依據。

---

## 安裝

本 repo 定位是**模板**：以它為起點開新遊戲專案，角色開箱即用。

推薦做法——把 repo 設為 GitHub template repository 後：

```bash
gh repo create my-game --template Bright0505/agent-team-game --private --clone
cd my-game
# 角色已就緒，直接跟 Claude 描述任務即可
```

或手動：

```bash
git clone git@github.com:Bright0505/agent-team-game.git my-game
cd my-game
rm -rf .git && git init            # 清掉模板歷史，開全新專案
git remote add origin <你的新 repo>
```

* **對於 Claude Code**：專案根目錄的 `CLAUDE.md` 及 `.claude/agents/` 設定會自動被載入。
* **對於 Antigravity (`agy`) / 通用 Agent**：專案根目錄的 `AGENTS.md` 規格，以及 `.agents/rules/` 與 `.agents/skills/` 設定會被自動發現。

`CLAUDE.md` 與 `AGENTS.md` 的上半部為協調規則，下半部留白供填入專案專屬規則（遊戲類型、引擎/框架、目標平台、幀率目標等）。

同時，我們保留了 `.claude/settings.json` 的權限白名單以避免 Claude Code 頻繁提示。兩套工具的執行紀錄與決策歷程**均會統一寫入 `.claude/logs/`**，實現完美的團隊共享記憶。

---

## 使用方式

直接向 AI（Tech Lead）描述您的任務，它會自主依序委派角色：

> 「幫我設計並實作每日簽到獎勵系統」

Tech Lead 判斷這是新系統，會依序委派 game-designer（規格書 + 驗收條件）→ ui-designer（簽到介面 wireframe）→ architect（模組與介面）→ gameplay（獎勵邏輯）→ client（介面實作）→ tester（驗收測試）→ reviewer（把關），每個角色完成後會把紀錄附加至 `.claude/logs/{role}.md`。

---

## 檔案結構

```
agent-team-game/
├── CLAUDE.md              ← Claude Code 協調與專案規則
├── AGENTS.md              ← Tool-agnostic/Antigravity 協調與專案規則
├── README.md
├── .gitignore
├── docs/
│   ├── gdd/
│   │   └── GDD.md         ← 遊戲設計總綱（game-designer 維護）
│   ├── specs/
│   │   └── _template.md   ← 功能規格書模板（一功能一檔）
│   └── design/
│       └── ui-design-guideline.md  ← UI 設計規範（ui-designer 維護）
├── .agents/               ← Antigravity / 通用 Agent 設定
│   ├── rules/             ← 常駐規則（tech-lead.md）
│   └── skills/            ← 7 個角色 Skill 定義（含 SKILL.md）
└── .claude/               ← Claude Code 設定及團隊日誌
    ├── settings.json      ← 泛用權限白名單
    ├── agents/            ← 7 個 subagent 定義
    │   ├── game-designer.md
    │   ├── ui-designer.md
    │   ├── architect.md
    │   ├── gameplay.md
    │   ├── client.md
    │   ├── tester.md
    │   └── reviewer.md
    └── logs/              ← 團隊共享記憶（各角色紀錄 + 跨角色共識，Claude Code 與 agy 共用）
        ├── game-designer.md
        ├── ui-designer.md
        ├── architect.md
        ├── gameplay.md
        ├── client.md
        ├── tester.md
        ├── reviewer.md
        └── decisions.md   ← 邊界仲裁、先行調整、重大取捨
```
