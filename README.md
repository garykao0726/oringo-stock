# 林果良品 即時庫存查詢（對外）

給客人用的各店庫存查詢頁，網址 https://stock.oringo.tw 。
只放 `index.html`，不放任何內部儀表板檔案，不需要登入。

- 資料來源：Google Apps Script `stock-gas`（只回「缺貨／僅剩 1／2 以上」，不外露精確數量）
- 原始碼與說明：林果內部專案 `stock-gas/`、`stock.html`
- 門市電話與地址寫在 `index.html` 的 `STORES`，新增門市時要補一筆
