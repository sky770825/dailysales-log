# 每日業績記錄系統 — 產品規格書

## 1. 產品定位

**名稱**：SalesLog 每日業績  
**口報**：「今天收了多少，一眼就知」  
**目標客群**：小吃攤、飲料店、外送小吃、家庭代購  
**核心價值**：取代手寫帳本，每天30秒記完，當天、本週、本月自動結算

---

## 2. MVP 功能

### 2.1 快速記帳（老闆視角）
- 輸入金額 + 備註（選填）
- 一鍵選擇「收入」或「支出」
- 今日小計自動計算
- 刪除 / 編輯任意筆記錄
- 日期選擇（可補今天以前的帳）

### 2.2 統計儀表板
- 今日/本週/本月 總營收
- 今日/本週/本月 總支出
- 今日/本週/本月 淨利（收入-支出）
- 圖表：近7天營收趨勢（純CSS bar chart）
- 顯示默認貨幣：TWD

### 2.3 月報導出
- 按月匯出 CSV（年月、金額、收支類型、備註）
- Excel 直接開

### 2.4 資料管理
- 密碼保護管理後台
- 備註格式建議：品項名/平台（foodpanda/ubereats/現場）

---

## 3. 資料模型

### Record
| 欄位 | 類型 |
|------|------|
| id | UUID |
| date | YYYY-MM-DD |
| amount | number（正數） |
| type | enum（income/expense） |
| note | string（選填） |
| created_at | datetime |

### Settings
| 欄位 | 類型 |
|------|------|
| admin_password | bcrypt hash |
| currency | string（預設 TWD） |

**儲存**：localStorage

---

## 4. 視覺方向
- 主色：#D97706（琥珀金，代表金錢/營收）
- 收入：#059669（綠）
- 支出：#DC2626（紅）
- 字體：Noto Sans TC
- 數字大一，適合快速視認
- 全響應式

---

## 5. 交付產出
- `/tmp/daily-sales/saleslog.html`
- 部署至 GitHub Pages
