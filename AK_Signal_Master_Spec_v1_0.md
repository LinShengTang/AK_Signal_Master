# AK_Signal_Master_Spec_v1.0
## Ch6 Signal｜題材判斷與選題系統

**文件定位：** Ch6 Signal 教材與工具開發母規格
**對應章節：** AK v7 Chapter 6 Signal
**版本日期：** 2026-05-19
**狀態：** 第一版草稿，可直接進入 HTML Manual 製作
**source_claim_level 主體：** practical_inference / first_party_framework（無需大型 Evidence Research）

---

## ① Signal Executive Summary

1. Signal 是選題的上游判斷層，不是靈感系統，不是爆款公式。它回答的問題只有一個：這個題材值得做嗎？
2. Signal 必須對應 Strategy。一個題材有多少搜尋量不重要，重要的是它是否服務你定義的受眾、是否能接上你的轉化路徑。
3. 熱門話題不等於 Signal。熱門話題是市場的噪音，不是你的受眾需求。
4. Signal 有強弱之分。單一留言是弱訊號，多個私訊問同一問題是強訊號，搜尋字詞 + 留言 + 私訊同時出現是最強訊號。
5. Signal 必須能轉成執行。無法變成 Hook、寫成 Script、接上 CTA 的 Signal，只是一個想法，不是可執行的選題。
6. DM Signal 是最高品質的 Signal。願意私訊的人已通過信任門檻，他們問的問題代表最真實的購買前障礙。
7. Performance 是 Signal 的驗證迴路。每支影片發布後的數據，是判斷這個 Signal 是否真實成立的唯一客觀依據。
8. Signal 系統不需要複雜工具。一個清單、一個判斷框架、一個決策欄位，就夠了。
9. 不是所有 Signal 都要立刻做。有些需要觀察，有些需要等待，有些直接捨棄。判斷力比收集速度更重要。
10. Signal 是動態的，不是靜態資料庫。上週的強訊號可能這週已過時。Signal 系統需要定期更新。

---

## ② Signal Definition

### 一句話定義
Signal 是來自受眾、市場或數據的具體訊息，用來判斷一個題材是否值得製作成內容。

### 白話定義
你每天都會接收到大量資訊——留言、私訊、搜尋趨勢、競品爆文、平台數據。Signal 系統的任務是在這些資訊裡分辨哪些是真實的受眾需求，哪些只是背景噪音。

### 工具化公式
```
Signal = 來源可信 × 受眾對應 × Strategy 對齊 × 可執行性
```
四個條件缺一個，這個 Signal 就不值得進入內容生產。

```
source_claim_level: practical_inference
framework_origin: first_party_framework
```

### 不該怎麼定義
```
❌ Signal 不是「我覺得這個有趣」
❌ Signal 不是「這個話題現在很熱」
❌ Signal 不是「競品這支影片爆了」
❌ Signal 不是「搜尋量很高」
❌ Signal 不是「我想分享這個」
```

---

## ③ Signal vs Noise

| | Signal | Noise |
|---|---|---|
| **來源** | 受眾的真實行為（問、搜、私訊、留言）| 市場的表面現象（熱搜、爆文、趨勢）|
| **重複性** | 多個來源重複出現同一個問題 | 一次性出現，無法重複驗證 |
| **Strategy 對應** | 對應你定義的受眾和 Content Pillar | 和你的受眾或定位無關 |
| **可執行性** | 能變成 Hook → Script → CTA | 有話題性但無法接轉化路徑 |
| **時效性** | 反映持續性需求 | 可能只是短期熱潮 |

### False Signal 最常見的三種形式

**False Signal 1：競品爆文**
競品某支影片爆了 → 你也做同樣題材。
問題：你不知道那支影片的受眾是誰、轉化率如何、是否符合你的 Strategy。

**False Signal 2：單一留言**
有一個人留言問了某個問題 → 你做了一整支影片。
問題：一個人不代表受眾需求，可能只是這個人的個人情況。

**False Signal 3：搜尋量高**
關鍵字搜尋量高 → 你做這個題材。
問題：搜尋量高不代表轉化率高，也不代表這個受眾是你的受眾。

---

## ④ Signal 與其他模組的關係

| 模組 | Signal 的角色 |
|---|---|
| **Strategy** | Strategy 定義受眾和 Content Pillar，Signal 必須在這個框架內才算有效訊號 |
| **Hook** | Signal 告訴你受眾用什麼語言描述他們的問題，Hook 用這個語言開口 |
| **Script** | Signal 提供真實的痛點細節，Script 用這些細節填充承諾兌現的內容 |
| **CTA** | Signal 顯示受眾在哪個決策階段，CTA 對應這個階段設計行動 |
| **Stories** | DM Signal 和留言 Signal 直接轉化為 Stories 的日常對話素材 |
| **Algorithm** | Platform Signal 來自後台數據，但不能把演算法波動誤判為受眾需求改變 |
| **Performance** | 每支影片的數據是驗證 Signal 是否成立的唯一客觀回饋 |

**核心關係：**
```
Strategy 設邊界
    ↓
Signal 在邊界內收集
    ↓
執行層（Hook / Script / CTA）使用
    ↓
Performance 驗證
    ↓
回饋給 Signal（下一輪選題）
```

---

## ⑤ Signal Source Matrix

### 七種 Signal 來源

**1. Audience Signal｜受眾訊號**
```
來源：留言、公開評論、社群討論
特徵：受眾用自己的語言描述問題
強度：單一留言 = weak，同一問題重複出現 = medium 到 strong
使用方式：直接提取受眾語言進入 Hook 語句
注意：要區分「一般受眾留言」和「高意向受眾留言」
source_claim_level: first_party_experiment
```

**2. Search Signal｜搜尋訊號**
```
來源：YouTube / Google 自動補全、IG 搜尋、關鍵字工具
特徵：反映主動搜尋行為，代表明確需求
強度：有搜尋量 = medium，搜尋量 + 受眾 Signal 共同出現 = strong
使用方式：提取搜尋詞進入 Hook 標題和 Script 關鍵句
注意：搜尋量高不等於是你的受眾，需搭配 Strategy 過濾
source_claim_level: practical_inference
```

**3. Platform Signal｜平台數據訊號**
```
來源：後台 Analytics（留存率、CTR、收藏率、完播率）
特徵：客觀數據，反映受眾對內容的反應
強度：單次數據 = weak，多支影片重複出現同一模式 = strong
使用方式：找出哪類題材留存率 / DM 率最高，複製這個方向
注意：演算法波動不等於受眾需求改變，需至少3支影片數據才能判斷趨勢
source_claim_level: first_party_experiment
```

**4. Competitor Signal｜競品訊號**
```
來源：同業帳號、同類內容的留言和互動
特徵：間接反映市場需求，但不一定是你的受眾需求
強度：競品爆文 = weak（需進一步驗證）
使用方式：分析競品留言裡受眾問的問題，不是模仿競品的題材角度
注意：競品的 Strategy 和你不同，他們的 Signal 未必適合你
source_claim_level: practical_inference
```

**5. DM Signal｜私訊訊號**
```
來源：觀眾主動私訊的問題
特徵：最高意向的受眾行為，問題最真實
強度：單一私訊 = medium，多個人私訊同一問題 = strong
使用方式：直接提取成 Hook 的痛點語句，或設計成 CTA 的引流問題
注意：DM Signal 反映「購買前最後的疑慮」，是轉化章節的黃金素材
source_claim_level: first_party_experiment
```

**6. Performance Signal｜內容數據訊號**
```
來源：過去影片的 CTR / Retention / DM / Conversion 數據
特徵：最客觀的 Signal，是上一輪執行的驗證回饋
強度：多支影片重複出現同一模式 = strong
使用方式：找出留存率高 + DM 多的影片，分析題材角度，複製並深化
注意：不要只看 Views，要看 DM 和 Conversion 數據
source_claim_level: first_party_experiment
```

**7. First-party Signal｜第一方訊號**
```
來源：自己的學員、客戶、社群成員的反饋
特徵：最直接的需求訊號，已通過信任門檻
強度：single = medium，repeated = strong
使用方式：學員問的問題 → 直接轉成下一支影片的題材
注意：學員問題代表「已購買後的需求」，和「購買前受眾的需求」可能不同，注意區分
source_claim_level: first_party_experiment
```

---

## ⑥ Signal Strength Scoring

### 四個強度等級

**Strong Signal（→ 執行）**
```
條件：以下任三項同時成立
- 多個來源重複出現同一個問題（至少兩種來源）
- 對應 Strategy 定義的受眾
- 對應一條 Content Pillar
- 能設計成 Hook
- 有 DM / 私訊的具體問法

行動：進入內容生產
```

**Medium Signal（→ 觀察）**
```
條件：以下任兩項成立
- 單一來源但重複出現
- 對應受眾但沒有多方驗證
- 搜尋量高但無 DM 驗證

行動：再收集一輪，確認是否升級為 Strong
```

**Weak Signal（→ 記錄）**
```
條件：
- 單一來源、只出現一次
- 對應受眾但無重複驗證

行動：記錄下來，觀察是否在其他來源再次出現
```

**False Signal / Noise（→ 捨棄）**
```
條件：以下任一項成立
- 不對應 Strategy 定義的受眾
- 只是熱門話題，無受眾行為支撐
- 競品爆文但無法接上你的 Conversion Path
- 你自己想講的，不是受眾需要的

行動：直接捨棄，不進入任何流程
```

---

## ⑦ Signal Decision Framework

### 六個決策問題

在判斷一個 Signal 是否值得進入內容生產前，必須回答以下問題：

```
Q1. 受眾對應？
    這個 Signal 是否來自 Strategy 定義的受眾？
    如果不是 → 捨棄

Q2. Pillar 對應？
    這個題材是否屬於你的某條 Content Pillar？
    如果不是 → 捨棄

Q3. Hook 可行？
    這個 Signal 能否變成一個強 Hook 語句？
    如果不行 → 重新定義角度或捨棄

Q4. Script 可寫？
    這個題材是否有足夠內容支撐3分鐘以上的 Script？
    如果不行 → 記錄，等更多 Signal 積累

Q5. CTA 可接？
    做完這支影片，受眾的下一步是什麼？能否自然接上 CTA？
    如果不行 → 重新思考這支影片在 Conversion Path 的位置

Q6. Performance 可驗？
    做完這支影片，哪些數據可以告訴我這個 Signal 是否成立？
    這個問題的答案應在影片發布前就定義好
```

```
source_claim_level: practical_inference
framework_origin: first_party_framework
```

### 決策輸出
```
全部通過 → use（進入生產）
Q1 或 Q2 失敗 → discard（直接捨棄）
Q3-Q6 有一個失敗 → watch（重新定義或等待）
```

---

## ⑧ Signal Failure Diagnosis

| failure | symptom | root_cause | fix |
|---|---|---|---|
| 把熱門話題當 Signal | 做了很多時事內容但 DM 數很低 | 沒有通過 Strategy 受眾過濾 | 先問「這個話題的受眾是我的受眾嗎？」|
| 把單一留言當需求 | 做了一支沒有人共鳴的影片 | 未驗證 Signal 的重複性 | 等同一問題出現至少三次才進入生產 |
| 把競品爆文當 Signal | 模仿競品但效果差 | 競品 Strategy 和你不同 | 分析競品留言的問題，不是題材角度 |
| 只看搜尋量不看轉化 | 有流量但 DM 和 Conversion 為零 | 混淆「搜尋需求」和「變現需求」 | 同時確認 Search Signal 能否接上 Conversion Path |
| 把平台波動誤判為需求改變 | 一次數據下滑就改變整個方向 | 未建立「多支影片才能判斷趨勢」的規則 | 規定至少三支影片的數據模式才能修改方向 |
| 把自己想說的包裝成受眾需求 | 內容很有深度但沒有人轉發或私訊 | 出發點是「我想表達」而非「受眾需要什麼」 | 每個選題都必須先回答「受眾在哪裡問過這個問題？」|
| Signal 收集但不處理 | 有很多筆記但從未轉成影片 | 缺乏 Signal → 內容的轉換機制 | 建立固定的 Signal Review 時間（每週一次）|

---

## ⑨ Tool Mapping JSON Draft

```json
{
  "signal_design": {
    "signal_id": "",
    "collected_date": "YYYY-MM-DD",
    "signal_source": "audience | search | platform | competitor | dm | performance | first_party",
    "signal_type": "pain_point | question | objection | trend | pattern",
    "raw_content": "",
    "signal_strength": "strong | medium | weak | false",

    "decision_check": {
      "audience_match": true,
      "strategy_alignment": true,
      "content_pillar": "",
      "hook_potential": "",
      "script_feasibility": true,
      "cta_path": "",
      "performance_metric_to_watch": "retention_rate | dm_count | ctr | saves"
    },

    "decision": "use | watch | discard",
    "evidence_note": "",
    "next_action": ""
  }
}
```

---

## ⑩ Suggested Manual Outline

```
AK_Signal_Manual.html 建議章節大綱

導覽頁
├── Signal 是什麼 / 不是什麼
├── Signal vs Noise 速查
└── 進入各章節捷徑

第一章：Signal 定義
├── Signal 在內容系統中的位置
├── Signal 的四個條件
└── Signal vs 靈感 / 熱門話題

第二章：Signal 來源分類
├── 七種來源逐一說明
├── 哪種來源的 Signal 品質最高？
└── 如何同時追蹤多個來源？

第三章：Signal 強度評分
├── Strong / Medium / Weak / False 判斷標準
├── 實際案例練習
└── 常見強度誤判

第四章：Signal 決策框架
├── 六個決策問題
├── 決策樹（圖示化）
└── 練習題：給五個 Signal 讓學員判斷 use / watch / discard

第五章：Signal 與其他模組
├── Signal → Hook 的轉化方法
├── Signal → Script 的素材提取
├── Signal → CTA 的路徑設計
└── Performance → Signal 的驗證迴路

第六章：Signal Failure Diagnosis
├── 七種失敗模式
├── 自我診斷表
└── 修正方向

附錄
├── Signal JSON 完整欄位
└── Signal Review 週期建議（每週固定時間）
```

---

## ⑪ Suggested Screenwriter Patch Scope

Signal 在 Screenwriter 的位置：Strategy Brief 之後、Final Brief 之前，作為「題材判斷與選題輸入層」。

**Lite 版三個欄位：**
```
signal_source（下拉：7種來源選一）
signal_strength（下拉：strong / medium / watch）
hook_potential（文字輸入：這個 Signal 的初步 Hook 語句）
```

**Lite 版原則：**
Signal 在 Screenwriter 裡只做輸入確認，不做資料庫管理。Signal 資料庫由創作者自己維護，Screenwriter 只接收「這支影片的 Signal 來源是什麼、強度如何」。

---

## ⑫ Suggested v6.5 / Performance Scope

**v6.5 Scope：**
v6.5 不負責 Signal 判斷，只接收 metadata。

```json
{
  "signal_metadata": {
    "signal_source": "",
    "signal_strength": "",
    "hook_derived_from_signal": ""
  }
}
```

**Performance Scope：**
Performance 負責回收 Signal 是否成立：

```
這個 Signal 轉成影片後：
- 受眾是否正確？（Retention / Not interested）
- 是否有留言 / 私訊 / 收藏 / 完播？
- 是否能導向下一支內容？
- 是否產生 DM？

驗證週期：發布後 7 天
欄位接口：history_tracking.signal_validation
```

---

## ⑬ Unsupported Claims to Avoid

```
❌ 「搜尋量高代表需求大」
   → 正確說法：搜尋量 + 受眾行為同時出現，才算初步驗證

❌ 「競品爆文代表這個題材有市場」
   → 正確說法：競品留言裡受眾問的問題，才是你可以提取的 Signal

❌ 「留言多代表受眾需要這個題材」
   → 正確說法：留言的問題品質 > 留言數量

❌ 「這個話題現在很熱，應該趕快做」
   → 正確說法：先問「三個月後這個問題還會被問嗎？」

❌ 「做了這個 Signal 的題材一定會爆」
   → 正確說法：Strong Signal 代表這個題材對你的受眾更有可能有效

❌ 任何「保證流量」「保證轉化」「必定成功」的說法
```

---

## 版本裁決

```
AK_Signal_Master_Spec_v1.0

狀態：可直接進入 HTML Manual 製作
不需要 Gemini Evidence Audit
（Signal 主要是 first_party_framework / practical_inference）

下一步：
AK_Signal_Master_Spec_v1.0
→ AK_Signal_Manual.html
→ Screenwriter Signal Lite Patch
→ 再進 Ch8 Conversion
```
