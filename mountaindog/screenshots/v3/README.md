# Mountain Dog 網站圖片更新（v3，對應 2.1.0）

## 畫面目標

2026-12-03 同步更新開發者首頁、遊戲主頁與當時的封閉測試頁面至 `Mountain Dog 2.1.0`（`versionCode 12`）實機畫面，保留溫暖陪伴與留白敘事風格，呈現成長場景中的收藏品擺設與收藏圖鑑，同時維持封閉測試頁面的「自行摸索」低劇透原則。2026-12-08 封閉測試結束，封閉測試頁面與它專用的 `testing-world` 已移除；收藏圖鑑不再連到另開的 `collection-full` 大圖。

遊戲主頁閱讀順序：狗狗與平房主圖（含收藏品擺設） → 翻滾與睡覺 → 輸入食物與餵食預覽 → 收藏品與收藏圖鑑 → 長成山 → 上架資訊及政策。

## 素材來源

- 每張 WebP 的來源 SHA-256、裁切座標及輸出寬度列於 `provenance.json`。座標採原圖像素，順序為 left、top、right、bottom；`null` 表示完整畫面。縮放維持比例，以 Pillow LANCZOS、WebP quality 88 / method 6 輸出。
- `house`、`house-close`、`catalog`、`preview`、`collection`、`mountain` 來自 MountainDog 專案 `2.1.0-debug / versionCode 12` 的 10 吋平板繁中實拍成品（`Medium_Tablet` 模擬器，原始紀錄見 `MountainDog/assets/store-listing-v2/screenshots/tablet-provenance.json`）。
- `serve`、`preview-phone` 來自同批 `2.1.0-debug / versionCode 12` 手機繁中實拍成品（`Pixel_10` 模擬器，原始紀錄見 `MountainDog/assets/store-listing-v2/screenshots/phone/provenance.json`）。
- `sleep`、`roll` 沿用現行幼犬平房自然活動補拍原圖（`MountainDog/assets/store-listing-v2/website/`）。
- 場景、日常與收藏圖鑑主展示圖裁去系統列及操作區；餵食步驟的完整檢視連結保留完整操作介面。此說明與 `provenance.json` 僅供維護素材使用，`scripts/copy-preview-files.mjs` 不會複製至發布產物。
