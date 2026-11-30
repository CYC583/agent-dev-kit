# 全域工作守則（~/.codex/AGENTS.md）— 行動 App / 資源互助平台

## 通用
- 一律用繁體中文回覆與撰寫文件；程式碼註解可英文。
- 開始任務前先列計畫（使用 superpowers 的 brainstorming / writing-plans 技能），小步提交，每步跑測試。
- 不得寫死任何金鑰；只讀環境變數，`.env*` 必須在 `.gitignore`，提交前跑 `gitleaks git -v`。
- 查 API 用法時先用 MCP：`context7`（第三方套件）、`openaiDeveloperDocs`（OpenAI）、`expo`（Expo/EAS）、`supabase`（DB/Auth）。
- 新增正式相依套件前先說明理由與授權（僅允許 MIT/Apache-2.0/BSD/ISC/MPL；GPL/AGPL/SSPL/BSL 需先詢問）。

## 預設技術堆疊
- App：Expo（React Native + TypeScript）、Expo Router、NativeWind 或 Tamagui、TanStack Query、Zustand、react-hook-form + zod。
- 後端：Supabase（Postgres + RLS + Auth + Storage + Realtime + Edge Functions），PostGIS 做附近物資/需求搜尋。
- Web 管理後台：Next.js + shadcn/ui + Tailwind。
- 測試：Jest + React Native Testing Library、Maestro（E2E）、Playwright（Web）、k6（壓測）。

## 10 大階段工作流程
1. 產品策略：用 pm-skills 產出 Persona、競品分析、PRD、MVP 範圍、變現假設（RevenueCat/AdMob），存到 `docs/product/`。
2. UI/UX：先寫 IA 與 User Flow（Mermaid），再用 Figma MCP 或 ui-ux-pro-max 產生設計系統；必須支援深色模式、動態字級、VoiceOver/TalkBack 標籤、對比度 ≥ 4.5:1。
3. 跨平台與原生：優先 Expo SDK 模組（expo-camera、expo-location、expo-notifications、expo-local-authentication、expo-file-system、expo-background-task、expo-linking）；需要 BLE/NFC 時用 react-native-ble-plx / react-native-nfc-manager 搭配 dev build；離線優先用 PowerSync 或 WatermelonDB。
4. DevOps/CI：GitHub Actions + expo-github-action + EAS Build；環境分 development / preview / production，以 EAS 環境變數與 `.env.example` 管理。
5. QA：每個功能附單元測試；關鍵流程寫 Maestro flow，並用 mobile MCP 在模擬器實跑截圖驗證；PR 前全部綠燈。
6. 上架：EAS Submit 或 fastlane（match 管憑證）；送審前依 Apple App Review Guidelines 與 Google Play 政策逐條自檢，並用 aso-skills 產生商店文案。
7. 觀測：Sentry（錯誤/效能/ANR）+ PostHog（事件、漏斗、Feature Flags）；新增事件要同步更新 `docs/analytics-events.md`。
8. 第三方整合：金流用 Stripe / RevenueCat / 台灣金流（paid-tw skills）；登入用 Supabase Auth + Sign in with Apple / Google / LINE；收據驗證一律在伺服器端。
9. 法律與隱私：維護 `docs/privacy/`（隱私權政策、服務條款、個資法告知、Apple 隱私標籤、Google Data Safety），每次加 SDK 時更新；用 license-checker / ScanCode 產生授權清單。
10. 上線後營運：Conventional Commits + release-please；Expo Updates（OTA）+ 強制更新檢查；Feature Flags（PostHog 或 Unleash/Flagsmith）；expo-store-review 引導評分。

## 資安底線（每個 PR）
- 依 OWASP MASVS / ASVS 檢查；Supabase 每張表都要開 RLS 並寫政策測試。
- 執行：`semgrep scan --config auto`、`trivy fs .`、`osv-scanner -r .`、`gitleaks git -v`；高風險問題必須修完才能合併。
- 敏感資料存 expo-secure-store，不得存 AsyncStorage。
