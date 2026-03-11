[English](README.md) | [繁體中文](README.zh-TW.md)

# HIV 篩檢前衛教 AI 助手

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-Realtime%20API-412991?logo=openai&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-RAG-009688)
![LINE](https://img.shields.io/badge/LINE-Bot-06C755?logo=line&logoColor=white)
![License](https://img.shields.io/badge/License-Proprietary-red)

> [!NOTE]
> 此為**案例展示**儲存庫。原始碼為專有軟體，不對外公開。

> AI 語音衛教助手，用於 HIV 篩檢前的健康教育 — **國立雲林科技大學（YunTech）** 與 **天主教若瑟醫療財團法人若瑟醫院** 的產學合作專案。

## 什麼是這個專案？

一套語音 AI 助手，引導患者完成結構化的 6 階段 HIV 篩檢前衛教流程。同時部署為診間互動機台（含動畫角色）與 LINE Bot 遠距模式。系統進行個人化對話、評估風險因子、透過 RAG 檢索醫療知識，並在完成後通知護理人員。

**雲科大** 與 **若瑟醫院** 產學合作專案 — 2 人開發團隊。

## 功能特性

- **Function Calling 驅動的階段轉換** — 每階段定義獨立的工具集，LLM 觸發階段專屬的函數調用（如 `stage1_complete`、`stage4_complete`）收集結構化資料並推進狀態機 — 無硬編碼轉換邏輯，完全由 OpenAI Function Calling 驅動。
- **6 階段狀態機** — 身份確認、篩檢動機、歷史確認、風險評估、個人化衛教、滿意度調查。每階段動態切換 Prompt、允許的工具集與對話上下文。
- **即時語音對話** — 透過 OpenAI Realtime API 以 WebSocket 進行全雙工語音互動，內建 STT、TTS 與 VAD。音訊以 PCM16 格式從 sounddevice 串流，回應搭配逐字字幕同步渲染。
- **RAG 醫療知識檢索** — 以 OpenAI Embeddings 建立向量索引，FAISS cosine similarity 搜尋 HIV 衛教知識庫。檢索結果在第 5 階段注入 LLM Prompt，搭配動態遺忘機制管理 token 上限。
- **動畫角色互動機台** — Tkinter 全螢幕應用搭配 VLC 驅動的角色動畫（聆聽、解說、待機狀態），透過 pub/sub EventBus 與對話事件同步。
- **LINE Bot 遠距模式** — Flask Webhook 搭配 LINE Bot SDK，支援 Flex Message 卡片與 Cloudflare Tunnel 自動部署，含 LINE Webhook URL 自動更新。
- **護理師通知系統** — 訂閱的護理人員透過 LINE 推播接收衛教完成通知，含結構化患者資料匯出（openpyxl）。
- **個人化風險情境** — 第 4 階段的風險評估資料（行為類型、時間點、空窗期計算）動態影響第 5 階段的衛教 Prompt 與 RAG 查詢上下文。

## 系統架構

![系統架構圖](assets/architecture.png)

- **互動機台** — Tkinter 全螢幕桌面應用，含語音對話、VLC 動畫角色與嵌入式字幕。
- **LINE Bot** — 基於 Flask 的 LINE 整合，搭配 Cloudflare Tunnel 自動部署與護理師通知。
- **核心引擎** — 6 階段狀態機、RAG 知識檢索、OpenAI Realtime API Agent 與函數調用。
- **OpenAI Realtime API** — 基於 WebSocket 的即時語音對話，支援函數調用。

## 技術棧

| 類別 | 技術 |
|------|------|
| **AI / LLM** | OpenAI Realtime API, Function Calling |
| **RAG** | FAISS, OpenAI Embeddings |
| **語音** | sounddevice（錄音）, OpenAI TTS/STT |
| **桌面** | Tkinter, VLC (python-vlc) |
| **Bot** | Flask, LINE Bot SDK, Cloudflare Tunnel |
| **資料庫** | SQLite |
| **語言** | Python 3.12 |

## 我的角色

**開發者** — 2 人團隊，產學合作專案。

- 開發 6 階段狀態機與 Agent 函數調用流程
- 製作 Agent 動畫角色與互動機台 UI
- 實作 FAISS 向量搜尋的 RAG 醫療知識檢索
- 建構 LINE Bot 整合與 Cloudflare Tunnel 自動部署
- 實作護理師通知系統與患者資料匯出

---

*如需了解更多細節，歡迎透過 [Email](mailto:docat0209@gmail.com) 聯繫。*
