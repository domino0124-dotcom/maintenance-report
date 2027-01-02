# 韋德機車精品｜網頁工具總表

> 這裡放的是 LINE 和店務用的網頁。**檔名不要改、也不要搬進資料夾**，不然 LINE 和店務帳的連結會壞掉。
> 平常從手機桌面的「店務帳」進去，第一頁「所有功能」就找得到下面大部分的頁面。

---

## ⭐ 每天會用的

| 檔案 | 做什麼 | 怎麼打開 |
|---|---|---|
| `ledger.html` | **店務帳**：所有功能的入口，也有總覽、記帳、帳款、蝦皮營收、輪胎庫存 | 手機桌面圖示／LINE 打「功能」／`liff.line.me/2010744078-JVmXBk98` |
| `index.html` | **大保養回報**：勾項目、算總價，複製給客人 | 所有功能 → 大保養 |
| `points-admin.html` | **集點後台**：誰集點、兌換、補點 | 所有功能 → 集點後台／`liff.line.me/2010744078-0uIoie4v` |

## 📅 預約・客服

| 檔案 | 做什麼 | 怎麼打開 |
|---|---|---|
| `booking-admin.html` | 預約後台，也有我的行程（有密碼） | 所有功能 → 預約清單、我的行程 |
| `大保養確認單.html` | 大保養預約單，給客人填 | 所有功能 → 保養預約單 |
| `ai-admin.html` | AI 客服後台 | 所有功能 → AI 客服 |

## 📦 訂單・拿貨

| 檔案 | 做什麼 | 怎麼打開 |
|---|---|---|
| `shopee-pickup.html` | 蝦皮取件清單 | 所有功能 → 蝦皮取件 |
| `pickup-form.html` | 拿貨登記，點一點就傳到群組 | 所有功能 → 拿貨登記／`liff.line.me/2010744078-pPtHEWpP` |

## 🏷️ 報價・文件

| 檔案 | 做什麼 | 怎麼打開 |
|---|---|---|
| `price.html` | 廠商價目查詢（有密碼） | 所有功能 → 廠商價目 |
| `sym-quote.html` | 三陽新車報價，每月更新 | 所有功能 → 機車報價 |
| `exhaust-doc.html` | 驗車文件加浮水印（有密碼） | 所有功能 → 驗車文件 |

## 🛵 給客人看的

| 檔案 | 做什麼 | 怎麼打開 |
|---|---|---|
| `points.html` | 集點卡：掃牆上 QR 集點、看點數 | 圖文選單「集點卡」／`liff.line.me/2010744078-Wl4rPNJ4` |
| `booking.html` | 線上預約 | 圖文選單「預約」／`liff.line.me/2010744078-CKxuCGOl` |

---

## 🗃️ 少用或備用（先放著，不要刪）

| 檔案 | 做什麼 |
|---|---|
| `poster.html` | 集點海報，A4 列印用 |
| `friend-pickup.html` | 朋友拿貨登記，`liff.line.me/2010744078-jgPJobFh` |
| `tire.html` | 輪胎報價，依吋數查價 |
| `機車估價單產生器.html` | 舊的估價單，現在改用 POS 系統的估價單 |
| `訂購訂單產生器.html` | 舊的訂貨單，現在改用 POS 系統的訂購訂單 |
| `checkin-liff.html` | 員工打卡，`liff.line.me/2010744078-0Da20QZ1` |
| `wade-tee-preorder.html` | 韋德 T 恤預購 |
| `admin.html` | 舊的後台目錄，打開會自動跳到店務帳 |
| `gas-backup.html`、`gas-backup-privacy.html` | 「程式碼備份」工具的說明和隱私權政策 |
| `ai-bot.png` | AI 客服用的圖片 |

---

## 🔧 後端在哪裡（Google Apps Script 主專案）

| GAS 檔案 | 對應的網頁 |
|---|---|
| `程式碼.gs` | LINE 機器人主程式，也管店務帳的輪胎庫存 |
| `帳務系統.gs` | ledger.html（要和集點系統.gs 放同一個專案） |
| `集點系統.gs` | points.html、points-admin.html |
| `預約系統.gs` | booking.html、booking-admin.html |
| `AI後台.gs` | ai-admin.html |
| `蝦皮取件通知.gs` | shopee-pickup.html |

## 🔄 更新的固定流程

1. **網頁（.html）**：同名覆蓋 → 等 1～2 分鐘
2. **GAS（.gs）**：貼上覆蓋 → 存檔 → 管理部署作業 → 編輯 → **新版本** → 部署（不要建新部署）
3. 新增網頁：照這個表的格式，在對應分類加一行
