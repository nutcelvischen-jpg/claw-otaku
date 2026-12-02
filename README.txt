宅の夾夾樂・手勢版（本機測試）

鏡頭只能在 localhost 或 https 下開，直接雙擊 index.html 不行。
1. 解壓縮後，在這個資料夾開終端機，執行下面其中一個：
     python3 -m http.server 8000
     npx serve -l 8000
2. 用 Chrome 開 http://localhost:8000
3. 按右下「手勢模式」，允許使用鏡頭（影像只在你的電腦處理，不會上傳）

手勢
  比讚 或 雙手拍手：投幣
  張開手掌移動：天車跟著手（手往上 = 往機台後面）
  握拳：下爪
  手來回晃：甩爪

需要網路：three.js 與字型從 CDN 載入；手勢模型與 wasm 已附在 models/ 和 wasm/。
