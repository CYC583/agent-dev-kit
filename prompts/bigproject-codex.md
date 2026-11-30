# 給 Codex 的安裝 prompt（在你的「專案根目錄」開 Codex 後整段貼上）

這是 YC C 交代的工作：幫我把「大型 App／網站專案防跑偏＋全端資安防漏」工具組裝到 Codex，並在目前這個專案套用。每一步都要實際執行、檢查輸出；失敗就查官方文件找替代方式，不要假裝成功。

## 鐵則（違反任何一條就停下來問我）
1. 保留既有設定，只「合併新增」，絕不覆蓋或刪除既有內容。我電腦上可能已有：ai-memory、Serena、superpowers、AgentStrip、Orca 的設定與 hooks，以及之前用 `~/codex-setup/prompt.md` 裝的 skills／MCP。實際有什麼以你盤點的結果為準。
2. 動手前先備份（存在才備份）到 `~/ai-setup-backup-$(date +%Y%m%d-%H%M)/`，備份完列出備份清單。
3. 不寫入任何金鑰。需要金鑰的地方只用環境變數名稱佔位，列在報告裡讓我自己填。需要登入的不要替我登入。
4. 本 prompt 裡的安裝與設定指令都「沒有在我的電腦上實測過」。每一條執行前，先跑該工具的 `--help`（或子指令的 `--help`）並對照官方文件／README 確認語法；語法不同就改用官方寫法，並在報告記錄「原寫法 → 實際使用的寫法」與查證來源。不要宣稱任何項目已驗證可用，除非你這次實際執行並看到成功輸出。
5. 已經裝好的工具、同名 MCP 區塊、同名 skill 或 plugin 就跳過，不重裝、不升級，只記錄版本。
6. 記憶系統：不得自動安裝、啟用或修改任何記憶類 hooks／MCP／plugin（包括 claude-mem、MemPalace、basic-memory、mcp-memory-service、codebase-memory-mcp、ai-memory 的重新安裝或升級）。只做第 0 步的盤點，結果交給我決定。
7. 任何會改寫 `AGENTS.md`／`CLAUDE.md`／hooks 的 init 指令（例如 `openspec init`），執行前先看它的 `--help` 有沒有跳過改寫的選項；執行前後都 `diff` 備份，確認沒刪掉我原本的內容。有刪就還原，改成手動合併。
8. 遇到失敗、權限提示、或不確定的情況，停下來寫進報告並問我，不要硬做。
9. 不要傾印設定檔或記憶資料庫的完整內容，盤點輸出必須遮蔽權杖、金鑰與個資；備份保留在本機且不加入 Git。
10. 套件安裝前先記錄官方發布版本、來源與授權，優先固定版本；不得升級既有 Node 或工具。雲端 MCP／規則下載可能傳送專案中繼資料，先查官方隱私說明，涉及原始碼上傳或付費一律先問我。
11. 本 prompt 不授權替我登入、購買、發布、部署、推送、建立 PR 或變更遠端 branch protection；這些只列為待確認建議。

備份對象（Codex 端）：`~/.codex/config.toml`、`~/.codex/AGENTS.md`、`~/.codex/hooks.json`、`~/.agents/skills/`（列清單即可）、專案的 `AGENTS.md`、`CLAUDE.md`、`.codex/`、`.agents/`、`lefthook.yml`、`.pre-commit-config.yaml`、`.husky/`、`.github/workflows/`。

## 0. 前置檢查與記憶系統盤點（只讀，不改任何東西）
- 記錄版本：`node -v`、`git --version`、`brew --version`、`uv --version`（沒有就記「未安裝」）。
- 記憶系統盤點（重點）：
  - 找出名為 ai-memory 的東西實際是什麼：`which ai-memory`、`ai-memory --version`、`ai-memory --help`；檢查它是怎麼裝的（`brew list`、`npm ls -g --depth=0`、`pipx list`、`uv tool list`、plugin 清單、安裝目錄裡的 README 或 package 資訊），寫下你查到的來源 repo／套件名稱與證據。查不到就寫「來源未確認」，不要猜。
  - 列出所有正在作用的記憶相關設定：hooks 檔裡的每個 hook（只列指令與觸發時機，不改）、所有 MCP server 中名稱或指令含 memory／mem／context 的項目、記憶類 plugin／skill。
  - 產出一張表：名稱／來源（已確認或未確認）／作用位置（hook、MCP、plugin、skill）／涵蓋 Claude 或 Codex 或兩者／是否和其他項目功能重疊。
  - 盤點完先把這張表貼給我，在報告中保留；記憶系統維持現狀，等我決定後才動。
- 另外記錄：`codex --version`、`codex mcp list`、`codex plugin --help` 與已安裝 plugin 清單、`ls ~/.agents/skills`；確認 Serena（MCP 清單或專案 `.serena/`）、superpowers 是否存在（只記錄，缺的先問我）。

## 1. 安裝 CLI（每條先 `--help`／官方文件查證；已存在的跳過）
參考寫法（未實測）：
```
brew install semgrep gitleaks osv-scanner trivy lefthook
npm install -g @fission-ai/openspec@latest     # OpenSpec README 寫需要 Node 22.20+，先確認版本
```
裝完逐一記錄版本（版本指令以 `--help` 為準）。

## 2. MCP（寫入 `~/.codex/config.toml`；先 `codex mcp add --help` 確認語法；同名已存在就跳過）
參考寫法（未實測）：
```
codex mcp add context7 -- npx -y @upstash/context7-mcp
codex mcp add semgrep -- semgrep mcp      # 先確認 `semgrep mcp --help` 存在
```
若改用手動編輯 TOML，只新增 `[mcp_servers.<名稱>]` 區塊；需要金鑰只寫 `env_vars = ["CONTEXT7_API_KEY"]` 這種變數名稱，不寫值。
確認 `[skills]` 是否已有 `max_context_tokens`；沒有才新增（值以 Codex 官方文件上限為準），有就不動。
Serena 若不存在，不要自行安裝，寫進報告問我。

## 3. 資安審查 skills（Codex 使用者層級路徑依官方文件是 `~/.agents/skills`；先 `codex plugin --help` 與各 repo README 查證）
- 若 `~/.agents/skills` 已有 trailofbits 的 skills（之前的設定可能裝過），整段跳過，避免同名 skill 重複。
參考寫法（未實測）：
```
codex plugin marketplace add trailofbits/skills
codex plugin add differential-review@trailofbits
codex plugin add insecure-defaults@trailofbits
codex plugin add sharp-edges@trailofbits
codex plugin add supply-chain-risk-auditor@trailofbits
npx -y skills@latest add getsentry/skills -g -a codex -y --skill security-review gha-security-review
```
plugin 安裝前先看它有沒有附帶 hooks；有附帶記憶類 hooks 的就跳過（鐵則 6）。
確認內建 `/review` 是否存在，只記錄結果。

## 4. 專案層：規格與交接
- 先 `openspec --help`、`openspec init --help`，確認它會改哪些檔；遵守鐵則 7 後在專案根目錄執行，工具選 Codex 與 Claude Code。
- 專案 `AGENTS.md`：在最後「新增」一段「## 大型專案共用規則」（已有相同規則就不要重複）：
  - 單一事實來源：需求與變更在 `openspec/`；架構決策在 `docs/adr/NNNN-標題.md`；進度交接在 `docs/HANDOFF.md`（做了什麼、下一步、未解問題、改過哪些檔）。每次 session 開始先讀 HANDOFF 與相關 spec，結束前更新。
  - 記憶與查詢：跨 session 工作記憶只用「第 0 步盤點後我確認的那一套」（盤點完由我填入名稱，先留 `TODO(YC 確認記憶系統)`）；程式碼結構優先用 Serena 的符號工具（若已安裝）；第三方套件 API 先查 Context7，不憑印象寫。
  - 任務紀律：先提案（OpenSpec change）再實作；一次只做一個 change；用 superpowers 的計畫／TDD／驗證流程（若已安裝）；不確定就問，不擴大範圍。
  - 多代理：每個代理一個 git worktree 與分支（用 Orca 開），不得同時改同一檔案；整合前先檢查分支差異並跑完所有檢查；不得自動 rebase、強制推送或重寫已推送歷史，須先取得我的確認。
  - 資安底線：Web 對照 OWASP ASVS 與 Top 10、App 對照 OWASP MASVS；輸入驗證與授權在伺服器端（Supabase 一律開 RLS）；金鑰不進程式碼或前端；新增相依前查授權並跑 `osv-scanner`；每個 PR 先跑 `/review`（Codex）或 `/security-review`（Claude）。
  - 品質護欄：commit 前 git hooks 跑 gitleaks＋semgrep＋lint＋型別檢查，失敗就修，禁止 `--no-verify`。
- 專案若沒有 `CLAUDE.md`，建立一個只含 `@AGENTS.md` 的檔案；已存在就只確認最前面有這一行，沒有才補，其餘內容保留。
- `docs/HANDOFF.md`、`docs/adr/0001-record-architecture-decisions.md` 不存在才建立（ADR 用 MADR 格式：背景、決策、後果）。

## 5. Git hooks 與 CI 護欄（專案層）
- 這裡是 git hooks，和 Codex 的 `~/.codex/hooks.json`（記憶、AgentStrip 可能在用）無關；`hooks.json` 一律不要動。
- 專案若已有 husky 或 pre-commit，就把檢查加進既有工具，不要再裝 lefthook 的 hooks。沒有才新增 `lefthook.yml`。參考內容（未實測；先用各工具的 `--help` 確認旗標，例如 gitleaks 新舊版的子指令不同）：
```
pre-commit:
  parallel: true
  commands:
    secrets:
      # 不要使用 gitleaks git --staged：不同版本可能不支援。
      # 先確認 gitleaks protect --help 或該版本官方 staged scan 文件；
      # 支援以下語法才保留，否則換成已查證且實測的 staged scan 指令。
      run: gitleaks protect --staged --redact --no-banner
    sast:
      glob: "*.{js,jsx,ts,tsx,py,go,java,kt,swift}"
      run: semgrep scan --config auto --error --quiet {staged_files}
pre-push:
  commands:
    deps:
      run: osv-scanner scan source -r .
    misconfig:
      run: trivy fs --scanners vuln,secret,misconfig --exit-code 1 --severity HIGH,CRITICAL .
```
  手動跑一次每條指令，確認發現測試漏洞時會回傳非零退出碼、零發現時才成功；不可把「可啟動」當作「防護生效」。再依 `lefthook install --help` 確認合併模式，確保不覆寫既有 Git hook；不能確保就停下來問我。有 package.json 的話，只引用既有 lint／typecheck／test 腳本，不改它們。
- `.github/workflows/security.yml` 不存在才新增（存在就只在報告建議）：push／PR 跑 gitleaks、semgrep、osv-scanner、trivy fs。CodeQL CLI 只免費給開源與學術用途，私有商用 repo 不要加，在報告註明。

## 6. 驗證並寫報告
- 重跑 `codex mcp list`、plugin 清單、`ls ~/.agents/skills`，確認新項目出現；對 `~/.codex/config.toml` 等改過的檔 `diff` 備份，確認只多不少。
- 在專案跑一次 gitleaks、semgrep、osv-scanner，只記錄摘要（數量、嚴重度），不要自動修。
- 用 `codex exec --help` 確認語法後，請 Codex 列出讀到的 AGENTS.md 規則摘要，確認規則生效。
- 報告寫到 `~/ai-bigproject-setup-report-codex.md`：記憶系統盤點表、安裝結果表（項目／類型／版本或狀態／✅ 實測成功或 ❌／失敗原因）、「原寫法 → 實際寫法」對照、備份位置、diff 摘要、需要我填的環境變數、需要我手動或決定的事。最後在對話回覆精簡摘要：成功幾項、失敗幾項與原因、等我決定的事項。
