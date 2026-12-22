> **這份文件只剩一半是權威的（2026-08-21 標註）。**
>
> 2026-08-20 這套系統接上了 `kb-core` 的共用底盤，**每一個數字的家搬走了**，
> 但這份沒有跟著改，於是同一組門檻同時存在於兩個地方 ——
> 例如篇幅層級（1,200–1,800／2,000–3,000／2,500–4,000／4,000–6,500）
> 當時在本文第 3 節與 `kb-core/podcast/anchors.json` 的 `length_tiers` **逐字相同**（第 3 節那份已於 08-30 刪除），
> 而**沒有任何機制在維持那個相同**。
>
> | 要找什麼 | 現在的權威 |
> |---|---|
> | 每一個數字（篇幅層級、每集件數、受控詞表、去重、品質門檻） | `kb-core/podcast/anchors.json` |
> | 什麼算對的產出、當期失敗判準 | `kb-core/podcast/BRIEF.md` |
> | 每天怎麼跑 | `kb-core/scripts/podcast/DIGEST-PROMPT.md` |
> | 撰寫 subagent 的規則 | `kb-core/scripts/podcast/preamble.md` |
> | 發布前檢查 | `kb-core/checks/podcast.py`＋`systems/podcast.py`＋`tools/podcast_verify.py` |
>
> **本文仍然是這幾件事的唯一的家，不要搬走也不要當它過期：**
> 第 1 節節目清單與來源（`healthcheck.py` 的「節目在文件裡」那條**實際在讀本文**）、
> 第 2 節 podfetch 管線的讀法與排查、第 6 節基礎設施備忘、第 8 節變更紀錄。
>
> **兩者衝突時以 `kb-core` 那一份為準**，並且回頭把本文對應的段落改成指過去，
> 不要兩邊各改一次。**兩份規則同時存在時，改到沒在跑的那一份不會有任何徵兆。**

# AGENT BRIEF — 節目知識庫・每日發布標準說明

全程使用繁體中文（台灣用語），讀者為專業財經工作者。

> **本檔寫「什麼是對的產出」，`kb-core/scripts/podcast/DIGEST-PROMPT.md` 寫「今天怎麼做出來」。執行流程一律去那份找**（2026-10-17 起排程只放一段指標、叫執行者讀它，不再有副本）。**在本檔找不到某條執行流程，就是它按分工放在那邊了。**
>
> **2026-08-23 訂正：這裡原本逐一指了三個章節號，而三個指到的東西現在都不存在。** 原文寫「子代理門檻（<10 KB 主代理直接做）、工具呼叫預算、中斷重派的成本門檻都在它的第 3 步，token 自我量測在第 5.5 步，回報清單在第 6 步」—— 實查：第 3 步是「分派撰寫」，那三個門檻**一個都不在**；**沒有第 5.5 步**；第 6 步是「交草稿」不是回報清單。`anchors.fetch_limits.subagent_threshold_kb`（10）**全庫零讀者**（**2026-09-02 已除役**，鍵改名為 `_removed_subagent_threshold_kb` 並留下說明）。**章節號、內容、讀者三個都斷了**，所以改成只指檔案不指章節 —— 章節號會漂，檔名不會。

網站：<https://gundamnboy.github.io/podcast-knowledge-digest/>

> **本檔只寫「現在的規格與判斷規則」。** 事故經過、當初為什麼這樣決定、被否決的選項，一律寫在 `MAINTENANCE.md` 第 7 節「事故與決策檔案」。本檔會以「見 `MAINTENANCE.md` 第 7 節」指過去。這樣分是因為執行者（日報那一輪在有 A 類節目時讀第 1 節）不需要知道歷史。

---

## 0. 這個系統在做什麼

每天早上（含週末）自動偵測 `shows.json` 裡全部現役 Podcast 的新集數，取得**全文**，為每一集撰寫繁體中文完整摘譯（**字數依節目長度分層，見 `anchors.json` 的 `length_tiers`**）＋3–5 個核心重點，同時交付兩種形式：

1. **Word 報告**（.docx）— **由 `~/kb-core/tools/podcast_docx.py` 從已發布的當日 JSON 機械轉出**（內容以 JSON 為唯一來源，不由 LLM 重寫一遍）。**執行者是 launchd `com.kenny.kbdocx.podcast`（04:00／07:00／10:00／13:00），不是日報那一輪**——日報這一輪不做 Word（權威在 `kb-core/scripts/podcast/DIGEST-PROMPT.md` 第 8 步；2026-09-28 訂正，原寫「交付到對話中」）。**不要存進 repo 目錄**，該 repo 是 Public。
2. **網站**（本 repo）— 每天新增一個 `data/YYYY-MM-DD.json`，供隨時閱讀與全文搜尋。

**時序（兩者都不會喚醒睡著的 Mac；電源設定見 `MAINTENANCE.md` 第 9 節）**：

| 時刻（台北） | 元件 | 作用 |
|---|---|---|
| 00:55 | `pmset repeat` 排定喚醒 | 把機器叫醒，讓底下兩個排程跑得到 |
| 01:00 | launchd `com.kenny.podfetch` | 抓音檔、Gemini 轉錄、寫出逐字稿 |
| 03:00 | 雲端排程「Podcast daily 0300」（`CRON_TZ=Asia/Taipei 0 3 * * *`，實際約 03:10 觸發；2026-10-05 起，舊為桌面排程 `podcast-daily-300`） | 讀逐字稿、寫摘譯、發布 |

**03:00 這個時段有一個必須知道的結構性取捨**：台北 03:00 ＝ 美東前一天 15:00，而主要節目集中在台北 04:00–06:30 落地（All-In 約 06:23）。所以**前一晚的美東晚間集數在今天這一版必定收不到，會出現在明天凌晨那一版**——All-In 約在發布後 21 小時進日報。**這是設計，不是故障，不要去追，也不必每天在回報中解釋。** 順延的集數下一版收得到：podfetch 視窗以 `last_run_utc` 為起點、日報又會去重。會真的掉集數的情況見第 1 節末。動機與完整代價見 `MAINTENANCE.md` 第 7 節。

**排程機制備忘**：雲端排程的 cron 帶 `CRON_TZ=Asia/Taipei`，直接寫 03:00，不要換算 UTC。每次執行都是全新工作階段、讀不到任何過往對話，因此任務 prompt 必須自包含。**現行做法不是「先完整讀過本檔」了**（2026-08-30 訂正，那句話從 08-21 降級起就過期了）：日常執行讀的是 `kb-core` 那四份規格，本檔**只在當日有 A 類節目時讀第 1 節**取官方稿入口，權威在 `kb-core/scripts/podcast/DIGEST-PROMPT.md` 第 0 步。**排程在雲端觸發，資料夾經 Mac 上的 Claude 桌面 App 連進工作階段**——App 沒開或 Mac 離線時資料夾連不上，那一輪會在第 0 步停下（2026-10-17 訂正：舊寫「只在桌面 App 開著時執行、錯過的下次啟動補跑」，那是桌面排程器時代的行為）。

---

## 1. 節目清單與全文來源

**A. 官方逐字稿——永遠優於機器轉錄，這類節目每天都要去抓**（**例外：片長超過 120 分鐘的集數直接用 podfetch 稿，見第 2 節退援順序第 1 層；下表標「排程輪次不走本列」的節目**）

| 節目 | 取得方式 |
|---|---|
| Acquired | RSS `https://feeds.transistor.fm/acquired` 內 `<podcast:transcript>` → `share.transistor.fm/s/<id>/transcript.txt` |
| Dwarkesh Podcast | `https://www.dwarkesh.com/api/v1/archive?sort=new&limit=10` → `dwarkesh.com/p/<slug>` |
| Latent Space | **⚠️ 排程輪次不走本列（2026-12-18 起）**：直接退第二層，官方稿留待互動對話補（`DIGEST-PROMPT.md` 第 1 之二步）。<br>`https://www.latent.space/api/v1/archive?sort=new&limit=10` → `latent.space/p/<slug>`。<br>**2026-09-26 起取回連續失效**（09-26、09-27、09-30、10-02、10-03）：archive API 經 `WebFetch` 仍查得到當集（偵測沒問題），但當集頁直連回 `CONNECT 403`、`WebFetch` 回的是模型轉述而非逐字，且在約 01:15–01:27 處截斷（10-03 那集片長 1:41、止於 01:15:11）。**出口政策沒變之前，抓了也拿不全**；退第二層時 `source` 照「入口可達、取回失效」寫（三種退回原因見 `kb-core/scripts/podcast/DIGEST-PROMPT.md` 第 1 之二步）。<br>**2026-12-06 起換成更早一步的失效**：archive API 本身經 `WebFetch` 回 `robots_disallowed`、什麼都沒取回（12-06、12-07、12-09、12-12），連當集都查不到——這種照「**入口失效**」寫。 |
| Macro Voices | **⚠️ 排程輪次不走本列（2026-12-18 起）**：直接退第二層，官方稿留待互動對話補（`DIGEST-PROMPT.md` 第 1 之二步）。**12-18 列表頁經 `WebFetch` 回的是登入頁**（「登入後解鎖逐字稿」），連集數都查不到——照「入口失效」寫。<br>`https://www.macrovoices.com/guest-content/list-guest-transcripts`（列表頁 `WebFetch` 讀得到，每集一個 `…/<編號>-transcript-of-the-podcast-interview-…/file` 的 PDF 連結）。**上架時點不固定**：08-07 時落後一週以上（當天最新只到 MV543／7-30），**但 2026-09 下旬起多半當天就上架**（09-26 的 #551、10-03 的 #552 都是）——**先看列表，不要預設「尚未上架」**。<br>**瓶頸在取回，不在入口**（2026-10-03 補）：直連（curl，沙箱與 Mac 皆然）被 egress proxy 回 `CONNECT 403`；`WebFetch` 經小模型處理，**要它「整份逐字照錄」會拒絕、只給摘要**，**指定頁碼「逐字照錄第 N–M 頁」只在 10-03 成功過一次**（第 6–9 頁一次取回，帶 `Erik:`／`David:` 講者標記與頁首頁碼）；**10-10 三次、10-17 一次全部被拒**，10-17 的回覆明講有 125 字元的引用上限。**每集最多試一次，被拒就退第二層，不要換頁碼重試。**做法：先問總頁數與最後一段，再每次 4–5 頁分段取，**優先取 podfetch 稿被整段複製蓋掉的那幾頁**；拿回的是轉述就不要當原話用。全部取回才算第一層；只補了部分區間時 `sourceLayer` 填 2、`source` 寫明哪一段取自官方稿。`quotes[].original` 仍一律回 podfetch 稿挑。退第二層時 `source` 照「入口可達、取回失效」寫（三種退回原因見 `kb-core/scripts/podcast/DIGEST-PROMPT.md` 第 1 之二步）。<br>**2026-12-12 入口也失效過一次**：列表頁經 `WebFetch` 回空表格、查不到 #562——這種照「**入口失效**」寫。 |
| Exchanges at Goldman Sachs | **⚠️ 排程輪次不走本列（2026-12-18 起）**：直接退第二層，官方稿留待互動對話補（`DIGEST-PROMPT.md` 第 1 之二步）。12-18 實測：WebSearch 查得到當集頁，`WebFetch` 回 `client_error`；另有 `goldmansachs.com/pdfs/insights/goldman-sachs-exchanges/<slug>/transcript.pdf` 形式的逐字稿 PDF（搜尋結果可見），**未實測，互動補抓時可試**。<br>`goldmansachs.com/insights/goldman-sachs-exchanges/<slug>`（逐字稿內嵌全文）。**slug 不是節目標題的直譯**——用標題硬拼會回空頁而不是 404，看起來像「沒有官方稿」。08-07 實例：標題是 AI 債務與信用市場，slug 卻是 `how-ai-debt-is-reshaping-the-credit-market`。<br>**⚠️ 2026-09-02 實測：本列原本開的兩條取 slug 的路今天都不通。**（一）**節目列表頁是前端渲染**，`web_fetch` 只取得到頁框與導覽、**沒有任何集數連結**；（二）**WebSearch 找不到當集**（查得到同主題的舊集與 Research 文章，查不到 09-01 那一集）；（三）內建瀏覽器**對 `goldmansachs.com` 的存取被拒**，所以「用瀏覽器渲染列表頁」這條也走不了。當天退第二層。**這三條下次要照順序再試一次**（尤其是瀏覽器那條，被拒可能是當次的核准狀態而不是永久的）—— **但瀏覽器那條只在互動對話補跑時試，不要在 03:00 那一輪試**（2026-09-12 補上）：排程無人值守，`request_access` 的核准視窗沒有人按，會把整個 subagent 掛住；同日 FT 那一列就是這樣卡了 4 小時 54 分。**排程輪次撞到存取被拒就退第二層。****取不到就退第二層，並在 `source` 照三種退回原因（尚未上架／入口失效／入口可達、取回失效，定義見 `kb-core/scripts/podcast/DIGEST-PROMPT.md` 第 1 之二步）擇一寫明——09-02 的形態偏向入口失效，10-14 是入口可達、取回失效**，因為同名節目的舊集數頁仍然存在。<br>**紀律（比照 FT）：gsx 每次有新集數時，走通與否都要在回報中寫一句。** 沒有這一句，它的失效不會累積成證據，只會每天重撞一次——FT 那一列 08-15 換入口，就是靠這種累積才知道舊入口壞了。 |
| Unhedged (FT) | **⚠️ 排程輪次不走本列（2026-12-12 起）**：Chrome 擴充讀頁時會跳出要人按「Allow」的權限提示，12-10、12-12 兩輪都無人核准而逾時；排程輪次直接退第二層、`source` 寫入口失效，本列流程只在互動對話補跑時用（`DIGEST-PROMPT.md` 第 1 之二步）。<br>**入口是 FT 站內搜尋：`https://www.ft.com/search?q="<該集原文標題>"`**（2026-08-15 更正）。**兩個舊入口都不對**——`ft.com/unhedged` 是電子報存檔、不含 podcast；`ft.com/the-economics-show` 只列 The Economics Show 自己的集數，**同樣不含 Unhedged**（08-15 實測，該頁找不到當集）。只能走 Chrome：`navigate` 搜尋頁 → 取候選連結 `href` → **選標題帶 `Transcript:` 前綴的那一個**（每集有兩個頁面，另一個是只有播放器與簡介的集數頁，正文僅約 2,700 字元，很容易誤判成「付費牆擋住」）→ `navigate` → `get_page_text`。<br>**「只能走 Chrome」是硬規則，不要退而求其次用內建瀏覽器**（2026-09-12 補強）：內建瀏覽器有自己的 profile、沒有 FT 登入，而且 `ft.com` 被標為 high-risk，核准視窗上明寫 "asks before each visit"，**連 `scope: site` 都不會留存**。09-12 那一輪 `web_fetch` 回 403（`URL is on blocklist`）之後，subagent 自己改走內建瀏覽器並觸發 `request_access`，而排程無人值守沒有人按 —— **那一集卡了 4 小時 54 分**（同日其他 11 集 3.7–12.2 分鐘），日報從 03:30 延到 08:48，而日報照樣 `exit 0`、**五小時在輸出上完全看不見**。**所以：`web_fetch` 回 403 blocklist 就直接退第二層，在 `source` 寫明「入口失效」並在回報中具名，不要換瀏覽器再試。**<br>**Unhedged 的 feed 會放姊妹節目 The Economics Show 的重播**（08-08 實例：8/6 的 feed 放的是原 6/19 那集）。遇到重播要在 `published` 與 `source` 標明原始播出日，不要當成新集數 |
| ~~Masters in Business~~ | **當日執行一律當 B 類，不要去抓**：官方稿在 `ritholtz.com/<YYYY>/<MM>/transcript-<guest-slug>/`，但**固定晚 1–2 週**，當集必定還沒上架。留在本表只是備查，補跑舊集數時才用得到。（**2026-08-30 訂正**：本表表頭寫「這類節目每天都要去抓」，而這一列的括號寫「新集數改走 B」，**兩句直接相反**；照表頭的字面做就會每天浪費一次抓取。） |

**取官方逐字稿的兩個陷阱（2026-08-05 實測，都會安靜失敗）**

- **Substack 的 `/api/v1/archive` 會回過期快取。** Dwarkesh 與 Latent Space 首次取回的最新一筆分別停在 6/08 與 7/08，**加了 cache-buster 參數才拿到當天集數**。失效的樣子是「這檔今天沒有新集數」，於是安靜退回機器轉錄，官方稿白白不用。**這兩檔的 archive API 一律要帶 `&cb=<時間戳>`。** 與 iTunes 的 US 商店快取是同一類問題。
- **`web_fetch` 有約 104,700 字元的上限。** 長逐字稿會被截斷且不報錯——Latent Space 那集只取到 01:13:58／01:41:28（約 73%）。**取完要比對逐字稿末尾的時間戳與 `trackTimeMillis`**；不足就用 podfetch 的版本補齊末段，並在 `source` 據實標註兩個來源各涵蓋哪一段。

**B. 音檔轉錄（podfetch ＋ Gemini API，見第 2 節）** — 沒有官方逐字稿的節目一律走這條。iTunes Lookup 回傳的 `episodeUrl` 就是直接的 MP3 網址，**不需要 YouTube**。

All-In／**Prof G Markets**／Hard Fork／20VC／No Priors／Invest Like the Best／**Money Stuff**／**In Good Company**／**The Compound and Friends**／Odd Lots／**Forward Guidance**／Bloomberg Surveillance／The Market Huddle／**Masters in Business（新集數）**／**We Study Billionaires（TIP）**

> **Prof G Markets（2026-08-16 加入，取代 BG2）** 是 Vox Media 出品、Scott Galloway 與 Ed Elson 的市場節目，**週一至週五每日一集**（UTC 08:15 發布 ≒ 台北 16:15），平日約 30–35 分鐘由 Ed Elson 帶來賓拆解當日題材，**週一與部分專訪約 65–70 分鐘**由 Scott 加入。加它的理由是更新頻率與討論度——BG2 已掉到約每季一集。
> **與 Pivot 有主持人重疊（都有 Scott Galloway），與 Bloomberg／Compound／Unhedged 有題材重疊**，交叉觀察時注意不要在同一天重複同一件事。
> **語速尚未校準**：沿用全域 200 字/分，累積幾集後再決定要不要在 `shows.json` 補 `wpm`。
>
> **Money Stuff: The Podcast（2026-08-16 加入，取代 Business Breakdowns）** 是 Bloomberg Opinion 的 Matt Levine 與 Katie Greifeld，**每週五一集**、約 30 分鐘，談市場結構、證券法、ETF 與金融怪事，是同題材裡影響力最高的來源之一。**偶爾會發 `Re-Run:` 開頭的重播**（08-14 那集是 3 月訪談 Boaz Weinstein 的重播），遇到要在 `published` 與 `source` 標明原始播出日，處理方式同 Unhedged 的重播規則。
> **與 Odd Lots 同屬 Bloomberg**，題材偶有交集，交叉觀察比照 Compound 的處理。
>
> **Forward Guidance（2026-08-20 加入，取代 Sharp Tech）** 是 Blockworks 的總經節目，主持人 **Felix Jauvin**。**走 B 類**：集數頁（`blockworks.com/podcast/forwardguidance/<id>`）只有摘要與時間戳，**沒有逐字稿**，2026-08-20 實地確認過，不要浪費一次抓取去試。
> **主持人換過人**，舊集數與網路上的資料可能仍寫前任；`shows.json` 的 `hosts` 以節目頁的 Behind the Brand 欄位為準。
> **語速尚未校準**：沿用全域 200 字/分，累積幾集後再決定要不要在 `shows.json` 補 `wpm`。
> **與 Macro Voices／Bloomberg／Unhedged 題材重疊**（利率、聯準會、債市），交叉觀察時注意不要在同一天重複同一件事。
>
> **In Good Company** 是挪威主權基金 CEO Nicolai Tangen 訪談各大企業 CEO，約 25 分鐘，節奏比其他節目快很多。
>
> **The Compound and Friends** 是美股市場週評，與 Bloomberg／Market Huddle／Unhedged 題材有重疊，摘譯時注意不要在交叉觀察裡重複同一件事。

> **We Study Billionaires（TIP，2026-08-10 加入）** 是 The Investor's Podcast Network 的旗艦，**一週兩檔、其中一檔固定在週日**，這正是加它的原因——週一那一版涵蓋美東週六中午到週日中午，現有節目在這個窗口幾乎沒有供給（08-10 只有 2 集，而且是同一支預告）。
> **兩檔的性質不同**：週日是 William Green 的 **RWH（Richer, Wiser, Happier）**系列，訪談知名投資人與經理人，約 2 小時，偏投資哲學與決策品質；週四是 TIP 本編的個股內在價值拆解（Exor、Intuit、DLocal 這類），約 80 分鐘，個股拆解題材與 ILTB／Money Stuff 偶有交集，**交叉觀察時注意不要重複同一件事**。
> **語速尚未校準**：新加入時沿用全域 200 字/分，累積幾集後量測實際語速再決定要不要在 `shows.json` 補 `wpm`（同類的 ILTB 目前 `shows.json` 設定為 140，所以完整度一開始可能偏低，那是基準問題不是缺字）。
>
> Masters in Business 兩邊都在：`ritholtz.com` 的官方逐字稿晚 1–2 週，所以**當天一定是走 B**，等官方稿補上是之後補跑才用得到的東西。日常執行把它當 B 類處理即可。

**偵測新集數**用 iTunes Lookup API（不需 Chrome，回傳結構化 JSON）：

```
https://itunes.apple.com/lookup?id=<AppleID>&media=podcast&entity=podcastEpisode&limit=8&cb=<時間戳>
```

用 `web_fetch` 取得。每集看 `releaseDate`（**UTC**）、`trackName`、`trackTimeMillis`（毫秒）、`description`、`trackViewUrl`、`episodeUrl`。Bloomberg Surveillance 一天發多集，該檔用 `limit=20`。

> **`&cb=<時間戳>` 不是保險，是必要的（2026-08-15）。** iTunes 把回應綁在**確切的查詢字串**上快取，過期時同一個網址可以連續數天回同一份舊資料。這與 Substack `/api/v1/archive` 是同一類問題，處理方式也相同。`podfetch.py` 的 `itunes_lookup()` 已內建，走退援路徑手動查詢時要自己加。

**五個已知陷阱**：

- 回傳第一筆是節目本身（`"wrapperType":"track"`），其 `releaseDate` 是舊資料，**不要誤判為新集數**；真正的集數是 `"wrapperType":"podcastEpisode"`。
- **US 商店快取嚴重過期**（尤其 All-In），且 **limit 越小快取越舊**。**第一線解法是上面的 `&cb=<時間戳>`**——過期是綁在查詢字串上的，換任何一個變動參數就繞開。2026-08-15 實測：不帶 `cb` 時 All-In 與 Bloomberg 都停在 15 天前，帶了 `cb` 立刻拿到當日集數（完整數字與「引用快取實例要連查詢時點一起寫」這條維護紀律見 `MAINTENANCE.md` 第 7 節）。**若加了 `cb` 仍然可疑，才換商店，而且要用查詢參數形式 `&country=GB`——路徑前綴形式（`itunes.apple.com/gb/lookup`）在本環境回空白內容，已不可用**（2026-08-15 實測）。**這一條若漏掉，主路徑與退援路徑都會安靜漏抓主秀**——08-15 就這樣整整一天回報「沒有新集數」，實際有 10 集。
- **`web_fetch` 對 RSS／XML 一律回 `[binary data]`**，不要指望直接讀 feedUrl。
- **`lookup` 端點正常，但 `search` 端點透過 `web_fetch` 回空字串**（沙箱 bash 也連不到 iTunes）。要找新節目的 AppleID 時不能靠 `search`，改用 WebSearch，或直接從 Apple Podcasts 網址的 `id<數字>` 取。
- **節目層那筆的 `releaseDate` 可能落後好幾個月**，用它判斷節目是否停更會出錯。**一律看 `entity=podcastEpisode` 回傳的集數層日期。**

**各節目 AppleID 的唯一來源是 `~/.podfetch/shows.json`**（含 AppleID、節目名、主持人名單，Bloomberg 的 `limit: 20` 也在那裡）。走 iTunes 退援路徑需要 AppleID 時直接讀它——本檔不另抄一份，抄本會過期。

### 時間窗口與去重

**每天**（含週末）抓新發布的集數。**視窗以 `last_run_utc` 為準**（設計理由見 `MAINTENANCE.md` 第 4C 節第 1 項），往前重疊 30 分鐘、上限 168 小時（7 天）；**正常情況下大約是 24–26 小時，但那是結果不是設定**。重疊的代價是**相鄰兩天會重複命中同一集**。

**所以產檔前必須去重，而且是兩種去重：**

**① 跨日去重**：讀 `data/` 裡**最近幾份**日檔（視窗上限 168 小時，所以至少往回看七天；0 集日不產檔，不一定是昨天），比對 **`url`（含 `?i=<trackId>`）**，已收錄過的一律略過。**不要比日檔的 `title`**——那是子代理擬的中譯，同一集兩天會生出兩個標題。（2026-09-28 訂正：原寫「日期最大的那一份、比對 `url` 與 `title`」，與 `DIGEST-PROMPT.md` 第 2 步不一致。）**podfetch 主路徑與 iTunes 退援路徑都要做這件事。**

**② 同日同源去重（2026-08-10 新增）**：同一支音檔會被**同一天內的不同節目**推送。比對**當天 manifest 的原文 `title` 與 `durationMs`**——兩者都相同就是同一支，**只留一集**：

- 保留 `config.json` 的 `show_priority` 排比較前面的那一個節目，完整摘譯。
- 被略過的那一集**不另外寫一集**，改在保留那集的 `meta` 加一欄 `{"k":"同源推送","v":"同日亦推送於 {另一個節目名}"}`。**這一欄由主代理在第 4 步組檔時補上，不是子代理寫的**（2026-08-16 補指定執行者）——子代理讀不到本檔，任務卡的 `meta` 模板也只有「節目標題」「原始連結」兩欄；合併與否是第 1 步主代理的判斷，資訊只在它手上。**規則有了執行者才算數。**
- `episodeCount`、`index.json` 的 `shows`、**以及交叉觀察的「當日 ≥3 集」門檻（`anchors.per_episode.crosscut_min_episodes`）**，一律按**去重後**的集數計算。
- 在回報中列出被合併的集數。
- **走 iTunes 退援路徑時這一項做不了**（2026-08-16 補進本檔，原本只寫在排程 `SKILL.md`）——那天沒有 manifest，只有 iTunes 的 `trackName` 與 `trackTimeMillis`。**可以改用這兩個欄位比，但比不出來就算了、不要硬猜**，在回報中註明當天沒做同源檢查。（失敗方向的取捨同下：漏判只是重複，誤判會弄丟內容。）

> **為什麼要比 manifest 的原文欄位，而不是日檔的 `title`**：日檔標題是各集子代理各自擬的中譯，同一支音檔會生出兩個不同標題；`url` 也因為 feed 不同而不同。**08-10 那次，唯一能認出同源的兩個欄位（原文 `title` 都是 `"Introducing: Our Town"`、`durationMs` 都是 `113000`）剛好都不在比對範圍內**，於是同一支 113 秒預告佔滿了當天兩集。
>
> **這條規則的失敗方向要選對**：漏判（兩集都留）只是重複，誤判（把不同集數當成同源刪掉）會弄丟內容。所以**必須兩個欄位同時相同**才算，不要只比標題、也不要做模糊比對。

> **但「⚠︎ 待補」的佔位不算已收錄（2026-08-04 事故）。** 前一份裡某集的 `source` 若以 `⚠︎` 開頭（代表當時沒拿到全文，只寫了 500 字精簡摘要或空殼），而**這次拿得到完整逐字稿**，就要**重寫那一集**，不要當成重複而略過。
>
> 這個情境一定會發生，因為它是設計的一部分：podfetch 某集失敗時不會推進 `last_run_utc`，下次執行必定重抓同一集。若去重時一視同仁，補回來的完整逐字稿會被自己的去重規則擋掉，那集就永遠停在佔位狀態——**而且完全沒有徵兆**。
>
> 重寫時**只把完整摘譯寫進今天的草稿**，該集 `source` 註明「補 YYYY-MM-DD 那一版的 ⚠︎ 佔位」，並在回報中說明。**不要動舊日檔**——已發布的日檔受 publish 的不可改寫守衛保護（內容不同就 `exit 11`），舊檔那個佔位要處理就走 errata，不在日報這一輪做。`index.json` 的 `episodeCount`／`shows` 由 publish 從草稿算，也不必自己改。（2026-09-28 訂正：原寫「從舊檔移除、寫進今天的檔案（連同 `episodeCount` 與 `shows` 一併更新）」，照做必撞 `exit 11`。）

**允許「當日 0 集」**（週末常見）。此時**不要產生空檔案、不要動 `index.json`、不要產 Word 報告**，直接回報後結束。

**時區換算**：台北 ＝ UTC+8，「台北 7/31 全天」＝ `releaseDate` 落在 `2026-07-30T16:00:00Z` 至 `2026-07-31T15:59:59Z`。務必先換算再篩選，美東晚間發布的集數在台北會落到隔天，很容易算錯一天。

**檔名慣例**：`data/YYYY-MM-DD.json` 的日期是**執行當天**（台北），內容是該時點往前、`last_run_utc` 之後發布的集數（正常 24–26 小時，與第 1 節「時間窗口與去重」同一組數字）。**窗口的兩端都由 podfetch（01:00）決定，不是日報（03:00）**：起點是上次 `last_run_utc` 往前 30 分鐘、終點是 podfetch 本次的執行時刻。所以 `2026-08-14.json` 實際涵蓋的是 `2026-08-12T16:30Z → 2026-08-13T17:00Z`，換算台北是 **8/13 00:30 至 8/14 01:00、24.5 小時**——不是「8/13 01:00 至 8/14 03:00」。實際值一律看 manifest 的 `windowStartUtc`／`windowEndUtc`，補跑歷史某天時沿用同一慣例。

**注意窗口接縫**：**iTunes 退援路徑**的 26 小時窗口以每天固定同一時刻執行為前提，某天沒跑或延後跑就會在兩次窗口之間留下空隙（主路徑沒有這個問題，它以 `last_run_utc` 為準）。**但這個空隙通常不會真的掉集數**，因為真正決定「有哪幾集」的是 podfetch，而 podfetch 的視窗以 `last_run_utc` 為起點（上限 168 小時）、下次執行會自動往回補（見第 2 節）。

**會掉集數的有三種情況：（一）podfetch 也一起漏跑，而且中斷超過 168 小時；（二）同一集每天都 FAILED，約 168 小時後滑出視窗；（三）那天沒出現在 iTunes 查詢結果裡，起點卻已推進**（第三種由每日漏集對帳報出來；上限 2026-12-22 由 72 改為 168）（2026-11-25 補第二種：10-27～11-10 latentspace 五集就是這樣遺失的，處置見 `kb-core/scripts/podcast/DIGEST-PROMPT.md` 第 1 之一步）。 此外走 iTunes 退援路徑時沒有 `last_run_utc` 兜底，26 小時窗口就是硬邊界——**這種時候才需要手動把窗口往前延伸到接上前一份檔案為止**。補跑時一律回頭確認前一份檔案的實際涵蓋範圍，別假設它蓋滿整個日曆日。

---

## 2. 全文取得：本機 podfetch 管線（主要方式）

**元件**

| 項目 | 位置 |
|---|---|
| 主程式 | `~/kb-core/scripts/podcast/podfetch.py`（**零外部相依**，只用 Python 標準函式庫）<br>**2026-08-23 訂正**：本節四處寫的 `~/.podfetch/<某支程式>` 全部過期——程式 08-20 就搬進 kb-core 了，`~/.podfetch/` 現在只剩執行期狀態（key／state／log／cache）與兩個指回 kb-core 的 symlink。launchd 跑的也是 kb-core 那份。**08-22 的登記簿寫「當天全部改掉了」，而這一節沒有被改到。** |
| 設定 | `~/kb-core/scripts/podcast/config.json`、`~/kb-core/scripts/podcast/shows.json`（`~/.podfetch/` 底下同名的兩個是指過去的 symlink） |
| API key | `~/.podfetch/gemini.key`（權限 600，**絕不進 repo**） |
| 執行狀態 | `~/.podfetch/state.json`（`last_run_utc` ＋ 30 天內已處理的 trackId） |
| 段落快取 | `~/.podfetch/cache/`——額度用完中斷時，**已完成的段落留在這裡，下次執行直接沿用不重跑**。未完成的集數不寫進 `seen`、`last_run_utc` 也不推進，所以下次視窗仍涵蓋得到 |
| 紀錄 | `~/.podfetch/logs/YYYY-MM-DD.log` |
| 逐字稿輸出 | `~/podcast-transcripts/YYYY-MM-DD/`（**repo 外部**，須另外加為 Cowork 連線資料夾） |
| 健康檢查 | `~/kb-core/scripts/podcast/healthcheck.py`（對受檢系統唯讀；唯一會寫的是 `metrics.csv`，**那份 08-22 起只有一個實體檔、住在 kb-core**。見 `MAINTENANCE.md` 第 3 節） |
| 排程 | launchd `com.kenny.podfetch`，每天 **01:00** |

**流程**：iTunes 偵測 → 下載 MP3 → 切成 20 分鐘段 → 每段經 Files API 上傳後送 Gemini `generateContent` → 合併 → 字數檢查 → 寫出 `.md` 與 `manifest.json`。循序處理，六集約 30–45 分鐘。

**逐字稿格式**：YAML front matter（`show`／`showKey`／`title`／`released_utc`／`duration_ms`／`apple_url`／`source`／`segments`／`words`／`expected_words`／`words_per_minute`／`completeness`／`status`／`warnings`／`speaker_notes`／`timestamp_notes`），正文為 `[MM:SS] 講者姓名：內容`（超過一小時的部分是 `[H:MM:SS]`）。

> **`warnings`、`speaker_notes`、`timestamp_notes` 是三個不同維度，不要混為一談。**
>
> - `warnings` 決定 `status`：完整度、語速異常這類「內容可能缺漏」的問題。
> - **`speaker_notes` 不影響 `status`**：講者標記的可疑訊號。該集內容可能完全完整，只是發言歸屬不可靠。
> - **`timestamp_notes` 也不影響 `status`（2026-08-14 新增）**：時間軸的可疑訊號。內容可能完整、講者也對，只是**時間戳不可信**。
>
> 摘譯時**三個都要讀**。`speaker_notes` 有東西＝金句歸屬與「誰主張什麼」要靠上下文覆核；**`timestamp_notes` 有東西＝不要依時間戳切章節，改用主題轉換判定**。
>
> **前兩者曾經共用同一個欄位，導致完整度正常的集數被誤標為 `DEGRADED`（2026-08-07），已拆開；`timestamp_notes` 從一開始就獨立，理由相同。**

**講者姓名是這條管線最大的增值**。`shows.json` 預先寫入每檔節目的主持人名單，轉錄 prompt 要求 Gemini 用真名而非 `Speaker 1`／`Speaker 2`。跨節目交叉觀察因此能具體到人（「Chamath 主張 X，而 Kevin Muir 在同一議題上主張 Y」）。

### 品質指標怎麼讀

**podfetch 自己的四個設計（視窗算法、字數檢查、模型池、503 冷卻）已移到 `MAINTENANCE.md` 第 4C 節**——每日執行不執行 podfetch，只讀它的輸出。**動 `podfetch.py` 之前一定要先讀完那一節。** 這裡只留讀輸出時要懂的三件事：

- **完整度 ＝ 實際字數 ÷ 以該節目語速基準估出的期望字數，正常 ≈ 1.0。** 低於 55% 會先自動重試該段，仍不足才標 `DEGRADED`。
- **「超標」不會產生 warning。** 完整度 1.4 這種值本身不代表有問題：`status` 只看 `warnings`，而 warnings 有五個來源——字數低於門檻、段級語速偏離**本集中位數**、跳針剔除、整段複製、輸出截斷。**所以回報第 3 項講 `DEGRADED` 的原因時，語速基準不是候選答案**（它只決定分母，不決定 status）；真正要分辨的是跳針、整段複製、掉字、截斷這四種。
- **跳針**（同一 token 連續重複 20 次以上）在計字前就被剔除，剔除量記在 `warnings` 並標明集中在第幾段。**看到這則警告，跳針處的內容是缺的，不要當成有內容**——沒有這一步，完整度在這個失效態下會完全反向（08-08 實例：一行 28,122 個「I」讓完整度顯示成 3.36，實際只有 1.10）。

**`config.json` 現行值**：`segment_seconds: 1200`、`max_chunk_mb: 48`、`min_request_interval_seconds: 10`、`avoid_preview_models: true`、`flash_slots: 3`／`lite_slots: 3`、`max_output_tokens: 32768`、`default_window_hours: 48`、`max_lookback_hours: 168`、`missed_audit_days: 14`。

另有 `overload_cooldown_seconds: 300`（500／503 的冷卻秒數，語意見 `MAINTENANCE.md` 第 4C 節第 4 項）、`episode_budget_seconds: 3600`（單集牆鐘上限）、`run_budget_seconds: 6000`（整場執行上限）、`stale_feed_hours: 72`（0 集健全性對照門檻，見下）與 `prefer_lite: true`（模型池是否 Lite 優先）。**`prefer_lite` 與 `avoid_preview_models` 都是布林值，`healthcheck.py` 的數值比對抓不到**（2026-08-17 補上後者），改動時要自己確認 `config.json` 與本節一致。**連同下面兩個清單型設定，需要人工比對的一共四項。**

另有兩個**清單型**設定，內容不列在這裡（會過期），直接看檔案：

- `show_priority` — **有序陣列，有兩個用途**：①額度不足時的處理順序，All-In 最前，犧牲的是排在後面的邊際節目；②**同日同源去重時決定保留哪一集**（第 1 節）。**新增節目時要記得插進去。**
- `model_preference` — 模型輪替池的優先序。

> `healthcheck.py` 會比對上面**數值型**設定與 `config.json` 是否一致，專門抓「改了設定卻漏改 brief」；**清單型的那兩個它檢查不到**，改動時要自己確認。額度實測數據、模型選擇的來龍去脈見 `MAINTENANCE.md` 第 7 節。

**手動執行與排錯**

```
python3 ~/kb-core/scripts/podcast/podfetch.py   # 立即跑一次
tail -f ~/.podfetch/logs/$(date +%F).log     # 看進度
launchctl list | grep com.kenny.podfetch     # 確認排程存在
python3 ~/kb-core/scripts/podcast/healthcheck.py  # 一次跑完所有機械式檢查
```

`status` 三種值：`OK` 正常；`DEGRADED` 完整度不足，摘譯照做但要在 `source` 註明；`FAILED` 沒有逐字稿，**日報不收、不走退援**，下一輪 podfetch 會重抓（處置與「連續 FAILED 會滑出視窗而永久遺失」的升級規則見 `kb-core/scripts/podcast/DIGEST-PROMPT.md` 第 1 之一步；2026-11-25 訂正，原寫「走退援」，與 08-26 起 16 天的實際做法相反）。

### 讀不到當天目錄時的三段排查

**「當天沒有目錄」≠「podfetch 掛了」。** 0 集時 podfetch 正常結束但不建立當天目錄。依序排查，不要跳步：

1. **資料夾根本沒連線** → 先 `request_cowork_directory` 連上再重讀（見第 6 節；雲端工作階段見 `DIGEST-PROMPT.md` 第 0 步）。
2. **連上了但沒有今天的目錄** → 讀 `~/.podfetch/logs/<今天>.log`。停在異常處就是 podfetch 失效。
   > **不要再用 `state.json` 的 `last_run_utc` 判斷「podfetch 今天有沒有跑」（2026-08-16 起這個判準失效）。** 0 集那天 podfetch 正常執行但**刻意不推進**它，所以一個真 0 集的週末之後，那個值本來就會停在兩三天前。它現在的語意只有一個：**下次視窗的起點**。「今天有沒有跑」一律看日誌。

   > **看到 `沒有新集數。` 不可以就此收工——這一格在 2026-08-15 被證明會漏（見 `MAINTENANCE.md` 第 7 節）。** 該日誌行只代表「查詢結果裡沒有符合視窗的集數」，不代表查詢結果是新鮮的；iTunes 快取過期時，日誌與真正的 0 集日**一模一樣**。**必須做一次外部對照才能認定 0 集**：挑一檔高頻節目（Bloomberg `296237493`，幾乎每個交易日都發），用**帶 `&cb=<時間戳>`** 的 lookup 查一次，看它的最新集數是否落在本次視窗內。
   >
   > - 最新集數確實早於視窗起點 → **真的 0 集**，照常收工。
   > - 有集數落在視窗內卻沒被 podfetch 收到 → **假零集**。**處理方式是直接重跑 podfetch，不需要回捲 `last_run_utc`**（2026-08-16 更正：0 集已經不推進它了，視窗起點原地未動，重跑就會涵蓋同一段時間）。回報中明講救回幾集。**唯一還需要人工回捲的情況，是那天 podfetch 其實抓到了一些集數、只是漏掉另一些**——那時起點已經推進過，要回捲到前一次的值。
   >
   > 這個對照只花一次 `web_fetch`，而它防的是「整天集數無聲消失且無任何紀錄」。**週末與長假的真 0 集會通過這個對照，不會誤報。**
   >
   > **podfetch 自 2026-08-16 起也有兩道自己的防線，但它們不取代上面的外部對照。**
   > - **0 集健全性對照（零額外請求）**：`discover()` 除了視窗內的集數，另外回傳「全部現役節目所有集數裡最新的一筆時間」——用的是已經抓回來的資料，不發新請求。0 集那天若這個時間距今超過 `stale_feed_hours`（現為 72 小時），日誌會印三行 `!!` 開頭的警告。門檻取 72 小時的理由是清單裡有每個交易日都發的 Bloomberg，**「所有節目同時安靜三天以上」在現實中不會發生**；事故當天這個數字是 15 天，真 0 集日實測 0.6 天、長週末 1.9 天，都會通過。
   > - **0 集一律不推進 `last_run_utc`**：下次執行的視窗仍從同一個起點算，暫時性失效因此不會變成永久缺口。代價是真 0 集日會重複查詢一次，成本可忽略。
   >
   > **看到 `!!` 就直接當假零集處理；看不到 `!!` 也還是要做外部對照**——這道檢查只認得「所有節目同時安靜」這一種形態，換成單一節目的 AppleID 失效它就看不見了。
3. **今天的日誌根本不存在** → **先不要判定失效，這一格有陷阱**。日報跑在 03:00，若 podfetch 的執行時刻漂到 03:00 之後（例如 plist 被改成別的小時、或機器睡到天亮才補跑），當下「今天還沒有日誌」是必然的，看起來和真失效一模一樣。**此時去讀 `logs/` 裡最新那一份，看「視窗：」那些行的時間戳**（每次執行都會印一行「視窗：」，log 是按日期附加的，**不要只看第一行**——手動跑過一次就會把排程執行擠出檔案開頭，2026-08-10 修正）：若沒有任何一次落在 `01:0x`，就是時刻漂移而非失效，按下面的守衛處理並在回報中明講；若最新日誌是昨天且有正常的 `01:0x` 執行，那才比較像今天真的沒跑起來。兩種情況都要走 iTunes 退援把當天內容補齊，但**回報時要講對是哪一種**——講錯會讓使用者往錯的方向修。

### 時刻漂移守衛

**podfetch 日誌裡當天「視窗：」行的時間戳正常應為 `[01:00:0x]`（看全部執行、不要只看檔案第一行）。都不是的話，代表 podfetch 的實際執行時刻已經漂掉，日報有可能搶在它前面執行**——這種失效是安靜的：podfetch 本身完全正常，只有日報品質悄悄掉一級。

**成因有兩類，症狀完全相同**：(a) plist 的時刻值不對；(b) 機器睡著、launchd 醒來後才補跑。要在當日回報中明講，並依這個順序提示使用者排查（**三項都要看完**）：

1. `/usr/libexec/PlistBuddy -c "Print :StartCalendarInterval" ~/Library/LaunchAgents/com.kenny.podfetch.plist` — 應為 `Hour = 1, Minute = 0`。**先查這一項**：它最便宜、最確定，而且時間戳若剛好落在某個整點又只差一兩秒（例如 `[07:00:01]`），那正是 `StartCalendarInterval` 準時觸發的特徵，指向設定值而非喚醒失敗
2. `pmset -g custom` — AC Power 段的 `sleep` 應為 `0`（**這是主要保障**，插電時永不睡眠）
3. `pmset -g sched` — 應有 `wakepoweron at 0:55AM every day`（後備）

**三項都要看，不要查到一項就收手。** 兩類成因（設定值錯、機器睡著）會產生一模一樣的症狀，而且**先查到的那一項若已經被人改過，很容易把「修改後的狀態」誤讀成「修改前的證據」**。若 plist 正確而時間戳仍偏晚，才往喚醒方向查；環境設定全貌見 `MAINTENANCE.md` 第 9 節。

漏跑一天不會造成缺口：podfetch 視窗以 `last_run_utc` 為起點（上限 168 小時），下次執行會自動補回。

### 退援順序

**只有四層。**

1. **官方逐字稿**（第 1 節 A 類）— 永遠優先。**manifest 決定「有哪幾集」，不決定「用哪份全文」**：A 類節目即使 podfetch 已轉錄，仍要去抓官方稿，抓不到才退回 podfetch 版本，並據實填 `source`。

   > **超長節目的例外：片長超過 120 分鐘的 A 類節目直接用 podfetch 稿，不要抓官方稿（2026-08-11 新增）。** `web_fetch` 有約 104,700 字元的單次上限且**會靜默截斷**，兩小時以上的官方稿必然超出數倍，拼接要反覆抓取與比對接縫——**成本高、失敗模式安靜、而 podfetch 稿本來就已經在手上**。08-11 的 Acquired（273 分鐘、45,237 字、完整度 0.83）就是子代理自主做了這個判斷，判斷是對的，只是規格裡當時沒有這條路。**在 `source` 據實標明「因片長超過 120 分鐘未取官方稿」即可，不必在回報中另外解釋。**

   > **第 1 層的特例：FT 專用流程（Unhedged）。** 它不是另一層，只是取得方式特殊、且有專屬的失效檢查。
   >
   > **只能走 Chrome**（入口與選頁規則見第 1 節 A 類表格的 Unhedged 那一列）。**`ft.com` 已於 2026-08-06 進入本環境 `web_fetch` 的封鎖清單（回 HTTP 403 `URL is on blocklist`），那條路已死，不要再試。** **現行入口版本（站內搜尋＋選 `Transcript:` 頁）已在無人值守排程中走通**（09-24、09-26、10-01、10-03 四天，回執皆 `exit 0 @ pushed`；2026-10-03 訂正，原句寫「尚未在無人值守排程中跑過」，那是 08-17 的事實）。**但 12-10、12-12 兩輪 Chrome 擴充讀頁時跳出權限提示、無人核准而逾時，所以 12-12 起排程輪次不走這條路**，只在互動對話補跑。Chrome 這條路取得的內文長度逐集差異很大（08-08 為 45,181 字元、08-15 為 23,924 字元、10-03 約 21,987 字元）。**走通與否仍要每次在回報寫一句**（`DIGEST-PROMPT.md`「回報」那一節的必答項：每一檔 A 類節目官方稿走通與否）——失效只有這樣才累積得成證據。**字元數逐集差異很大，不要拿某一次的值當門檻**——判準是下一段的 5,000 字元下限與付費牆字串。仍要注意底下的 syndication cookie 是會安靜過期的依賴（見第 6 節）；**若卡在工具權限就直接退回下一層並在回報中明講，不要空等**。

   > **取到後必須檢查正文長度**，通常 5,000 字元以上；明顯偏短或出現 `Subscribe to unlock`／`Complete digital access` 即視為 FT 存取失效。**此時退回第 2 層（podfetch 逐字稿），不是跳到 YouTube**——Unhedged 是 B 類以外的節目但 podfetch 一樣有轉錄它。podfetch 也沒有才繼續往下，並明確告知使用者 FT 存取已失效。

2. **podfetch 逐字稿** — B 類節目的主要來源。
3. **YouTube 字幕** — 2026-08-02 起已知全面失效，只當最後手段，每集最多試 5 分鐘。**排程輪次不走**（同樣經 Chrome，讀頁要人核准，2026-12-12）。須為 Chrome 已登入 YouTube 的狀態，未登入就直接走下一層並告知，不要嘗試代為登入。操作要領見 `MAINTENANCE.md` 第 8 節。
4. **都拿不到** — 依節目說明＋WebSearch 公開報導寫約 500 字精簡摘要，`source` 標註「⚠︎ 全文摘譯待補」及原因，**該集 `quotes` 留空陣列**。若某集本來就在窗口邊緣且拿不到全文，寧可不收錄，並在交付訊息中明講這一集沒被涵蓋。

**絕對不要憑印象編造節目內容，也不要編造引述。沒有逐字稿就不寫金句。**

---

## 3. 內容規格

> **本節已降級（2026-08-21 失效橫幅）。** 篇幅層級、每集件數、受控詞表、字數定義一律以
> `kb-core/podcast/anchors.json` 為準；撰寫規則（含講者保守標記、時間軸判讀）以
> `kb-core/scripts/podcast/preamble.md` 為準；什麼算對的產出以 `kb-core/podcast/BRIEF.md` 為準。
> **本節先前抄了一份完整的分層表與十幾條寫作規則，那些抄本已於 2026-08-30 刪除**
> —— 同一條規則存在兩個地方，改到沒在跑的那一份不會有任何徵兆。

**原本只住在本節的兩條規則，2026-12-22 都已搬到執行者讀得到的地方**，這裡只留指路：

- **排序**：照 `kb-core/scripts/podcast/config.json` 的 `show_priority`，見 `DIGEST-PROMPT.md` 第 4 步。
- **寫作紀律**（辨識誤差校正、數字不四捨五入）：見 `kb-core/scripts/podcast/preamble.md` 第四之二節。

---

## 4. 網站資料格式

> **本節已降級（2026-08-21 失效橫幅）。** 日期檔與每集的完整欄位形狀以
> `kb-core/podcast/BRIEF.md` 第二節為準，實例一律看 `data/` 裡任何一天的真檔
> —— **那比手寫範例可靠，因為它不會過期**。本節先前那兩段 JSON 範例到 2026-08-30
> 已經缺了 `trackId`／`minutes`／`quotes[].original`／觀察點的 `due` 四個欄位，
> 而前三個都是發布閘門的必要輸入（**`minutes` 缺了會 FAIL，`trackId` 缺了金句閘門
> 會安靜判成 SKIPPED**），照著它做會做錯事。範例已於 08-30 刪除。
> 重播規則見 `anchors.reruns`；受控詞表見 `anchors.topics_vocabulary`
> （觀察點收錄標準隨 `anchors.observations` 於 2026-12-18 驗證機制退場移除）；配色、節目異動與除役色見 `anchors.shows_lifecycle`。

目錄結構（這一份還沒有第二個家，所以留著）：

```
podcast-knowledge-digest/
├── index.html                # 閱讀器（樣式與邏輯，內容不寫死在這裡）
├── data/
│   ├── index.json            # 日期清單（manifest）
│   ├── YYYY-MM-DD.json       # 每天一個檔
│   └── observations.json     # 舊觀察點帳本（2026-12-18 起凍結，不再更新）
├── robots.txt                # 全站 noindex
├── README.md                 # GitHub 門面（Public，改動系統時記得同步）
├── AGENT_BRIEF.md            # 本檔
├── MAINTENANCE.md            # 維護說明＋事故與決策檔案
└── .github/workflows/deploy.yml
```

**日報那一輪只寫一個東西**：草稿 `outbox/podcast/<date>.draft.json`（帳本 `data/observations.json` 2026-12-18 起凍結、不再寫）；
`data/YYYY-MM-DD.json` 與 `data/index.json`（`days` 由新到舊）**由 publish 從草稿寫**，日報自己寫會撞 `exit 11`
（2026-10-17 訂正：原文「每天要動三個檔」與第 5 節 09-17 的作廢橫幅、`DIGEST-PROMPT`「這一輪不做的事」直接衝突）。
**`index.html` 不要動。**

`chars` 由組檔時的 python 一律用這一行覆寫子代理填的值：

```python
ep["chars"] = len("".join(p for s in ep.get("sections") or [] for p in s.get("paragraphs") or []))
```

**不是為了精確，是為了讓所有集數用同一把尺** —— 自報值的誤差是 −38% 到 +81%。

---

## 5. 發布流程

> **本節已降級（2026-09-17 補上失效橫幅）。每天怎麼跑一律以
> `kb-core/scripts/podcast/DIGEST-PROMPT.md` 為準。**
>
> **這道橫幅遲到了，而遲到的代價是真的**：頂端那張表從 2026-08-21 起就寫著
> 「仍然權威的只有第 1／2／6／8 節」，**而第 3、4 節各自掛了橫幅、第 5 節一個字都沒有**。
> 於是從第 5 節開始讀的執行者看到的是一份**自洽的**發布流程，
> 而下面原本的第 1–2 點明文叫他「產生當日 `data/YYYY-MM-DD.json` 與更新後的
> `data/index.json`」「**寫入 `~/podcast-knowledge-digest/data/`**」——
> **那兩句現在是錯的**：日檔與索引是 `tools/publish.py` 從草稿寫的，
> 這一輪的產出只有 `~/outbox/podcast/<日期>.draft.json`（帳本 2026-12-18 起凍結）。
> **2026-09-17 那一輪就是照這兩句做的**，結果撞上 publish 的不可改寫守衛、
> 走了 `already-published` 那條路（回執仍 `exit 0`、commit 也對，
> **所以它在輸出上完全看不出來**）。
>
> **本節內部原本就自己打架**：第 4 點說 publish 掃的是 `~/outbox/podcast/`，
> 與第 1–2 點互斥。**而第 4 點是對的那一個。**
>
> 仍然有用的是第 3 點（Word 報告的腳本與參數）與第 5 點（上線驗證要帶 cache-buster），
> 那兩點沒有第二個家，所以留著。**但第 3 點是給「人工補轉 Word」用的參考，不是日報這一輪的步驟**——
> 日報不做 Word，平常由 launchd `com.kenny.kbdocx.podcast` 自動轉（2026-09-28 補註）。

1. ~~產生當日 `data/YYYY-MM-DD.json` 與更新後的 `data/index.json`。~~
   **（2026-09-17 作廢，見上方橫幅。）** 這一輪只交草稿到 `~/outbox/podcast/<日期>.draft.json`；
   日檔與 `index.json` 由 `tools/publish.py` 從草稿寫，**不要自己寫**。
2. ~~**寫入 `~/podcast-knowledge-digest/data/`**：連線資料夾用一般檔案工具（Write／Edit）即可。~~
   **（2026-09-17 作廢。）** 這一輪不用 Write 動 `data/` 的任何檔案
   （帳本 `data/observations.json` 原本是例外，2026-12-18 驗證機制退場後凍結）。
3. **Word 報告用腳本轉出，不由 LLM 重寫**（2026-08-08 起）：

   ```
   python3 ~/kb-core/tools/podcast_docx.py data/YYYY-MM-DD.json <暫存輸出資料夾>/節目知識庫-YYYY-MM-DD.docx
   ```

   相依 python-docx（沙箱：`pip install python-docx --break-system-packages`）。腳本會印出集數，要等於當日實際集數。**Word 檔不要放進 repo 目錄**——這個 repo 是 Public，放進去會被背景程式推上 GitHub。寫到暫存輸出資料夾再用 `present_files` 交付。
4. **不需手動 push**：launchd `com.kenny.kbpublish.podcast`（每 **60** 秒）掃 `~/outbox/podcast/`，驗過草稿之後自動 `git add`＋`commit`＋`push`，GitHub Actions 再部署到 Pages。從寫檔到生效約 2–4 分鐘。（**2026-08-23 訂正**：舊值 `com.kenny.dashpush` 每 180 秒，那支 08-20 已退場，見第 6 節。）
5. **驗證上線，一定要帶 cache-buster**：

   ```
   https://gundamnboy.github.io/podcast-knowledge-digest/data/index.json?cb=<YYYYMMDDHHMMSS>
   ```

   確認 `days[0].date` 是當天、**且 `updatedLabel` 是本次執行時間**。裸網址與 `raw.githubusercontent.com` 都會回舊快取（實測回到三天前），**只看日期會被騙**——2026-08-03 的 `auto-push.sh` 事故當天 `days[0].date` 早就是當天日期。

   若帶了 cache-buster 仍是舊內容，才是真的沒推上去。此時用唯讀方式確認推送鏈：`cat .git/refs/heads/main` 與 `cat .git/refs/remotes/origin/main` 是否同一雜湊、`tail .git/logs/refs/remotes/origin/main` 最後一筆 `update by push` 的時間戳。**這些是 `cat`／`tail`，不是 git 指令，安全。**

~~**寫不進 repo 時的退援（不要因此放棄當天產出）**：照常交付 Word 報告，並把 `data/YYYY-MM-DD.json` 與更新後的 `data/index.json` 一併交付，說明需要手動放進 repo 的 `data/` 目錄，其餘由背景程式完成。~~

> **（2026-09-17 作廢，與第 1–2 點同因。）** 上面這段**沒有編號**，所以本節橫幅初版列舉
> 「第 1–2 點作廢、第 3 與第 5 點仍有效」時把它整段漏掉了 —— **而它是同一條肇事指示**：
> 它同樣叫執行者產出 `data/YYYY-MM-DD.json` 與 `data/index.json`。
> **這是本節橫幅掛上去之後、由複驗子代理在同一天抓到的**：
> 橫幅擋住了有編號的那兩點，沒擋住它下面 30 行這段沒有編號的。
> **現在的做法**：寫不進 repo 不需要任何退援 —— 這一輪本來就只交草稿到
> `~/outbox/podcast/<日期>.draft.json`，日檔與索引由 `tools/publish.py` 寫。
> 草稿交不出去才是真的卡住，那時照 `DIGEST-PROMPT.md` 第 7 步的 `exit` 處置回報。

**重要操作禁忌**：不要跑任何 `git` 指令（含 `git status`），不論透過何種方式。跑 git 可能留下 `.git/index.lock` 擋住背景推送。只用 `cat`／`ls`／`grep` 等唯讀指令。

---

## 6. 基礎設施備忘（每日執行需要知道的部分）

> 完整的基礎設施文件（GitHub 設定、推送認證、電源設定的完整指令與決策、launchd 排錯）在 `MAINTENANCE.md` 第 4B、7、9 節。**本節只留每日執行會用到的。**
>
> （**2026-08-31 訂正**：本行原本寫「PAT 換發」。**這個 repo 沒有 PAT**——本機推送走 SSH，Pages 部署走 Actions 內建權限，兩條路徑都沒有需要輪替的 token，詳見 `MAINTENANCE.md` 第 4B 節「推送認證」。）

- **背景推送**：launchd **`com.kenny.kbpublish.podcast`** 每 **60** 秒掃 `~/outbox/podcast/`，
  把草稿驗過之後 `add`＋`commit`＋`push` 到 `~/podcast-knowledge-digest`，Actions 再部署到 Pages。
  **它曾靜默失效整整一天**，所以第 5 節的上線驗證不能省。
  > **2026-08-23 訂正：這裡原本寫的是 `com.kenny.dashpush` 每 180 秒。**
  > 那支在 2026-08-20 重建時就退場了（殘骸在 `chart-of-the-day/tools/_to_delete/`），
  > 九支 launchd 工作裡沒有它。**本節是失效橫幅明文保留的四塊權威之一，
  > 而它留著一支已退場的推送者留了三天** —— `MAIN.md` 的硬規矩在 08-21 就訂正過，
  > 沒有人回頭改這裡。**兩份規則同時存在時，改到沒在跑的那一份不會有任何徵兆。**
- **連線資料夾**：需要**四個**——`podcast-transcripts`（讀逐字稿）、`kb-core`（讀規格與程式）、
  `outbox`（寫草稿到 `outbox/podcast/`）、`podcast-knowledge-digest`（讀前幾天日檔做跨日去重；日檔與索引由 publish 寫）。
  **連線不保證跨工作階段留存**，失敗的樣子和「podfetch 沒跑」一模一樣。**讀不到就先自己連**：
  `mcp__cowork__request_cowork_directory`，無人值守下實測不會跳核准對話框。
  **這只適用於本機 Cowork**；雲端工作階段連到 Mac 時資料夾走 `mcp__remote-devices__device_*`，
  兩種環境怎麼認、各用什麼，權威在 `kb-core/scripts/podcast/DIGEST-PROMPT.md` 第 0 步的表（2026-09-28 補註）。
  > **2026-08-23 訂正：這裡原本寫「三個」而且清單是錯的** —— 少了 `kb-core` 與 `outbox`
  > （每天真正要用的兩個），多了 `~/.podfetch`（現在只剩執行期狀態，日常執行用不到，
  > 而且**它在沙箱裡本來就掛不上**）。照舊版連，會少連兩個關鍵資料夾。
  > 權威在 `kb-core/scripts/podcast/DIGEST-PROMPT.md` 第 0 步。
- **逐字稿輸出（`~/podcast-transcripts/`）刻意放在 repo 外部**：Public repo ＋ 付費來源全文 ＝ 著作權問題。**不要移進 repo，加 `.gitignore` 也不行。**
- **FT 存取靠一張會安靜過期的 syndication cookie**（Chrome 未登入 FT；**排程輪次不走 Chrome**，這條只在互動補跑時相關，2026-12-12）。每次處理 FT 內容都要驗證正文長度（見第 2 節退援第 1 層底下的 FT 特例）；失效就退回第 2 層 podfetch 並在回報中明講。
- **YouTube 退援層需要 Chrome 已登入**（**排程輪次不走**，2026-12-12）。發現未登入就走下一層並告知，不要代為輸入帳密。
- **時刻漂移時不要盲目跑 `fix-schedule.sh`**——先照第 2 節「時刻漂移守衛」三項確認成因（設定值錯與機器睡著症狀相同），修錯邊會變成假性修復。

---

## 7. 合規與語氣

- 全站 `robots.txt` 與 `<meta name="robots" content="noindex, nofollow">`，定位為個人知識管理站，不做公開發行。
- **每集保留來源標註與原文連結**，鼓勵前往原始節目收聽。
- 摘譯為濃縮中譯、非逐字轉載；付費來源（FT、Bloomberg 等）尤其只做重點濃縮並附連結。
- 語氣：繁體中文（台灣慣用語）、專業財經研究腔、全形標點；有觀點但中立，明確標示非投資建議。

---

## 8. 變更紀錄（CHANGELOG）

### 2026-12-22

- **全檔與 kb-core 對齊一批**：第 0 節「沒有任何集數會遺失」、第 1 節 A 類例外、第 2 節 warnings 來源、第 3 節兩條規則搬家（排序→DIGEST、寫作紀律→preamble）、「與 Odd Lots 同屬 Bloomberg」由 Forward Guidance 段移回 Money Stuff 段。
- **第 1 節視窗與去重四處、第 2 節 `config.json` 現行值與漏跑說明**：podfetch 視窗上限由 72 改為 168 小時（7 天），跨日去重往回看的天數隨之改為七天；來歷見 `MAINTENANCE.md` 第 12 節 12-22 列。12-18 那場條目已歸檔至 `MAINTENANCE.md` 第 11 節。

> **維護規則（不要刪這段）**：本檔改動都要在本節加一筆。**排程（雲端「Podcast daily 0300」）2026-10-17 起是指標式 prompt，只叫執行者讀 `kb-core/scripts/podcast/DIGEST-PROMPT.md`，跟本檔沒有同步關係**（同日訂正：原文寫本檔與排程 SKILL.md「一組兩份」，與檔頭橫幅矛盾）。**事故經過寫進 `MAINTENANCE.md` 第 7 節，不要寫進這裡**——本節只記「改了什麼、為什麼改」。日期由新到舊。
> 2026-08-09 發現這條規則在 08-08 隨紀錄被搬進 MAINTENANCE 第 7 節後，**brief 本體整整一天沒有任何一句要求雙邊同步**——而 08-04 的 SKILL.md 整份覆寫事故正是這類漏抄造成的。**歸檔時要分辨哪些是紀錄、哪些是規則；規則不跟著走。**
>
> **更早的變更紀錄已歸檔至 `MAINTENANCE.md` 第 11 節。**
> 本節只保留**最近一場**維護的條目——讀本檔的執行者不需要歷史。
> 歸檔規則：每次維護開工時，先把**不屬於本場**的條目整段移到 `MAINTENANCE.md` 第 11 節（由新到舊插在最前），同日的前幾場用「（同日第 N 批 · 主題）」分隔。
> **單位是「一場」不是「一天」（2026-08-17 ② 訂正）**：一天跑兩場以上已是常態（08-16 有六場、08-17 有五場），照日期比會讓同日前一場的條目躲過歸檔，**本節於是只增不減**。場次數以 `MAINTENANCE.md` 第 12 節登記簿的列數為準，不要在這裡另記一個會過期的數字。