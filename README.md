# StackChan Link

StackChan 智慧連動助手：具有生命感的 AI 工作夥伴，以 M5Stack StackChan K151 為互動前端、Raspberry Pi 4B 為本地服務中樞。

- 正式開發倉庫：https://github.com/jason22432150/stackchan-link
- 預設開發基準：main
- 規劃基準日期：2026-12-04
- 狀態：P00 規劃建檔；尚未開始本倉庫程式實作或硬體驗證。

## 核心方向

- AI Agent 進度與摘要、語音和觸控互動、提醒及有生命感的表情。
- GitHub Actions 結束通知；不自動修正、重跑或取消 CI。
- 優先利用原廠 StackChan 整合的 xiaozhi-esp32 音訊前端及語音協定，Pi 本地 TTS 優先。
- 模組化、本地優先、穩定性優先，雲端語音服務須先取得授權。
- 本專案獨立於 StackChan Companion 與 TamaPoke，不直接繼承其限制或開發進度。

## 文件索引

- [專案基準與硬體](docs/PROJECT.md)
- [語音架構](docs/VOICE.md)
- [Agent 與 GitHub Actions 規格](docs/AGENT-CI.md)
- [開發路線與交接](docs/ROADMAP.md)

## 預定目錄（尚未建立程式碼）

```text
firmware/       # ESP32-S3 裝置韌體
server/         # Raspberry Pi 後端
agent/          # AI Agent 整合
dashboard/      # Web 管理介面（待設計）
protocols/      # 裝置與服務通訊協定
integrations/   # 外部服務整合
tests/          # 自動化測試
docs/           # 技術與決策文件
```

## 官方參考

- 硬體：https://docs.m5stack.com/en/StackChan
- 韌體：https://github.com/m5stack/StackChan

本階段僅保存規劃，不燒錄、不寫入 eFuse、不執行實體裝置操作。後續實作前須核對原廠來源版本與實際硬體。
