# Paper Lab 論文方法學

寫論文，找方法。Paper Lab 是給研究生的論文方法學網站，把論文從選題到審稿回覆拆成 12 個階段，每個階段說明要完成什麼、用什麼工具、怎麼操作、怎麼確認做到位。

網站：<https://paperlab.cooperation.tw>

這個 repository 是網站的原始碼，推送到 `main` 後自動部署。

## 網站內容

| 區塊 | 內容 | 網址 |
|------|------|------|
| 論文方法學 | 12 個階段的完整路徑，從怎麼開始到審稿回覆 | [/phases/](https://paperlab.cooperation.tw/phases/) |
| 必學技能 | Markdown、Obsidian、Zotero 等基礎工具 | [/tools/](https://paperlab.cooperation.tw/tools/) |
| 寫作攻略 | 11 篇文章，處理選題、文獻回顧、統計、圖表、退稿等具體問題 | [/blog/](https://paperlab.cooperation.tw/blog/) |
| 實戰案例 | 8 個領域的完整論文產出 | [/cases/](https://paperlab.cooperation.tw/cases/) |
| 研究引導 (MCP) | 把 Paper Lab 接到 claude.ai，引導式發想研究題目 | [/mcp/](https://paperlab.cooperation.tw/mcp/) |
| 引用驗證工具 | 線上檢查引用文獻的書目資料 | [/tools/citation-checker/](https://paperlab.cooperation.tw/tools/citation-checker/) |

### 12 個階段

| 階段 | 主題 |
|------|------|
| P1 | 怎麼開始：題目選擇與研究起點 |
| P2 | AI 假引用：辨識與避免 AI 產生的假文獻 |
| P3 | Research Gap：研究缺口怎麼找 |
| P4 | 論文架構：IMRaD 結構與大綱 |
| P5 | 實驗設計：baseline 與 ablation 設計 |
| P6 | 實驗監控：實驗執行與紀錄 |
| P7 | 統計方法：統計方法怎麼選 |
| P8 | 寫作卡關：寫不下去怎麼辦 |
| P9 | 圖表呈現：學術圖表製作 |
| P10 | 退稿處理：論文被退稿怎麼辦 |
| P11 | 投稿準備：Cover Letter 與投稿檢查 |
| P12 | 審稿回覆：Response to Reviewers |

### 實戰案例

- LLM × 信用風控：非結構化財報文本與傳統計分卡的比較
- LLM 顧客分群與傳統 RFM 的比較
- AI × 盈餘管理：LLM 偵測台灣上市公司財務揭露品質
- AI × ECG 心律不整：Transformer 與 CNN 架構的系統性比較
- AI × ESG：台灣上市櫃永續報告書智慧分析
- LLM 知識追蹤與傳統 KT 模型的基準測試
- LLM 專利分析與傳統 NLP 的基準測試
- Multi-modal LLM × 金融決策智慧

## 目錄結構

```
├── content/          網站內容（Markdown）
│   ├── phase/        12 個階段的文章
│   ├── blog/         寫作攻略
│   ├── cases/        實戰案例
│   └── tools/        必學技能
├── layouts/          Hugo 版型
├── static/           靜態檔案
│   ├── cases/        各案例的圖與 PDF
│   └── tools/        引用驗證工具
├── paper-mcp/        研究引導 MCP 的 Cloudflare Worker
├── papers/           範例論文專案與論文產生流程的實驗程式
├── hugo.toml         網站設定
└── .github/workflows 部署流程
```

## 本機預覽

需要 Hugo extended 版，部署流程使用的版本是 0.158.0。

```bash
git clone --recurse-submodules https://github.com/ai-cooperation/paperlab.git
cd paperlab
hugo server
```

## 部署

推送到 `main` 會觸發 GitHub Actions，以 Hugo 建置後發布到 GitHub Pages，網域為 `paperlab.cooperation.tw`。

## 聯絡

- Email：paperlab@cooperation.tw
- AI Cooperation：<https://cooperation.tw>
