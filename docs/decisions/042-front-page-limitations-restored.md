# 042 — 首頁補回 040 的「Limitations / 限制」一節；首頁不放「怎麼做出來的」

- 狀態：Accepted（2026-12-01，使用者：「Limitations / 限制」一節與 040 的兩處用詞修正補回去、保留目前首頁的架構說明；
  「How it was built / 怎麼做出來的」不要補）。
- 影響範圍：main 修改 `.github/README.md`，新增本文件。程式、測試、根目錄 README、既有 decision、`docs/heldout/freeze.json`、
  資料與結果都不變；tag `heldout-final` 不動。

## 背景

- 041 把 2026-11-28 的首頁內容原封不動移到 `.github/README.md`。這份內容與既有 decision 有三處不同：
  - 沒有 040 第 2 點的「Limitations」／「限制」一節；
  - 040 第 1 點改寫的兩處說法回到改寫前的寫法（「The method looked at the right data…」／「方法看過正確的資料…」、
    「There are 10 fault types」／「10 種故障」）；
  - 沒有 037 第 3 點的「How this was built」／「怎麼做出來的」一節。
- 這份內容原本放在根目錄，連結是相對根目錄的路徑（例如 `docs/decisions/100-heldout-final-results.md`）；放在 `.github/` 之後，
  相對路徑要以 `.github/` 為基準。decision log 的份數寫 40，實際是 44（001–042、100、101）。

## 決策

1. **補回「Limitations」／「限制」一節**，中英文都是 040 定案的內容（6 點，逐字相同），位置照 040 第 2 點：
   「How it works」／「做了什麼」之後、「Try it」／「試跑」之前。
2. **套用 040 第 1 點的兩處改寫**（英文與中文同步）：
   - 「看過但判讀錯」那一點改回 040 的寫法（依偏寬的「看過」定義，見限制第 2 點；payment-unreachable 的例子加上「見限制第 1 點」）；
   - 「10 fault types」改成「10 faults across 7 fault types」；中文改成「10 個故障，分屬 7 種故障類型」，流程第 1 步改成「10 個故障之一」。
3. **保留目前首頁「What the numbers say」／「重點」的第 2 點**（`overview` 的全域統計聚合與 v1 agent 逐一查詢的架構說明），不換回 040 時的寫法。
4. **連結改成以 `.github/README.md` 為基準的 repo 內相對路徑**：`../docs/decisions/…`、`../LICENSE`、`../data/samples/synthetic`。
5. **decision log 的份數改成 44**（加上 041 與本文件）。
6. **首頁不放「How this was built」／「怎麼做出來的」**，與 037 第 3 點不同：commit 已經沒有 037 第 3 點所說的標記，
   首頁也不放開發工具的聲明。037 本身是凍結的紀錄，不改；這項差異記在這裡。

## 為什麼

- 首頁是第一次看 repo 的人讀的地方，它的說法不應該比 decision 的紀錄更強（040 的理由）。
- 架構說明是 2026-11-28 新增的內容，使用者要保留。

## 放棄的替代方案

- **整份換回 040 時的首頁**：會蓋掉 2026-11-28 新增的架構說明與 badge，也會補回使用者決定不放的「怎麼做出來的」。
- **連結改成 `https://github.com/…/blob/main/…` 的絕對網址**（040 時的寫法）：使用者要 repo 內的相對路徑。

## 對實驗的影響

- 沒有。程式、測試、資料、label、gold、結果與 Gate 判定都不變。
