# Cursor plugins 繁體中文導讀

這個資料夾是本 repo 的繁體中文翻譯與導讀，給英文不熟的讀者使用。原文仍以各 plugin 資料夾裡的英文檔案為準；指令（例如 `/poteto-mode`）、檔名、程式碼保留英文，因為你在 Cursor 或 Claude Code 裡實際輸入的就是這些字。

## 建議閱讀順序

1. 先讀本頁，了解「plugin 是什麼」和下面的術語表。
2. 讀 [pstack 介紹（中文）](./pstack/README.md)。
3. 照著 [pstack 新手指南（中文，共 10 頁）](./pstack/docs/guide/README.md) 一頁一頁做。

> 小提醒：跟 AI agent 下指令時**可以直接用中文**。例如：
>
> ```text
> /poteto-mode 匯出 CSV 時最後一列會不見。先重現問題，再修好並驗證。
> ```
>
> 斜線開頭的指令名稱（`/poteto-mode`）要照打英文，後面的描述用中文就可以。

## pstack 完整中文版

`zh-TW/pstack/` 是 `pstack/` 的完整繁體中文翻譯，資料夾結構和原版一模一樣，所以原版的 `pstack/X` 就對應到這裡的 `zh-TW/pstack/X`：

| 位置 | 內容 |
|:--|:--|
| [`pstack/README.md`](./pstack/README.md) | pstack 介紹 |
| [`pstack/docs/guide/`](./pstack/docs/guide/README.md) | 新手指南 10 頁 |
| [`pstack/skills/poteto-mode/`](./pstack/skills/poteto-mode/SKILL.md) | 主技能，加上 22 個[劇本](./pstack/skills/poteto-mode/playbooks/) |
| [`pstack/skills/`](./pstack/skills/) | 全部 60 個技能（36 個指令技能 + 24 條原則），含各自的參考檔 |
| [`pstack/agents/`](./pstack/agents/) | `poteto-agent` 和 Comment Sicko 兩個子代理 |
| [`pstack/automations/benny/`](./pstack/automations/benny/README.md) | benny 自動化套件（Slack 問題回報的分類與修正） |
| [`pstack/docs/harness/claude-code.md`](./pstack/docs/harness/claude-code.md) | 在 Claude Code 中使用 pstack 的對照表 |

翻譯原則：

- **只是給人讀的。** AI 執行時讀的仍然是英文原檔，所以這些中文檔案不會改變 pstack 的行為。原版更新時，中文版不會自動同步。
- **專有名詞、指令、檔名、程式碼保留英文。** 例如 `poteto-mode`、`worktree`、`/loop`。第一次出現的術語會在括號中附上中文。
- **程式碼沒有翻譯。** 腳本（`.ts`、`.mjs`、`.sh`）、測試資料和圖片只保留在原版中，中文檔案裡的連結會直接指回原檔。
- **給 agent 讀的規則與參考檔**（例如 `poteto-mode/worker.md`）也翻成中文方便理解，但實際使用時以英文原版為準。這類檔案的開頭都有標註。
- 每個 `SKILL.md` 開頭都有一行連結，可以回到對應的英文原檔對照閱讀。
- **官方更新時怎麼跟上：** 見 [SYNC.md](./SYNC.md)。

## Plugin 是什麼？

Plugin（外掛）是一包可以裝進 Cursor（或 Claude Code）的擴充功能。一個 plugin 裡通常有：

| 內容 | 說明 |
|---|---|
| **skills（技能）** | 一份 `SKILL.md` 文件，教 AI agent「遇到某類工作時該怎麼做」。安裝後，你打 `/技能名稱` 就能呼叫它。 |
| **rules（規則）** | 永遠套用的規範（`.mdc` 檔），例如程式碼風格。 |
| **agents（子代理）** | 預先設定好的「小幫手 AI」，主 agent 可以把工作分派給它。 |
| **MCP 設定** | 讓 AI 連到外部服務（Gmail、GitHub、Slack…）的設定。 |

本 repo 是一個「plugin 市集」：根目錄的 `.cursor-plugin/marketplace.json` 列出所有 plugin，每個 plugin 是根目錄下一個獨立資料夾。

## 本 repo 的 plugin 一覽

### 開發工具類（Cursor 官方與社群作者）

| 名稱 | 作者 | 中文說明 |
|:--|:--|:--|
| `pstack` | Lauren Tan（poteto） | **本導讀的重點。**「想走得快，先走得深。」一套嚴謹的 agent 工作流程，讓你寫更少、但品質更高的程式碼，並能放心地讓多個 agent 平行工作。👉 [中文介紹](./pstack/README.md) |
| `dyl-stack` | Dylan Gattey | 建立在 pstack 之上的另一種個人風格：重視根本原因而不是貼膏藥、先想清楚再設計、簡潔且經驗證的交付、可以一次貼完的 PR 審查、以及從 Figma 轉成 UI 並用視覺評審檢查。 |
| `teaching` | Cursor | 技能地圖、練習計畫與學習回顧。 |
| `continual-learning` | Eric Zakariasson | 從對話紀錄中逐步萃取重點，更新到 `AGENTS.md`（只留高價值的條列重點）。 |
| `cursor-team-kit` | Eric Zakariasson | Cursor 內部團隊用的工作流程：CI、程式碼審查、出貨、本機自動化與驗證。pstack 有些功能（如 `/deslop`）在這裡。 |
| `thermos` | Cursor | 「熱核級」分支審查：深度的安全性與正確性稽核、嚴格的程式碼品質標準、平行子代理，以及可選的「可直接合併」PR 流程。 |
| `create-plugin` | Cursor | 建立與驗證新的 plugin 骨架。 |
| `ralph-loop` | Cursor | 用「Ralph Wiggum 技巧」讓 AI 反覆自我迭代的迴圈。 |
| `agent-compatibility` | Cursor | 用 CLI 掃描 repo 對 agent 是否友善，並稽核啟動流程、驗證方式與文件是否跟實際相符。 |
| `cli-for-agent` | Eric Zakariasson | 設計「讓 AI agent 好用」的命令列工具的原則：旗標、含範例的說明、管線、錯誤訊息、冪等性、試跑（dry-run）。 |
| `pr-review-canvas` | Cursor | 把 PR 的差異（diff）依重要性分組，畫成審查用的畫布。 |
| `docs-canvas` | Cursor | 把文件畫成可瀏覽的畫布。 |
| `cursor-sdk` | Cursor | 用 TypeScript SDK 打造 app、腳本與自動化。 |
| `origin-apps` | Cursor | 在 Cursor Origin API 上開發的技能：先抓最新 API 規格，再依照憑證、權限範圍、webhook、分頁與錯誤的規則實作；也能規劃如何移植既有的 GitHub App。 |
| `orchestrate` | Cursor | 把大型任務分散給多個雲端 agent 平行處理，含規劃者、執行者、驗證者與結構化交接。 |
| `advisor` | Cursor | 在重大決定前、卡住時、宣告完成前，先去請教一個更強的模型。 |
| `grok-voice` | Eric Zakariasson | 幫 app 加上 Grok 語音：即時語音對語音、語音轉文字、文字轉語音，以及依據紀錄修正語音問題的流程。 |

### 第三方服務整合（`third_party/` 資料夾）

這些 plugin 主要是讓 AI 連上外部服務，功能大多就是「查詢、讀取、建立、更新」該服務的資料。依類別整理：

| 類別 | Plugin |
|:--|:--|
| Google 系列 | Gmail（郵件）、Google Drive（雲端硬碟）、Google Calendar（行事曆）、Google Docs（文件）、Google Sheets（試算表）、Google Slides（簡報）、Google Ads（廣告）、Google Analytics（網站分析）、Google Search Console（搜尋成效）、Google Cloud BigQuery（資料倉儲查詢） |
| 微軟系列 | Teams、SharePoint、Power BI、Dynamics 365 Business Central、Dynamics 365 Sales、OneNote |
| 開發與測試 | GitHub、Playwright（真實瀏覽器操作與測試）、Statsig（功能開關與實驗）、Tailscale（私有網路）、ServiceNow、Vanta（法遵）、Runta（agent 執行環境）、CreateOS（部署平台）、Sabre Developer Hub（旅遊 API 文件）、Redocly（API 文件與 lint）、Vonage（API 開發文件）、Stack Overflow（公司內部問答）、Axiom（日誌、指標與追蹤）、Shipbook（app 錯誤與日誌）、Phare（服務監控與狀態頁）、ContextQA（測試案例）、MailSlurp（email 顯示與收件匣送達測試）、Keboola（資料專案與 SQL 轉換）、IPinfo（IP 位置查詢）、Pinata（檔案儲存）、Artificial Analysis（AI 模型與供應商評比）、Wolfram（Wolfram\|Alpha 計算與 Wolfram 語言）、Raygun（錯誤、追蹤與慢頁面調查）、Parloa（AI agent 的測試、模擬與評估）、Revensi（用藍圖打造 AI agent）、SOTA2（依產業與任務比較 AI 解決方案）、Sleek（用文字描述設計手機 app 畫面）、Hexby（把想法變成可互動的設計）、3GPP Scout（3GPP 規格、TDoc 與會議決議搜尋）、Everyn（對整份資料集跑 AI 工作流程並匯出結果）、SecondInbox（給 AI 用的臨時 email 信箱）、CodeKagu（查詢 AI 程式碼審查紀錄）、Flinger（把 AI 做好的網站或 web app 部署上線）、QA.army（用白話描述的 web app 端對端測試，附截圖與重播）、Muzekit（可嵌入產品的白牌圖片、影片與 PDF 編輯器）、Forminit（網站、app 與 AI agent 的表單後端）、MapSocket（地理圍欄、地點與 beacon 查詢，唯讀）、VitalSentinel（SEO 與網站監控）、Apitally（API 分析、請求日誌與監控）、Hermetiq（調查 Bazel 與 Chromium/Siso 的建置失敗、快取未命中與緩慢問題）、Stratosphere Diagrams（用文字描述產生雲端架構圖、流程圖、ERD 與 C4 模型）、Teleion Labs（以向量與圖資料庫為基礎的持久 Org Brain）、Vinc（讓 AI agent 與團隊共用工作層與資料層的知識本體） |
| 業務與 CRM | Salesforce、HubSpot、Attio、Zoho CRM、Zoho Desk、HighLevel、Gong、Outreach、Amplemarket、Clay、Hunter、Close、Item、Front（共用收件匣）、folk（人脈與交易管理）、Ploid（人物搜尋與研究）、RocketReach（人脈與聯絡資訊）、Tomba（B2B email 查找與驗證）、Evaboot（LinkedIn Sales Navigator 名單匯出）、Leadspicker（B2B 潛在客戶與開發信草稿）、LinqSender（LinkedIn 開發活動）、DealMachine（不動產潛在客戶）、Canny（客戶需求回饋）、Gleap（客服工單與 CRM）、InsertChat（AI 接待員與聊天機器人紀錄）、Convirza（通話追蹤與分析）、Zendesk（需先加入 Zendesk Bridge）、Pylon（客服工單、帳戶與知識庫）、Helpdesky（客服中心與軟體文件）、Smartlead（開發信活動、收件匣與分析）、Reachkit（B2B 潛在客戶與開發信活動）、Acquisity（開發信活動、AI 業務代表與 CRM）、Cobl（回覆 RFP、準備提案並更新 CRM）、noticed（人脈關係與引薦）、Leapio（市場推廣分析）、LeadConnector（CRM、行銷與收款）、RealAnalytica（聯絡人、交易與工作流程管理）、CustomerGPT（用網站內容建立 AI 客服聊天機器人）、Compabase（波蘭公司的財務、股東、標案與制裁查詢）、Plunko（挪威公司搜尋、名單與事件追蹤）、sandbox.co（成長策略市集，含 CRM 聯絡人與交易）、Mawsool（B2B 人物與公司搜尋、聯絡資訊查詢）、Mesh（個人與職場人脈管理）、NeetoChat（客服對話回覆與報表）、NeetoDesk（客服工單分類與回覆草稿）、Owlixi（AI 接待員、預約與潛在客戶）、Supered（銷售教戰手冊與 CRM 資料規則檢查）、Twenty（開源 CRM）、While You Talk（通話逐字稿搜尋、承諾追蹤與銷售教練，唯讀）、Elioplus（IT 供應商、經銷商與公開標案搜尋，唯讀）、GoodSpace（人才與潛在客戶搜尋，以印度為主）、artisthub24（CRM 操作）、Nimbata（通話追蹤與行銷來源分析） |
| 行銷與廣告 | Klaviyo、Customer.io、MailerLite、Brevo、Semrush、Ahrefs、Similarweb、Profound、Meltwater、Meta Ads、X Ads、TikTok for Business、Mixpanel（產品分析）、Metricool（社群經營）、Publer（社群貼文排程與分析）、Buzzfy（Instagram 經營）、ShortsIntel（短影音與廣告研究）、Windsor.ai、AdPlug、PaidSync.ai、Jepto（跨平台廣告與網站數據）、Quantum Metric（數位體驗分析）、Emailit（email 寄送與活動）、Leadpages（登陸頁、網站與廣告活動）、Beacons（創作者的個人連結頁、商店與品牌合作）、Snippet（創作者的品牌合作與贊助報價）、Apogee（跨多個 Meta、TikTok、Snapchat 廣告帳戶大量投放廣告）、Gloriads（Amazon 廣告數據）、CheckMyAds（Google Ads 帳戶稽核）、PPC.io（稽核廣告導向的登陸頁）、Runneth（依品牌廣告成效提供創意策略）、Planoly（社群貼文規劃、排程與分析）、Publora（多平台社群貼文排程與發布）、OneUp（社群貼文排程）、Eclincher（社群發文、統一收件匣與分析）、Juicer（社群動態牆與貼文排程）、Nonito（電商品牌的 WhatsApp、簡訊與 email 行銷）、Spiderlook（競品研究）、Proofsource（品牌在 AI 回答引擎中的能見度）、Minds（合成受眾與概念測試）、usercall（真人使用者語音與文字訪談）、Mailchimp、Blotato（社群貼文排程與發布）、MindMention（AI 搜尋能見度與競品引用分析）、Filify（創作者查看自己的品牌合作活動，唯讀）、Postcue（多個社群帳號的發文提醒與排程）、blogr（SEO 內容規劃、標題核准與文章編輯）、Dashlink（品牌短網址、深層連結、QR code 與 UTM 追蹤）、ReelsBuilder（短影音規劃、製作、排程與成效）、Admoji（廣告活動管理與付款成效分析）、Armorial（品牌規範手冊：語氣、顏色、字型與 logo，唯讀）、GeneralDash（Google 與 Bing 搜尋流量、AI 導流分析）、Seepm（管理 Google Ads、Meta、TikTok、LinkedIn 等 15 個廣告平台，變更需經你核准）、Seline（重視隱私的網站流量分析）、ToneClone（用你自己的文風撰寫 email、貼文與電子報）、Bitly（短網址與 QR Code 的建立、分享與追蹤）、Lightreel（TikTok、Instagram 與 Meta 廣告的創作者與素材研究） |
| 人資與招募 | Ashby、Workable、Juicebox、Upwork、Workday、Rippling、Gusto、Connecteam（現場工作團隊管理）、AiApply（求職與自動投遞）、HuMetric（台灣半導體與科技人才媒合）、Shiftbrook（員工排班、請假與工時）、Career Adapter（依職缺改寫履歷並產生 PDF）、AssignPoint（排班制團隊的工作、人員與工時）、Dover（招募流程、應徵者與面試安排）、JobFlurry（美國與英國職缺搜尋） |
| 會議與筆記 | Zoom、Fireflies、Otter.ai、Fathom、Circleback、Craft、Mem、Readwise、Coda、Guru（知識庫）、Webex（Cisco 會議與訊息）、Tactiq（會議摘要與逐字稿）、Grain（會議錄影與逐字稿）、Italic（語音筆記）、Raindrop.io（書籤）、Memoket（AI 錄音與會議摘要）、AgentMash（搜尋你在各社群平台收藏的貼文）、Find Your Great（根據會議與訊息提供私人回饋與教練）、MemoRing（智慧戒指錄下的會議與語音備忘，唯讀）、Tovel AI（會議錄影、逐字稿與待辦事項，唯讀）、Brain Memory（跨 AI 工具共享的長期記憶）、Wren（把手寫字、圖表與解題過程寫進筆記）、KoalaFix（團隊各 AI 工具共享的決策、規則與事實記憶）、NeetoKB（知識庫搜尋與文章草稿）、NeetoRecord（錄影內容搜尋、摘要與整理）、TalkMemo（備忘、待辦與行事曆）、ParrotNotes（會議筆記搜尋與摘要） |
| 專案與任務 | Todoist、Smartsheet、Wrike、Calendly、Lark、Lark Base、Feishu（飛書）、Taskade（專案、任務與 AI agent）、Process Street（工作流程）、Any.do（待辦事項與提醒）、LeanScaper（會議、看板與工作文件）、Productboard（功能、路線圖、規格與客戶回饋）、Chat613（家庭與團隊的私人訊息與任務看板）、Projekt（自由工作者的客戶工作、收入預測與發票）、Covanic（文件、看板、任務、頻道、網站與會員經營）、Manner（小型企業的共用知識、聯絡人、任務與規則）、NeetoCal（查空檔、預約與改期會議）、PerfectWeek（季度目標、每日三大任務、習慣與每週回顧）、Streams（團隊與 agent 共用對話的協作工作區）、ToDev（自由工作者的任務、專案、客戶與收支） |
| 表單與文件簽署 | Typeform、Jotform、Docusign、Paperform（可收款、預約與簽名的表單）、Formaloo（表單與資料 app）、easyPDF（PDF 編輯與轉檔）、The Drive AI（跨雲端硬碟整理檔案）、Instafill.ai（自動填寫 PDF 表單）、Versatly（Trustline Sign 電子簽署）、Tally（建立、編輯與分析表單和問卷）、NeetoForm（建立表單並分析回覆）、Foliyo（把 AI 產出發布成有品牌風格的報告、提案與簡報頁面） |
| 財務與會計 | Intuit QuickBooks、Xero、Zoho Books、NetSuite、SAP S/4HANA Cloud、Oracle Fusion Cloud ERP、Rillet、Brex、Navan、Square、PayPal、Expensify、Finance、Finary、OnePay、FreshBooks（發票、記帳與工時）、Campfire（財報、總帳與結帳進度）、BILL（應付、應收帳款與支出，唯讀）、Ambrook（交易、發票與財報）、FacturaDirecta（西班牙的發票與會計）、Oobit（一次性虛擬卡付款）、Relay（企業銀行帳戶與發票，唯讀）、Rho（企業銀行帳戶與財務資料）、Loot（信用額度，唯讀）、Bilance（個人支出、預算與淨資產）、FYN（個人理財，唯讀）、Receiptor AI（整理收據與發票給會計師）、REPSLog（不動產專業人士身分的工時紀錄）、Nubank（巴西 Nubank 帳戶查詢與 Pix 付款申請）、MoneyCoach（歐美銀行帳戶的支出、預算與淨資產，唯讀）、Emma（個人帳戶、支出、預算與訂閱，唯讀）、GestãoClick（巴西 ERP 資料查詢）、Relevé de Compte（比較法國的銀行與保險產品）、SAP Concur（費用報告、支出、收據與核准）、Empyrean（小型企業後勤：email、行事曆、發票、加拿大薪資與文件）、Manio（巴西銀行帳戶、信用卡、投資與貸款，唯讀）、NeetoInvoice（工時紀錄、未請款時數與發票）、QuickBooks Desktop via Conductor（QuickBooks 桌面版的交易、報表、發票與帳單）、freee（會計、人資、請款、銷售與專案管理）、Dear CFO（公司損益、現金流、預測與計分卡，唯讀）、Arfiti（給 agent 與團隊的財務系統：總帳、發票、帳單與薪資）、Beagle 401(k)（美國雇主 401(k) 退休計畫查詢，唯讀） |
| 投資與券商 | Robinhood、Coinbase、eToro、Interactive Brokers、Webull、Questrade、S&P Global、PitchBook、Daloopa、FactSet、Fiscal.ai、X Money、Scalable Capital（投資組合與下單，下單需在 Scalable app 核准）、Fair Value Calculator（股票合理價值與篩選）、TakeProfit（指標腳本、警示與策略回測）、Polymarket（預測市場行情，唯讀）、Spiking（美股 13F 機構持股與內部人交易，唯讀）、Clarifo（美國與北歐上市公司財報研究，數字附原始文件出處）、FinImpulse（美股報價、財報、SEC 文件與內部人交易，唯讀）、BadOnion（韓國進出口等實體經濟數據，唯讀）、Twelve Data（全球股票、ETF、外匯、加密貨幣行情與技術指標）、Stocktwits（熱門標的、市場情緒與社群訊息） |
| 加密貨幣與區塊鏈 | Binance（市場行情）、Glassnode（鏈上數據）、Alchemy（多鏈區塊鏈資料）、Morpho（DeFi 金庫與市場資料，只準備交易不簽署）、Nansen（鏈上分析，唯讀）、Bitget（加密貨幣與美股行情、資金費率與市場情緒）、Pulsy（跨鏈轉帳搜尋與協定合約資料） |
| AI 生成媒體 | Artlist（圖片、影片、音樂與配音生成）、Magic Hour、PixVerse、Pollo AI、Creative Claw（圖片與影片生成編輯）、Tolstoy（電商商品影像）、Submagic（影片字幕與短片剪輯）、Dadan（錄影與影片翻譯）、Fish Audio（語音合成與複製）、AssemblyAI（語音轉文字）、Phrase（翻譯與術語管理）、Templated（用範本產生圖片、PDF 與影片）、getimg.ai（圖片、影片、音樂與語音生成）、Masonry（AI 短影音與商品廣告）、reap（長影片剪成短片並排程發布）、PremiereCopilot（在 Premiere Pro 或 DaVinci Resolve 中剪輯）、Daydream（AI 生成原創配樂）、Podtyper（Podcast 與影音逐字稿）、Affogato AI（圖片、影片與音訊生成）、Clappie（提詞機 app 的分鏡腳本）、Wonder（AI 電影製作教學）、Strokes（撰寫、編輯與審閱文章的寫作模型）、OpenTracks（音樂與音效搜尋，需付費會員）、DomoAI（影片、動畫與圖片生成）、Faceless.video（自動撰寫、剪輯並發布不露臉影片）、FluxNote（影片、圖片、音樂與配音生成）、Friday Studio（圖片、影片與音訊生成，先報價再開始）、NoLang（從對話製作有旁白的影片）、Raspberry AI（時尚服飾設計圖與商品影像）、HypeWave（圖片、影片、3D 素材、語音與音樂生成）、PPL（用自己的角色製作 AI 影集與影片）、DaVinci AI（圖片、影片、語音與音樂生成） |
| 旅遊與購物 | ShopBack（返現購物）、Capital One Shopping（購物回饋與優惠碼，僅限美國）、Newegg（電腦硬體商品與優惠搜尋）、Wego（機票與飯店比價）、eSky（機加酒套裝行程搜尋與比價）、Luxury Escapes（精選飯店優惠）、SeatGeek（演出與賽事票券）、Apero（魁北克餐廳訂位）、Airtasker（外包任務平台）、Tripsy（旅行計畫）、Lufthaven（航班狀態、機場安檢等候時間與機票搜尋）、JET（共享電動滑板車路線規劃）、Snaplii（預付帳戶付款與禮物卡折扣）、ASINRating（Amazon 商品排名與價格，唯讀）、GroceryPulse（加拿大超市比價）、Salsmart（以色列超市比價）、Wander.com（度假屋搜尋與估價）、GuruWalk（徒步導覽與當地活動預訂）、Sunčani Hvar（克羅埃西亞赫瓦爾島飯店訂房）、Desert Luxury Estates（棕櫚泉一帶附私人泳池的豪華度假屋）、Expandeo.com（歐美電商比價）、Expedia（飯店搜尋）、HotelPrice（飯店比價）、CheapestInIndia（印度電商比價與價格追蹤）、TravelDeals（依歷史飯店價格挑選住宿地點與日期）、Trip.com（機票搜尋與比價）、Surrounders（在地服務搜尋與預約）、Chartd（美國與加拿大公開活動搜尋，唯讀）、Walmart（連接 Walmart 的 MCP 伺服器）、Shopfront（澳洲、紐西蘭、英國、美國與加拿大的二手店搜尋，唯讀）、OnArrival（機票與飯店比價、保留與付款）、Poppin（新加坡活動搜尋，唯讀）、Oslo Explore（奧斯陸美食與景點推薦，唯讀）、Voyage Labs（機票與飯店搜尋）、EVPick（23 國電動車款與價格比較，唯讀） |
| 通訊與簡訊 | Plivo（簡訊、電話與門號）、Signal House（企業簡訊與 10DLC 註冊）、Whatsable（WhatsApp 訊息、群發與 AI agent）、AgentLine（給 AI agent 真實電話號碼與語音 agent） |
| 其他 | X（推特）、WhatsApp Business、RingCentral Phone / Chat、Shopify、Section Store（Shopify 組合商品與購物車抽屜）、Gopuff、GoDaddy、Gamma（生成簡報）、Excalidraw（手繪圖表）、Stable（郵件掃描）、Databricks Genie、Squarespace（網站與網域）、Redo（電商退貨）、Hospitable（短租管理）、Engine（訂飯店）、Uber Courier（寄送包裹）、Easyship（跨 550 多家物流比價、出貨與追蹤）、Tesla（車輛與能源）、Eight Sleep（智慧床墊）、Orion Sleep（智慧床溫控）、Strava（運動紀錄）、FitMetrics（健身教練）、HQ（公司知識庫）、LMTY（競品情報）、Reddit（貼文與社群搜尋）、DEWA（杜拜水電局帳單、服務與新聞）、Deliverect（餐廳訂單與菜單）、Subbly（訂閱制電商）、Zarla（架站）、Buildy（網站、網店與銷售漏斗）、Dotsy（從對話建立網站）、RedirHub（網域轉址、短網址與 QR code）、SiteWarming（網域組合與 DNS 設定）、parcelLab（物流追蹤頁與退貨流程）、17TRACK（包裹追蹤）、SimpleDock（倉庫碼頭預約排程）、officina.it（汽修廠資料，唯讀）、Twelfth（產品、供應商、銷售與庫存查詢）、Fitnito（健身房與工作室管理）、Crimson Health（用藥、檢驗與穿戴裝置數據）、AskEdith（美國長者照護服務搜尋）、Morel（美食社群 app）、PlaneWX（通用航空飛行天氣決策）、Perigon（即時全球新聞搜尋與分析）、TrendWidget（韓國、美國、日本即時熱門搜尋）、VeriActa（歐盟與各國法律官方原文）、Ordalie（企業與人物 KYC/KYB、制裁名單查詢）、Ajel（沙烏地與全球新聞，10 種語言）、Molecular Pour（以風味化學為基礎的飲品資料庫）、HowBridge（好運器，中國到台灣集運運費與進口稅試算，唯讀）、GrowPulse（溫室氣候與農務數據，唯讀）、FastExpert（美國不動產經紀人與房屋搜尋）、Opendoor（美國房屋估價與出售方案比較）、BigCommerce（電商商店的商品、庫存與訂單）、Y Combinator（YC 公司目錄、文章與創辦人工具）、Boom Pay（租賃營運資料與分析）、Convoke（生技製藥研發管線與臨床試驗資料庫）、LiftPlan（重量訓練紀錄與計畫）、Open Academy（免費開源的學習 MCP）、StealthCRX（住宅工地日報，唯讀）、Tenured（產品、設計、行銷、工程等實務教材）、UpSmith（水電空調業者的 AI agent）、Luma（活動搜尋與主辦管理）、Ditty Cards（動畫電子賀卡）、Sinea（大學生讀書計畫、考古題與間隔複習）、MapDove（地點人流、品牌表現與展店選址分析，人流為模型估計值，唯讀）、Is Halal（依教法學派查詢食品、飲料與化妝品是否清真，唯讀）、Pudgy PMS（飯店住房、房務、訂房與訊息）、Halfway（英國 18 歲以上的交友配對）、TeleDirectMD（醫師撰寫的健康指南，僅供衛教，唯讀）、FitBest（熱量與營養素追蹤）、Qadvo（住家、車輛與設備的維修、費用與保固紀錄）、Kaizer（健身房、工作室與私人教練的會員管理）、ReadyRoo（家庭家事表與行事曆）、Zuvrel（水電空調業者的現場服務管理）、Mitti MCP（查看 Actions、巡檢紀錄與權限）、Befit（個人化健身課表與訓練紀錄）、Floor OS（個人訓練紀錄、課表與每週負荷）、OliveTurn（用你自己或機構的權限讀取學術全文）、Oltia（給 AI agent 用的網站建置與經營平台）、PR Pal（重訓紀錄、動作查詢與課表建議）、The Logging App（飲食、體重、運動與筆記紀錄）、Everything Marketplaces（市集平台創業者社群與投資人資料庫，需會員）、DenkBot（荷蘭中小企業的 AI、目錄、CRM 與串接效益試算，唯讀）、Jakssem Inc.（韓國古典音樂課程與音樂教室管理）、ImportYeti（美國與墨西哥海關進出口紀錄，唯讀）、AlfredCamera（把舊手機或平板變成監視器）、Vinify AS（餐廳酒單與私人酒窖管理）、Reland（巴西農場與鄉村土地買賣租賃搜尋）、LawEngine（美國伊利諾州法條、法案與表決紀錄查詢）、Trafficor（美國各州 DOT 核可的交通管制設備查詢，唯讀）、Cleri（現場服務的排程、報價、發票與收款） |

完整英文清單與原始描述見根目錄的 [README.md](../README.md)。

## 術語表

讀 pstack 文件時會一直看到這些字，先認識它們會輕鬆很多：

| 英文 | 中文 | 意思 |
|:--|:--|:--|
| agent | AI 代理 | 會自己讀程式、跑指令、改檔案的 AI 助手。 |
| subagent | 子代理 | 主 agent 派出去做一小塊工作的另一個 AI。 |
| skill | 技能 | 一份教 agent 怎麼做某件事的說明書，用 `/名稱` 呼叫。 |
| playbook | 劇本／作業手冊 | 針對某類工作（修 bug、做新功能…）的固定步驟清單。 |
| prompt | 提示詞 | 你打給 AI 的那段話。 |
| repo（repository） | 程式碼庫 | 一個專案的所有程式碼與歷史紀錄。 |
| branch | 分支 | 程式碼的一條平行開發線。 |
| worktree | 工作目錄副本 | 同一個 repo 的另一份獨立資料夾，讓多個 agent 不會互相覆蓋檔案。 |
| commit | 提交 | 一次存檔紀錄。 |
| PR（pull request） | 合併請求 | 請別人審查並把你的分支合併進主線。 |
| stack（PR stack） | PR 堆疊 | 一串依序相依的 PR，下面的先合併。 |
| merge | 合併 | 把變更併入主線。 |
| diff | 差異 | 這次改了哪些行。 |
| CI | 持續整合 | 每次推送後自動跑測試與檢查的系統。「CI 綠了」= 全部通過。 |
| repro（reproduce） | 重現 | 先讓 bug 確實發生一次，證明你理解它。 |
| root cause | 根本原因 | 問題最早出錯的地方，而不是表面症狀。 |
| verify / verification | 驗證 | 用真實執行結果證明東西真的能用。 |
| evidence | 證據 | 指令輸出、截圖、影片、數值等可以檢查的東西。 |
| refactor | 重構 | 不改變行為，只改程式結構。 |
| perf（performance） | 效能 | 速度、記憶體等。 |
| prototype | 原型 | 用完即丟的試作品，用來快速比較方案。 |
| slop | 垃圾內容 | AI 常產生的冗長、空洞、多餘的程式碼或文字。`unslop`/`deslop` 就是清掉它們。 |
| token | 字元單位 | AI 計費與處理文字的單位；用越多越花錢。 |
| context window | 上下文視窗 | AI 一次能「記住」的內容量。 |
| model | 模型 | 背後的 AI，例如 Opus、Grok。 |
| loop | 迴圈 | 讓 agent 重複「檢查→修改→驗證」直到達成目標。 |
| MCP | 模型上下文協定 | 讓 AI 連接外部工具與服務的標準。 |
| frontmatter | 檔頭設定 | Markdown 檔最上方 `---` 包住的設定區塊。 |
