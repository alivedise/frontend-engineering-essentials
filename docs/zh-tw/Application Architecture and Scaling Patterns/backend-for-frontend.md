---
id: 1905
title: "Backend-for-Frontend（BFF）與 API 邊界"
state: draft
slug: backend-for-frontend
---

# [FEE-1905] Backend-for-Frontend（BFF）與 API 邊界

:::info
SoundCloud 的官方應用與第三方用戶端曾經共用同一套公開 API。每新增一個端點，團隊都要多花工夫確認它夠通用、所有用戶端都能用；這樣做出來的端點粒度很細，用戶端連渲染簡單的畫面都要發出大量 HTTP 請求。團隊的解法是為不同的前端建立不同的後端，web 技術主管 Nick Fisher 把這個設計命名為 BFF。到 2021 年，SoundCloud 運作數十個 BFF，合計每小時處理數億請求，官方回顧同時記錄了效益與問題。美團、網易雲音樂、閒魚另外公開了三種變體。本文要回答的實務問題是：用戶端與服務之間負責組裝和轉換資料的那一層，由誰擁有、在哪裡執行？模式的代價與業界採用現況各有專節，後者包含兩個從 BFF 轉向 GraphQL federation 的具名案例。
:::

## 背景

這個模式源自 SoundCloud 對單一公開 API 的反省，官方說法是始於 2013 年。Phil Calçado 在 2015 年的文章記錄了先前的困擾：每次新增東西，團隊都要花很多時間確認端點沒有為某個應用過度特化；這樣做出來的細粒度端點，讓最簡單的畫面也需要大量 HTTP 請求。最初的構想是為不同的前端建立不同的後端，由打造用戶端的團隊擁有自己的 API，不必與其他團隊協調就能推進。SoundCloud 2021 年的官方回顧記錄了這個模式擴大規模後的樣子，也寫下它在哪些地方造成麻煩。

2019 年 12 月到 2022 年 12 月之間，三個大型中國團隊各自公開了變體。美團選擇由後端擁有的 BFF，並把 GraphQL 移到其中較低的一層。網易雲音樂讓前端工程師透過低程式碼（low-code）的 GraphQL 平台自行產出資料介面。閒魚讓用戶端工程師直接用 FaaS（Functions as a Service，伺服器端程式碼以單一函式為單位，部署並執行在代管平台上）撰寫伺服器端這一層。本文決策表的採用判準，則來自 Sam Newman 的模式文章。

## 視覺對比

這個模式的核心在於組裝與轉換資料的那一層放在哪裡、由哪個團隊撰寫。四個具名系統的答案各不相同：

| 系統 | 由誰撰寫這一層 | 採用的形式 | 文件記載的動機 | 文件記載的代價 |
| --- | --- | --- | --- | --- |
| SoundCloud | 各團隊提交變更，由 Core team 審查並批准（2021 年的做法） | 數十個 BFF，各自支撐一套專用 API，例如 Android 與 iOS 共用的 Mobile API | 單一公開 API 讓端點過於通用，用戶端請求數量倍增 | 功能整合邏輯可能在各 BFF 之間重複，實作彼此分歧 |
| 美團 | 後端工程師 | 由 metadata（描述邏輯單元之間關係的結構化設定）驅動的後端 BFF，GraphQL 位於較低層 | API 隨展示場景暴增，支撐能力只隨人力線性成長 | 原生 GraphQL 的概念帶來與業務無關的學習成本，因此加一層執行引擎把它們藏起來 |
| 網易雲音樂 | 大前端（網頁與原生用戶端開發的統稱）工程師自助完成 | 低程式碼的 GraphQL 資料組裝平台 | 改一個頁面欄位就要伺服器端評估與排程 | GraphQL 不在前端工程師原有的知識範圍內，上手有一定學習成本；團隊用低程式碼編輯器來降低 |
| 閒魚 | 用戶端工程師 | 用 Dart 寫的 FaaS 函式，與 Android、iOS 程式碼使用同一種語言 | 各角色之間大量協同，拖低整體研發效率 | FaaS 除錯只能依靠平台日誌，問題定位、壓測等維運工作也跟著轉移 |

## 範例

SoundCloud 的回顧具體說明了為什麼一套共用 API 無法同時服務兩種主要用戶端：行動用戶端偏好內嵌大量實體的大回應，以減少請求次數；web 前端偏好細粒度回應，再動態補上其他資料。分開的 BFF 就是把這個差異寫進程式碼。下面的程式碼是為了說明機制而虛構的，並非 SoundCloud 的程式碼；兩個 BFF 呼叫相同的下游服務，再各自調整成自己用戶端要的回應形狀。

```js
// mobile-bff/routes/track-page.js
// One request; user and comments embedded, per the mobile preference
// for large responses with embedded entities.
app.get('/track-page/:id', async (req, res) => {
  const track = await tracks.get(req.params.id);
  const [user, comments] = await Promise.all([
    users.get(track.userId),
    comments.listFor(track.id, { limit: 20 }),
  ]);
  res.json({ track, user, comments });
});

// web-bff/routes/track-page.js
// Finer-grained response; the web client augments dynamically
// with follow-up calls only for the panels it renders.
app.get('/track-page/:id', async (req, res) => {
  const track = await tracks.get(req.params.id);
  res.json({
    track: { id: track.id, title: track.title, streamUrl: track.streamUrl },
    userId: track.userId,
    commentsUrl: `/tracks/${track.id}/comments`,
  });
});
```

同一條路由在兩個 BFF 上產生不同的酬載：

```jsonc
// GET mobile-bff/track-page/91 -> one round trip, everything embedded
{ "track": { "id": 91, "title": "…", "streamUrl": "…", "userId": 7 },
  "user": { "id": 7, "name": "…", "avatarUrl": "…" },
  "comments": [ { "id": 501, "body": "…" }, { "id": 502, "body": "…" } ] }

// GET web-bff/track-page/91 -> minimal payload plus URLs for augmentation
{ "track": { "id": 91, "title": "…", "streamUrl": "…" },
  "userId": 7,
  "commentsUrl": "/tracks/91/comments" }
```

如果打造用戶端的團隊也擁有自己的 BFF，改變任一種回應形狀都只需要一個團隊決定，這正是此模式當初要消除的協調成本。不過，有了 BFF 並不會自動得到這種所有權：到 2021 年，SoundCloud 的 BFF 採用 inner source 模式，各團隊提交的變更要由 Core team 審查並批准。

## 最佳實踐

- **必須（MUST）** 先決定由誰負責這一層，再選變體。美團否決由前端擁有的 BFF，因為它需要大量前端人力與完善的前端基礎設施，最後選了後端 BFF；閒魚的用戶端工程師能寫 FaaS 層，是因為 Android、iOS、FaaS 都使用 Dart。
- **必須（MUST）** 依體驗決定 BFF 的數量。Newman 引用的準則是「一種體驗一個 BFF」：iOS 與 Android 的體驗非常相近時，共用一個 BFF 比較說得過去；兩者差異很大時，分開比較合理。
- **禁止（MUST NOT）** 向用戶端團隊承諾完全自治。SoundCloud 自己的回顧稱這個想法是幻覺：BFF 位於兩個世界的交會處，需要前後端工程師密切合作。
- **應該（SHOULD）** 在只有 web UI 的應用上略過這個模式，除非伺服器端需要大量聚合。這是 Newman 為這種情況劃出的界線。
- **應該（SHOULD）** 在下游服務數量多的時候把 BFF 納入規劃。Newman 認為此時 BFF 可能不可或缺，因為聚合多個下游呼叫的需求會大幅增加。
- **應該（SHOULD）** 容忍 BFF 之間的重複邏輯，等到要實作第三次時，再抽成共享程式庫或新的下游服務。這是 Newman 的經驗法則。
- **可以（MAY）** 把 GraphQL 藏在 BFF 自己的開發模式後面，不必讓每位開發者都接觸它的概念。美團用一層執行引擎做到這件事，並回報整套新架構讓展示邏輯複用超過 50%、效率提升 1 倍以上。
- **可以（MAY）** 把 BFF 做成低程式碼的自助平台。網易雲音樂的大前端在約半年內用自家平台產出 160 多個資料介面。團隊選擇 GraphQL，沒有採用 NodeJS 加 FaaS，原因之一是 NodeJS 對原生用戶端工程師是一門全新的語言，GraphQL 則只需要學會它的查詢語法。

## 邊界：BFF 還是 API Gateway？

Newman 拿來對照 BFF 的是通用 API 後端（general-purpose API backend），他的頁面目錄也把它稱為「The General-Purpose API Gateway」。他記錄了這一層的毛病：它承擔多重責任，工作量大到需要成立專職團隊；前端團隊要改東西，就得和另一個團隊交涉；這一層最後變成不聚焦任何業務領域的 middleware。

他的描述可以整理成兩條判別標準。範圍：一個 BFF 只服務一種使用者體驗，並與它緊密耦合。所有權：BFF 通常由打造該介面的同一個團隊維護。如果一個 gateway 服務所有用戶端，又屬於另一個團隊，那麼不管它做了多少聚合，兩條都不符合。

SoundCloud 的界線畫得不一樣。它的回顧把這個模式描述成多個專用的 API gateway，每種裝置或介面類型各一個；它的 BFF 也負責限流、身分驗證、標頭清理、快取控制等 gateway 職責。所以光看「gateway」這個名稱無法判斷，要看這一層服務幾種體驗、變更由誰批准。

## 代價

前面各節談的是效益，這一節集中說明成本。四項成本都有具名出處。

- **多一個網路跳點的延遲**：微軟 Azure 架構中心把延遲列入這個模式的考量：用戶端不再直接連到服務，新增的服務會多出一個網路跳點。Newman 補充了環境背景：BFF 常用在微服務環境，這種環境的網路呼叫本來就多，對延遲非常敏感。
- **多一個服務的完整生命週期**：同一份微軟文件指出，維護與部署更多服務會增加維運負擔，因為每個服務都有自己的生命週期、部署與維護需求、安全需求。Newman 也說明了自己會重新考慮的條件：部署額外服務的成本很高時。
- **跨 BFF 重複**：SoundCloud 記錄了實際發生的情形（見「失敗模式」）；微軟則指出，程式碼重複是這個模式很可能出現的結果，要和更貼合各用戶端的體驗一起權衡。Marmelab 的 François Zaninotto 同樣列出跨 BFF 重複的風險。
- **攻擊面與組織成本**：Zaninotto 指出，每多一個 BFF，系統整體的攻擊面就更大；他也點名額外負擔不划算的情況：單一前端的應用、簡單的 CRUD 應用、小團隊。組織成本在美團的選型紀錄裡很具體：由前端擁有的 BFF 需要大量前端人力與完善的前端基礎設施，因此美團否決這個變體，改選後端 BFF。

## 決策表

每一列都對應到具名的來源。第一列是完全不建 BFF 的選項。

| 你的情況 | 建議 | 代價與限制 | 依據 |
| --- | --- | --- | --- |
| 只有 web 應用，聚合需求不大 | 不建 BFF | 組裝邏輯留在現有的伺服器；少一個要部署和維運的服務 | Newman 的採用界線 |
| 每個畫面背後都有許多下游微服務 | 建 BFF；聚合需求可能讓它不可或缺 | 要部署、維護、監控的服務變多 | Newman；SoundCloud 運作數十個 BFF，每小時處理數億請求 |
| iOS 與 Android 的體驗幾乎相同 | 共用一個行動 BFF | 只在體驗維持相近時成立；差異變大就該分開 | Newman；SoundCloud 的 Mobile API 同時服務兩個平台 |
| 各用戶端要的回應形狀明顯不同 | 每種體驗各一個 BFF | 功能整合邏輯可能跨 BFF 重複，需要遵守「第三次才抽取」的紀律 | SoundCloud：行動端要內嵌實體，web 要細粒度回應 |
| 展示場景不斷增加，人力以後端為主，前端基礎設施不成熟 | 由後端擁有的 BFF；可考慮在原生 GraphQL 之上加一層 metadata 驅動的架構 | 組裝層仍由後端工程師負責，metadata 這一層也要自己建 | 美團 |
| 前端改頁面欄位時，總要等伺服器端排程 | 為大前端建立自助的 GraphQL BFF 平台 | 平台要投入資源建設，GraphQL 仍有一定學習成本 | 網易雲音樂 |
| 用戶端工程師能負責伺服器端程式碼，組織也有 FaaS 平台 | 由用戶端工程師撰寫 FaaS 層，各端統一語言 | 除錯與維運工作會轉移到 FaaS 層；30% 效率提升是閒魚自己的說法 | 閒魚，宣稱在 Flutter 雙端統一之上再提升 30% 效率 |
| 已使用有伺服器端路由的 meta-framework（Next.js，或 React Router 的 framework mode） | 把 BFF 放在框架的路由層，不另外部署服務 | Next.js 說明其後端能力無法完整取代後端 | Next.js 指南；Remix v2 的 BFF 指南（其直接後繼者是 React Router v7） |
| 已使用 GraphQL，且有前端專屬的 resolver | 重新評估是否需要獨立的 BFF；微軟的指引說此時它可能不會增加價值 | Federation 需要團隊維護 gateway 與 registry，還要有開發者工具與 schema 治理 | 微軟的模式指引；Netflix 的 federation 演講 |
| BFF 數量多，重複定義領域模型，又跟不上領域服務的變化 | 考慮轉向聯邦化的圖（federated graph） | 領域邊界、共用型別、限流會成為新的問題 | Toast |

## 失敗模式

SoundCloud 的回顧是本文了解這個模式在大規模下如何出問題的主要依據。其中兩個問題適用於多數變體。

第一是跨 BFF 重複。如果 BFF 後面直接就是只做 CRUD 的小型微服務，功能整合邏輯往往會落在 BFF 裡，重複好幾次，而且實作彼此分歧、不一致。SoundCloud 指出，對於只能在資料整合處套用的授權規則，這個問題尤其嚴重。Newman 的模式文章給了可行的規則：接受 BFF 之間的重複，等到同一件事要實作第三次時才建立抽象，抽成共享程式庫或新的下游服務。

第二是自治的幻覺。SoundCloud 把自治列為 BFF 的主要優點，但 2021 年的回顧也說，用戶端開發者完全自治只是幻覺，因為 BFF 位於兩個世界的交會處。不論採用哪種變體，都應該把持續與下游團隊合作納入規劃。

中國團隊的變體指出第三個問題：低估這一層的技術對撰寫者的要求。美團發現，Schema、RuntimeWiring 這類原生 GraphQL 概念會帶來與業務領域無關的學習成本，於是在上面加一層執行引擎把它們藏起來。網易雲音樂發現，大部分大前端工程師沒有伺服器端開發經驗，學 GraphQL 也要花一些時間，於是用低程式碼平台同時處理這兩件事。選擇 BFF 的技術時，先確認學習與維運成本由誰承擔、平台能不能吸收，再擴大這一層的規模。

## 業界採用現況

先交代證據狀態：2026 年 12 月搜尋時，沒有找到公開的 BFF 採用率量化調查。因此，本節只能根據四類間接證據做定性判斷。

- **技術雷達最後一次收錄是 2016 年**：ThoughtWorks 在 2015 年 11 月與 2016 年 4 月把 BFF 評為 Trial。頁面的存檔聲明說，最近幾期出現過的條目很可能仍然適用；更早的條目則可能已不再適用，今天的評估也可能不同。2016 年的條目屬於後者，所以無法用來證明這個模式現在的地位是高是低。
- **Meta-framework 把這項能力內建進來**：Next.js 的文件說明如何用 Route Handlers 與 proxy 支援「Backend for Frontend」模式，同時註明限制：這些能力作為 API 層使用，無法完整取代後端。Remix v2 的指南把框架伺服器描述成 BFF，負責把 web 應用連到它需要的服務；指南也說，成熟的應用沒有理由只為了 Remix 的好處，就把 Ruby、Elixir、PHP 後端搬過來。Remix v2 現已終止維護，並指明 React Router v7 是直接後繼者；React Router 的 framework mode 保留了在伺服器端執行的 `loader` 函式。在這些框架上，團隊可以寫出 BFF 層，卻不必另外部署一個叫 BFF 的服務，所以只計算 BFF 服務的數量會漏掉它們。
- **有具名團隊從 BFF 轉向聯邦化的圖**：Toast 在 2025 年的工程文章中說，它的每個單頁應用原本都有自己的 BFF。前端團隊得在 GraphQL schema 裡重複定義 REST 的領域模型，每個團隊多一個服務要維護，有些 BFF 也沒有跟上領域服務的變化。Toast 後來轉向 GraphQL federation，撰文時餐廳管理後台背後約有 60 個 subgraph。提供 federation 產品的 Apollo 也用類似的說法摘要兩位 Walmart 工程師的演講：從 BFF 架構轉向聯邦化的圖，讓 Walmart 避免資料重複，整個電商技術堆疊也已切換到新平台。Netflix 在 2020 年的 QCon 演講則是從不同的起點走到同一個方向：它的 API gateway 變成「新的單體」，圖大到沒有任何一個人能理解全貌，federation 於是拆開實作，同時保留單一的統一 API。這項工作從內部的 Netflix Studio 應用開始，當時消費者端應用還在試驗階段。這場演講不能證明 Netflix 不用 BFF；Zaninotto 的文章就把 Netflix 列為知名的 BFF 使用者。
- **具名的不採用理由**：Zaninotto 認為，對單一前端的應用、簡單的 CRUD 應用、小團隊來說，這個模式是大材小用；後端 API 已經支援選取與內嵌關聯資料時，效益可能也很有限。微軟指出，各介面對後端發出相同或相似的請求，或只有一個介面與後端互動時，這個模式可能不適合。Newman 為純 web 應用劃出的界線也指向同一個方向。

定性結論：本文中獨立部署 BFF 的案例，都來自下游服務多、用戶端多，或前端團隊多的組織。只有單一介面時，這個需求可能不存在；需求存在時，也可以由 meta-framework 的伺服器端路由或聯邦化的圖來滿足。本文沒有找到採用率的量化數據，因此既無法支持「業界已普遍採用 BFF」，也無法支持「業界已放棄 BFF」。

## 延伸閱讀

- [微前端架構](/zh-tw/508)
- [伺服器狀態與資料同步](/zh-tw/604)

## 參考資料

- Phil Calçado, "The Back-end for Front-end Pattern (BFF)," philcalcado.com (2015). https://philcalcado.com/2015/09/18/the_back_end_for_front_end_pattern_bff.html
- SoundCloud, "Service Architecture at SoundCloud — Part 1: Backends for Frontends," SoundCloud Backstage Blog (2021). https://developers.soundcloud.com/blog/service-architecture-1/
- 美團技術團隊, "GraphQL及元數據驅動架構在後端BFF中的實踐," 美團技術博客 (2021). https://tech.meituan.com/2021/05/06/BFF-GraphQL.html
- 網易雲音樂技術團隊, "基於 GraphQL 的雲音樂 BFF 建設實踐," SegmentFault (2022). https://segmentfault.com/a/1190000043184277
- 閒魚技術, "閒魚架構如何一招提效30%？Flutter+Serverless 研發實踐公開," 阿里雲開發者社區 (2019). https://developer.aliyun.com/article/740787
- Sam Newman, "Backends For Frontends," samnewman.io (2015). https://samnewman.io/patterns/architectural/bff/
- Microsoft Azure Architecture Center, "Backends for Frontends Pattern" (2025). https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends
- François Zaninotto, "Do you need a Backend For Frontend?," Marmelab blog (2025). https://marmelab.com/blog/2025/10/01/do-you-need-a-backend-for-frontend.html
- Ruben Cagnie, "Navigating the GraphQL Evolution at Toast: From BFFs to Federation," Toast Technology (2025). https://technology.toasttab.com/entry/navigating-the-graphql-evolution-at-toast-from-bffs-to-federation/
- Apollo, "Walmart's GraphQL Journey," GraphQL Summit 2022 tutorial. https://www.apollographql.com/tutorials/summit-2022/07-walmart-and-graphql
- ThoughtWorks Technology Radar, "BFF - Backend for Frontends." https://www.thoughtworks.com/radar/techniques/bff-backend-for-frontends
- Next.js Docs, "How to use Next.js as a backend for your frontend." https://nextjs.org/docs/app/guides/backend-for-frontend
- Remix v2 Docs (end-of-life), "Backend For Your Frontend." https://v2.remix.run/docs/guides/bff/
- React Router Docs, "Data Loading" (Framework Mode). https://reactrouter.com/start/framework/data-loading
- Jennifer Shin and Stephen Spalding, "How Netflix Scales its API with GraphQL Federation," QCon Plus talk, InfoQ (2020). https://www.infoq.com/presentations/netflix-api-graphql-federation/
