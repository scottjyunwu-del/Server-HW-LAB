Server HW Lab V1.0
部署：將 ZIP 解壓縮，將含 index.html、app.js、style.css、legacy.html 的整個資料夾拖入既有 Netlify 專案的 Production deploys 手動部署區。無需 build command 或 AI。
所有計算於瀏覽器本機執行；不含外部 API、資料庫、分析追蹤。來源連結僅在點擊時開啟。
原始 ChatGPT 版本計算器保留於 legacy.html，並非從使用者現行 Netlify 專案擷取。
各工具只供初估，尤其 SerDes 預設參數非正式產品規格，需 SI 實際資料與完整通道驗證。Power budget 目前僅支援同類負載乘數；PCB Stack-up 是分組總厚度估算，不是逐層阻抗求解。
測試：Chromium 內嵌相同 HTML、CSS、JS 進行 12 項預設結果、首頁往返、1/2 oz 即時更新、負值檢查、單位換算、Loss 超預算、390px 手機寬度測試。尚未測試正式 Netlify URL。
