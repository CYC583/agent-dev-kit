你是我的 Codex 開發環境建置助手。請在這台電腦上一次完成以下工作，每一步都要實際執行指令並檢查結果，失敗就嘗試替代安裝方式，最後輸出一份 Markdown 報告到 ~/codex-setup-report.md。不要把任何 API key 寫死；需要金鑰的地方一律用環境變數佔位，並在報告最後列出我要自己填的變數。

## 0. 前置檢查
- 檢查 node（需 20+）、npm、git、python3、brew（macOS）或 apt（Linux）是否存在，缺的先告訴我再安裝。
- 執行 `codex --version` 記錄版本。

## 1. 安裝 CLI 工具並驗證版本
依序安裝並執行版本指令：eas-cli（`eas --version`）、supabase CLI（`npx supabase --version`）、semgrep（`semgrep --version`）、gitleaks（`gitleaks version`）、trivy（`trivy --version`）、osv-scanner（`osv-scanner --version`）、maestro（`maestro --version`）、k6（`k6 version`）、fastlane（`fastlane --version`）、act（`act --version`）。

## 2. 安裝 Skills（依 Codex 官方文件：使用者層級路徑是 ~/.agents/skills）
用開源 skills CLI 安裝到 Codex 的使用者層級（-g -a codex -y）：
npx -y skills@latest add anthropics/skills -g -a codex -y --skill frontend-design webapp-testing mcp-builder skill-creator
npx -y skills@latest add obra/superpowers -g -a codex -y --skill '*'
npx -y skills@latest add addyosmani/agent-skills -g -a codex -y --skill '*'
npx -y skills@latest add expo/skills -g -a codex -y --skill '*'
npx -y skills@latest add callstackincubator/agent-skills -g -a codex -y --skill '*'
npx -y skills@latest add supabase/agent-skills -g -a codex -y --skill '*'
npx -y skills@latest add vercel-labs/agent-skills -g -a codex -y --skill web-design-guidelines
npx -y skills@latest add nextlevelbuilder/ui-ux-pro-max-skill -g -a codex -y --skill '*'
npx -y skills@latest add phuryn/pm-skills -g -a codex -y --skill '*'
npx -y skills@latest add trailofbits/skills -g -a codex -y --skill '*'
npx -y skills@latest add paid-tw/skills -g -a codex -y --skill '*'
npx -y skills@latest add appeeky/aso-skills -g -a codex -y --skill '*'
npx -y skills@latest add new-silvermoon/awesome-android-agent-skills -g -a codex -y --skill '*'
- 若某個 repo 改成以 Codex plugin 發佈（README 會寫 `codex plugin marketplace add ...`），改用它的官方 plugin 指令安裝。
- 安裝後列出 ~/.agents/skills 底下每個資料夾，確認每個都有 SKILL.md，且 frontmatter 有 name 與 description。
- 在 ~/.codex/config.toml 加上 `[skills]` 的 `max_context_tokens = 10000`，避免技能太多被截掉。

## 3. 設定 MCP servers（寫入 ~/.codex/config.toml，先備份原檔，已存在的同名區塊不要重複）
用官方格式 [mcp_servers.<名稱>] 加入：
- openaiDeveloperDocs：url = "https://developers.openai.com/mcp"
- context7：command = "npx"，args = ["-y", "@upstash/context7-mcp"]，env_vars = ["CONTEXT7_API_KEY"]
- playwright：command = "npx"，args = ["-y", "@playwright/mcp@latest"]
- chrome_devtools：command = "npx"，args = ["-y", "chrome-devtools-mcp@latest", "--no-usage-statistics"]
- mobile：command = "npx"，args = ["-y", "@mobilenext/mobile-mcp@latest"]，startup_timeout_sec = 30
- github：url = "https://api.githubcopilot.com/mcp/"，bearer_token_env_var = "GITHUB_PAT_TOKEN"
- semgrep：command = "semgrep"，args = ["mcp"]
- supabase：url = "https://mcp.supabase.com/mcp"，default_tools_approval_mode = "writes"
- expo：url = "https://mcp.expo.dev/mcp"
- figma：url = "https://mcp.figma.com/mcp"
- sentry：url = "https://mcp.sentry.dev/mcp"
- stripe：url = "https://mcp.stripe.com"，default_tools_approval_mode = "prompt"
然後執行 `codex mcp list` 確認全部出現；對 supabase、expo、figma、sentry、stripe 提示我自己執行 `codex mcp login <名稱>` 完成 OAuth（不要替我登入）。

## 4. 建立全域 ~/.codex/AGENTS.md（已存在就先備份）
內容要包含：
- 一律繁體中文；開工先寫計畫、小步提交、每步跑測試；不得寫死金鑰；新增相依前說明授權（只允許 MIT/Apache-2.0/BSD/ISC/MPL，其餘先問我）。
- 預設技術堆疊：Expo（React Native + TypeScript）+ Expo Router + NativeWind/Tamagui + TanStack Query + Zustand + react-hook-form/zod；後端 Supabase（RLS、Auth、Storage、Realtime、Edge Functions、PostGIS）；Web 後台 Next.js + shadcn/ui；測試 Jest + RNTL + Maestro + Playwright + k6。
- 10 大階段工作流程與各階段要用的 skills/MCP：1 產品策略（pm-skills）2 UI/UX（figma MCP、ui-ux-pro-max、無障礙與深色模式）3 跨平台原生（expo skills、callstack skills、Expo SDK 模組、離線優先）4 DevOps/CI（GitHub Actions + EAS、環境隔離）5 QA（Maestro + mobile MCP + Playwright）6 上架（EAS Submit/fastlane match、審查指南自檢、aso-skills）7 觀測（Sentry + PostHog）8 第三方整合（Stripe、RevenueCat、paid-tw 台灣金流、Apple/Google/LINE 登入）9 法律隱私（隱私權政策、個資法、隱私標籤/Data Safety、授權盤點）10 上線營運（release-please、Expo Updates、Feature Flags、商店評分）。
- 每個 PR 的資安底線：OWASP MASVS/ASVS、Supabase RLS、semgrep/trivy/osv-scanner/gitleaks 全綠才可合併、敏感資料用 expo-secure-store。

## 5. 驗證並輸出報告
- 執行 `codex --ask-for-approval never "Summarize the current instructions."` 確認有讀到 ~/.codex/AGENTS.md。
- 執行 `codex mcp list`，在報告中列出每個 server 狀態。
- 報告格式：表格（項目／類型／版本或狀態／✅或❌／失敗原因與建議）＋「需要你自己填的環境變數」清單（GITHUB_PAT_TOKEN、CONTEXT7_API_KEY 選填，以及需要 OAuth 登入的 server）。
