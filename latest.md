# 自動化測試報告 (2027-01-02 07:35:08)

## 測試摘要

- **結果**：`FAIL`
- **目標網址**：`http://127.0.0.1:8000`
- **強制英語 i18n (`--require-en`)**：`False`
- **測試時間**：2027-01-02 07:35:08 ~ 07:38:26（總耗時 198.03s）
- **測試總數**：2 項｜✅ Passed: 1｜❌ Failed: 1｜⚠️ Error: 0｜⏭️ Skipped: 0

## 待修復 Issue 清單（開發端 Action Items）

| Issue ID | Priority | 負責端 | Fail Rate | 問題項目 (What to Fix) | 影響位置 | 根本原因 | 修復建議 | 關聯 TC |
|---|---|---|---|---|---|---|---|---|
| ISSUE-001 | P1 | 開發端 (Seed Data / Scraper) | 1/2 (50.0%) | 網站顯示回饋率或官網來源連結與銀行官網現況不吻合 | `SQLite cards.official_url & card_rules.rate` | 資料同步與來源連結缺陷 (Outdated Seed Data / Broken Official URL) | 1) 修正 404/錯誤之 official_url；2) 依銀行官網最新公告更新過時回饋率並定期排程重爬。 | TC-SYNC-002 |

## Priority 分級統計

| Priority | 總數 | Passed | Failed | Error | Skipped |
|---|---:|---:|---:|---:|---:|
| P0 | 1 | 1 | 0 | 0 | 0 |
| P1 | 1 | 0 | 1 | 0 | 0 |
| P2 | 0 | 0 | 0 | 0 | 0 |

## Test Case 明細

| TC ID | Priority | 分類 | 測試案例名稱 | 結果 | 耗時 (s) | 錯誤原因 | 根本原因 |
|---|---|---|---|---|---:|---|---|
| TC-SYNC-001 | P0 | Official Sync | 網站比較表顯示回饋率與後端 /api/cards 資料一致性檢查 | ✅ PASSED | 7.32 | - | - |
| TC-SYNC-002 | P1 | Official Sync | 網站卡片回饋率與銀行官網實際公告比對（含官網連結有效性） | ❌ FAILED | 189.03 | 網站部分卡片顯示之回饋率或官網連結與實際銀行官網不符（含 404/錯誤頁與過時利率） | 資料同步與來源連結缺陷 (Outdated Seed Data / Broken Official URL) |

## 失敗 / 錯誤 / 略過原始細節

### TC-SYNC-002 (P1) `tests/test_official_rate_sync.py::test_displayed_card_rates_match_official_bank_websites` — FAILED

- **錯誤原因**：網站部分卡片顯示之回饋率或官網連結與實際銀行官網不符（含 404/錯誤頁與過時利率）
- **根本原因**：資料同步與來源連結缺陷 (Outdated Seed Data / Broken Official URL)
- **建議處理**：更新失效之 official_url，並重爬或校正與官網不符之回饋率。

```text
tests/test_official_rate_sync.py:215: in test_displayed_card_rates_match_official_bank_websites
    assert not problems, " | ".join(problems)
E   AssertionError: Dead/broken official_url: cathay-cube (HTTP=403, len=283, snippet='安全驗證 Security Check 為保護您的帳戶安全，請完成下方驗證，完成', url=https://www.cathaybk.com.tw/cathaybk/personal/product/credit-card/cards/cube/); dbs-eco (HTTP=403, len=687, snippet='Sorry, you have been blocked You are una', url=https://www.dbs.com.tw/personal-zh/cards/dbs_eco/index.html) | Unreachable/no-rate official pages: ubot-jihe: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://card.ubot.com.tw/CardDetail/ca; sinopac-dawho: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://bank.sinopac.com/sinopacBT/per; sinopac-sport: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://bank.sinopac.com/sinopacBT/per; sinopac-daway: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://bank.sinopac.com/sinopacBT/per; ubot-linepoint: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://card.ubot.com.tw/CardDetail/ca; ubot-green: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://card.ubot.com.tw/CardDetail/ca; ubot-m: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://card.ubot.com.tw/CardDetail/ca
E   assert not ["Dead/broken official_url: cathay-cube (HTTP=403, len=283, snippet='安全驗證 Security Check 為保護您的帳戶安全，請完成下方驗證，完成', url=https://www.cathaybk.com.tw/cathaybk/personal/product/credit-card/cards/cube/); dbs-eco (HTTP=403, len=687, snippet='Sorry, you have been blocked You are una', url=https://www.dbs.com.tw/personal-zh/cards/dbs_eco/index.html)", 'Unreachable/no-rate official pages: ubot-jihe: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://card.ubot.com.tw/CardDetail/ca; sinopac-dawho: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://bank.sinopac.com/sinopacBT/per; sinopac-sport: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://bank.sinopac.com/sinopacBT/per; sinopac-daway: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://bank.sinopac.com/sinopacBT/per; ubot-linepoint: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://card.ubot.com.tw/CardDetail/ca; ubot-green: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://card.ubot.com.tw/CardDetail/ca; ubot-m: fetch error Page.goto: net::ERR_CONNECTION_REFUSED at https://card.ubot.com.tw/CardDetail/ca']
```
