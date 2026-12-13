# 生成式字體排印 Generative Typography

單檔、無外部相依的生成式排印工具（`index.html`，繁體中文介面、行動裝置優先）。

- 可編輯文字，每個字母由公式即時生成：字重／字寬（`font-variation-settings` 的 `wght`／`wdth` 軸）、旋轉、縮放、位移與顏色。
- 六種模式：波浪、流場（flow field）、螺旋、種子散佈、脈動、階梯；六組預設。
- 控制：振幅、頻率、字距、字級、速度、旋轉強度、字重／字寬變化範圍、配色、隨機種子。
- Canvas 主畫面＋ DOM 預覽（真實 CSS `font-variation-settings` 逐字套用），可匯出 PNG。
- 誠實限制：不載入網路字體；可變字體軸只在系統字體本身支援時生效，否則以數值字重與水平縮放近似（頁面上有說明）。
- 核心純函數（`letterTransform`、`layoutText`、`composition` 等）經 `window.__app` 暴露供測試；同一輸入永遠產生同一輸出（確定性）。

直接以瀏覽器開啟 `index.html` 即可使用。
