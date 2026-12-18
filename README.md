# 底片色相機

手機用的底片色相機網頁：即時取景就套上富士底片模擬的顏色，也能從相簿選照片、用喜歡的照片做自訂濾鏡、調美肌，存成 JPG。

純靜態網站（`index.html` + `luts/`），放到 Vercel、Netlify 或 GitHub Pages 都不需要建置步驟。相機需要 HTTPS 才能開啟。

## 色彩資料

`luts/` 裡的色彩對照表改自 [abpy/FujifilmCameraProfiles](https://github.com/abpy/FujifilmCameraProfiles)，授權為 CC BY-NC-SA 4.0（限非商業使用，衍生作品須以相同授權分享）。這裡把手機原色當成 Provia，換算成相對於 Provia 的各款底片模擬。
