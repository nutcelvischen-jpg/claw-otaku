# 宅の夾夾樂・台式娃娃機（3D 手勢版）

> 結合 **Three.js 鐘擺物理** 與 **MediaPipe 鏡頭手勢辨識** 的台式夾娃娃機網頁遊戲——支援甩爪、保夾進度、台主爪力設定（黑心台主 ↔ 佛心台主），以及工程拆解 / 剖面 / 透視視角。

![宅の夾夾樂 3D 實機畫面](screenshots/preview.png)

---

## 參考 Skill 與技術架構

本專案的 3D 攝影棚燈光、PBR 材質、即時物理數值面板與互動工具列（`lab-kit`）參考並建構自以下開源 Agent Skill：

- **Machine Skill**：[https://github.com/AirsupHQ/machine-skill](https://github.com/AirsupHQ/machine-skill)
  ```bash
  npx skills add AirsupHQ/machine-skill -g -a claude-code
  ```
- **3D 渲染與物理**：Three.js `r170`（鐘擺甩爪物理、線圈電壓/電流/溫度與爪力計算）
- **手勢辨識**：MediaPipe `@mediapipe/tasks-vision`（已內附 `vision_bundle.mjs`、`models/hand_landmarker.task` 與 `wasm/`，影像全程於本機瀏覽器運算，不會上傳）

---

## 怎麼玩（手勢與按鍵操作）

### 鏡頭手勢模式
點擊畫面右下角 **「手勢模式」** 並允許瀏覽器使用攝影機（需在 `https://` 或 `http://localhost` 環境下開啟）：

| 手勢 | 動作 |
| :--- | :--- |
| 👍 **比讚** 或 👏 **雙手拍手** | 投幣（一次 NT$ 10） |
| 🖐️ **張開手掌移動** | 移動天車（手往上 = 往機台後方移動） |
| ✊ **握拳** | 下爪抓取 |
| 👋 **手來回晃動** | 甩爪（鐘擺物理） |

### 鍵盤 / 滑鼠操作
- **投幣**：`Enter` / `Space` 或點擊「投幣 10 元」
- **移動天車**：方向鍵或畫面右下角方向按鈕
- **下爪**：點擊粉紅色「下爪」按鈕
- **進階模式**：左下角支援 `P` 暫停、`E` 拆解、`C` 剖面、`X` 透視、`L` 標籤與「線圈卡死」測試

---

## 本機執行方式

> 攝影機權限僅能在 `localhost` 或 `https` 下啟用，**請勿直接雙擊 `index.html`**。

1. 下載或 clone 本專案後，在專案根目錄開啟終端機執行任一靜態伺服器：
   ```bash
   python3 -m http.server 8000
   ```
   或：
   ```bash
   npx serve -l 8000
   ```
2. 使用 Chrome 開啟：`http://localhost:8000`
3. 點擊右下角 **「手勢模式」**，允許鏡頭權限即可開始遊玩。

## 線上部署（GitHub Pages）

本專案已包含 `.nojekyll`，可直接於 GitHub 倉庫 **Settings → Pages** 選擇 `Deploy from a branch`（`main` / `/ (root)`）部署為 HTTPS 網頁，部署完成後即可直接於瀏覽器開啟鏡頭遊玩。
