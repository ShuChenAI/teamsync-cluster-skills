# TeamSync cluster skills

[English](README.md)

操作 [TeamSync 地端 kit](https://teamsync-cluster-docs.pages.dev) 的 AI 代理技能。技能 `teamsync-cluster` 讓 AI 助理（Claude Code、Codex，或任何讀取技能資料夾或 `AGENTS.md` 的代理）用 kit 自己的產品指令，安裝、升級、接管、診斷、備份與還原 TeamSync 站點，並處理站點的網路設定。它把每個工作交給負責該項目的指令群，先預覽、變更前先詢問，完成後再驗證，不取代各份指南：同樣的頁面（可用英文與繁體中文搜尋）在 https://teamsync-cluster-docs.pages.dev。

kit 內附的版本與您的 kit 版本一致；本儲存庫追蹤最新發行版。

授權條款：MIT，全文見 [LICENSE](LICENSE)。

## 安裝

### Claude Code（外掛市集）

在 Claude Code 對話中：

```text
/plugin marketplace add ShuChenAI/teamsync-cluster-skills
/plugin install teamsync-cluster@teamsync-skills
```

或在終端機：

```bash
claude plugin marketplace add ShuChenAI/teamsync-cluster-skills
claude plugin install teamsync-cluster@teamsync-skills
```

之後請 Claude 安裝、升級或診斷 TeamSync kit 時，它會載入這個技能。日後更新：`claude plugin marketplace update teamsync-skills`。

### Codex、其他代理與手動複製

複製本儲存庫，再把技能資料夾（`SKILL.md` 與 `references/`）放進您的代理讀取技能的資料夾，例如 Claude Code 的 `~/.claude/skills/`，或共用該資料夾之代理的 `~/.agents/skills/`；實際路徑請查閱該代理的文件。

```bash
git clone https://github.com/ShuChenAI/teamsync-cluster-skills.git
cp -R teamsync-cluster-skills/skills/teamsync-cluster ~/.agents/skills/
```

讀取 `AGENTS.md` 的代理也可以直接在複製下來的資料夾中開啟：[AGENTS.md](AGENTS.md) 會指向 `skills/teamsync-cluster/SKILL.md`。

## 本儲存庫的內容

| 路徑 | 內容 |
|---|---|
| `.claude-plugin/marketplace.json`、`plugins/teamsync-cluster/` | Claude Code 外掛市集與其唯一的外掛 |
| `skills/teamsync-cluster/` | 同一個技能，直接複製的資料夾 |
| `AGENTS.md` | 給讀取 `AGENTS.md` 的代理的指引 |
| `LICENSE` | MIT 授權條款 |

本儲存庫在每次 kit 發行時由 kit 文件自動產生，不手動編輯。離開技能資料夾的連結會指向公開文件網站的頁面。每個 kit 也在 `system/skills/teamsync-cluster/` 附帶這個技能，連同該版本的指南與指令參考；兩者不同時，以 kit 內附的為準。

## 技能不會做的事

它不把秘密放進指令、紀錄或對話，不手動修改站點的設定或狀態，不刪除資料卷或備份，變更前先預覽，並在還原、升級、上班時間重啟或任何會中斷使用者的變更之前停下來詢問。核准、授權金鑰與推播中繼金鑰一律由人提供。
