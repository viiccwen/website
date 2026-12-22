---
title: "LINE 2027 TECH FRESH 實習面試心得"
published: 2026-12-22
description: ""
image: "/techfresh.png"
tags: ["internship", "interview"]
category: "筆記"
draft: false
lang: "zh-tw"
---

## 前言

這是我第三次投 LINE Taiwan 的實習，也是第一次拿到面試。前兩次是 2026 Spring / Summer class，都在書審就被刷掉；這次投 2027 TECH FRESH Spring Class，很幸運拿到所有 Team 的面試機會，分成兩場線上面試。

### 時間線
- 2026/11/22：投遞履歷
- 2026/12/1：收到第一場面試邀請
- 2026/12/10：收到第二場面試邀請

| 場次 | 日期 | 職缺 | 長度 | 內容 |
| --- | --- | --- | --- | --- |
| 一 | 2026/12/11 | Alpha Dev（Sticker/FactChecker）& Biz Engineering | 1 小時 | 純問履歷 |
| 二 | 2026/12/21 | LINE TODAY Backend/Applied AI & Alpha Dev | 1.5 小時 | 履歷 + code review 題 |

兩場都是兩個團隊一起面，第一場有四位面試官，第二場有六位面試官（還算是頗有壓力？），同一場裡會有不同團隊的面試官輪流問問題。

## Alpha Dev & Biz Engineering

這場一小時幾乎都在問我的 side project「Ian Agent」，履歷上其他經歷幾乎沒被問到

**被問的方向**

- **Data flow**：一則訊息從進來到處理完，中間經過哪些元件
- **驗證**：怎麼確認輸入可信、系統的行為是對的，尤其是 MCP Server 的驗證
- **架構**：為什麼這樣切元件，各自負責什麼
- **Code review**：平常怎麼做 code review、在意什麼

**面試節奏**

面試官會在我講到一半時打斷，直接丟出下一個追問，整體面試節奏是很快的。

另外我其實沒聽到 Sticker team 的團隊介紹，他們的面試官中途就離場了，後半場基本上是 Biz Engineering 的主管在詢問。

## LINE TODAY Backend/Applied AI & Alpha Dev

這場 1.5 小時，前段問履歷和技術，中段是一題 code review 形式的實作題，後段問軟實力。整場氣氛很舒服，面試官幾乎不打斷，態度也都很有禮貌。

**履歷**

跟經歷相關的題目，兩個團隊各自問了不同方向：

LINE TODAY 問了 Kafka 的經歷，因為我曾經擴充單體服務成微服務架構，其中是使用 Kafka 達到解耦，還有搭配 Shadow mode 確保新架構服務的數據正確性；還有詢問到 Data Infra 當初是如何搭建，如何確保冪等性、task failed 如何通知部門；Alpha Dev 針對 Ian Agent 追問怎麼防幻覺，還有我生活中怎麼使用 AI 的；Alpha Dev 則圍繞在 Ian Agent 、過去 API 設計和如何確保資料寫入正確...等問題，也問了 Ian Agent 的 CI/CD 如何實作，如何確保使用者身份。

Agent evaluation 、軟實力、我平常的 code review 習慣則是兩邊都有問。

**Code review 實作題**

題目分兩階段：
1. 面試官先給一段程式碼，請我指出有哪些問題
2. 接著給一版修改過的程式碼，請我做 code review；如果還有問題，要寫出能抓到這個問題的測試案例。

這題考的不是從零寫演算法，而是讀別人程式碼的能力跟清楚表達，我講出重點後他就說可以下一個 part 了

## 心得

兩場都繞著我的專案和經歷走（很大篇幅在詢問 Ian Agent），但關注點不同：第一場看系統怎麼設計、驗證，第二場看系統怎麼驗證、怎麼上線。

幾個觀察：

- **LINE 很關注 side project 和實戰經歷**。兩場面試官都把大部分時間花在專案和經歷上，刷題不是必備。
- **Code review 兩場都出現**。第一場是問習慣，第二場直接要你做，可見 LINE 很在意 intern 基礎程式能力。

## 結果

一月中後旬公布結果

## 給準備 LINE 面試的人

1. **準備一個拿得出手的專案：⁠**要能畫出完整的 data flow，講清楚每個設計選了什麼、為什麼、代價是什麼
2. **準備「怎麼驗證」**：測試、CI/CD、怎麼評估 AI 的輸出、怎麼防幻覺....等等
3. **基本程式能力還是要鍛鍊，不能都依靠 AI**：拿別人的程式碼找 bug 和 edge case，並練習寫一個會失敗的測試來證明問題
4. **根據 JD 猜題目**。後端職缺會問 Kafka、Data Infra；Applied AI 會問評估和幻覺；小團隊會問工程習慣和你怎麼用 AI
