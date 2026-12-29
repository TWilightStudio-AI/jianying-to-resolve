[English](README.md) | 繁體中文

# jianying-to-resolve

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](pyproject.toml)
[![Dependencies: stdlib only](https://img.shields.io/badge/dependencies-stdlib%20only-brightgreen.svg)](pyproject.toml)

## 推廣重點 ／ Why & Highlights

> **把剪映／CapCut 的剪輯帶出來，動手前先知道什麼帶不走。**<br>
> **Get your Jianying / CapCut edit out, and know what will not survive before you rebuild.**

草稿綁著原機路徑，搬家只能猜哪裡會壞。<br>
Drafts are JSON tied to one machine's paths; moving them means guessing what breaks.

- **唯讀離線，兩套剪輯軟體都不用裝**<br>Read-only and offline; neither editor required
- **素材重連表、缺檔清單、保真度報告**<br>Relink map, missing-media list and fidelity report
- **SRT、CSV 與 Resolve Studio 匯入腳本（特效只留中繼資料）**<br>SRT, CSV and a Resolve Studio import script (effects travel as metadata only)

## 快速上手

```bash
git clone https://github.com/TWilightStudio-AI/jianying-to-resolve.git
cd jianying-to-resolve
python jianying_to_resolve.py --draft-root "/path/to/My Draft" --list-timelines
python jianying_to_resolve.py --draft-root "/path/to/My Draft" --material-root "/path/to/footage" --out "/path/to/output"
```

只支援明文草稿；加密草稿不會解密。

---

## 完整說明

剪映／CapCut 桌面版草稿的唯讀離線解析器。它讀草稿、弄清楚裡面實際有什麼，寫出一個轉換包：片段與軌道清冊、素材重連表、缺檔報告、文字的 CSV 與 SRT、誠實的保真度與驗證報告，以及之後用的 DaVinci Resolve Studio 匯入腳本。

## 做什麼／為什麼

剪映與 CapCut 把剪輯存成 JSON，裡面是製作機器上的絕對素材路徑。要把剪輯搬到別的剪輯軟體、甚至只是別台機器，得回答三個問題：時間軸上有什麼、素材跑哪去了、哪些東西撐不過搬移。本工具離線回答這三題，兩個應用程式都不用開。

它絕不修改草稿。它讀多時間軸的 `Timelines/<id>/template.json`（加上 `Timelines/project.json` 取時間軸名稱、`timeline_layout.json` 當目前啟用時間軸的提示），或退回標準單時間軸 `draft_content.json`（搭配 `draft_meta_info.json`），取出時間軸 FPS 與畫布尺寸，所有產出寫進 `--out` 底下新的時間戳資料夾。

每個片段分成四個誠實的類別：

| 分類 | 意思 |
| --- | --- |
| `supported` | 影片或音訊，素材已重連，沒有會遺失的特效。時間與素材帶得過去。 |
| `supported_basic_media` | 同上，但片段另有特效、變速、轉場、關鍵影格或遮罩。時間與素材帶得過去；其餘匯出成中繼資料，不重建。 |
| `metadata_only` | 文字或純功能片段。匯出成 CSV、SRT 與 Resolve 標記；畫面不重建。 |
| `unsupported` | 找不到素材。 |

這樣分的目的是讓保真度報告在你重建**之前**就告訴你會失去什麼。

## 環境需求

- Python 3.9 以上，只用標準函式庫。
- 一個剪映或 CapCut 桌面版草稿資料夾（`Timelines/<id>/template.json` 或 `draft_content.json`）。
- DaVinci Resolve **Studio**——只有之後、而且你選擇執行產生的匯入腳本時才需要。轉換步驟不需要安裝 Resolve。

## 安裝

零相依直接執行：

```bash
git clone https://github.com/TWilightStudio-AI/jianying-to-resolve.git
cd jianying-to-resolve
python jianying_to_resolve.py --help
```

或裝成指令（`jianying-to-resolve`）：

```bash
pip install .
jianying-to-resolve --help
```

## 用法

先看草稿根目錄裡有哪些時間軸：

```bash
python jianying_to_resolve.py --draft-root "/path/to/My Draft" --list-timelines
```

建立轉換包：

```powershell
python .\jianying_to_resolve.py `
  --draft-root     "C:\path\to\My Draft" `
  --material-root  "C:\path\to\footage" `
  --out            "C:\path\to\output" `
  --job-name       "my_draft"
```

| 參數 | 必填 | 意思 |
| --- | --- | --- |
| `--draft-root` | 是 | 單一草稿資料夾，或較大的根目錄（會搜尋 `Timelines/<id>/template.json` 或 `draft_content.json`）。 |
| `--material-root` | 是* | 用檔名到哪裡找素材（先完全比對，再不分大小寫退回比對）。*搭配 `--list-timelines` 時不需要。 |
| `--out` | 是* | 上層目錄，裡面建立唯一的時間戳轉換包資料夾。*搭配 `--list-timelines` 時不需要。 |
| `--timeline-id` | 否 | 指定某個 `Timelines/<id>`。未指定時以作用中提示優先，否則用第一個找到的並在報告註明。 |
| `--job-name` | 否 | 轉換包與檔案名稱，會清理成合法檔名。 |
| `--list-timelines` | 否 | 以 JSON 印出找到的時間軸，不寫任何檔案。 |
| `--version` | 否 | 印版本後結束。 |

指令把完整轉換摘要以 JSON 印到 stdout 並回 `0`；轉換無法完成時在 stderr 印 `ERROR: ...` 回 `1`。草稿根目錄沒有可讀時間軸不算錯誤——會產出報告寫 `no_valid_draft` 並說明原因的轉換包。

## 輸出

每次執行一個時間戳資料夾：

| 檔案 | 內容 |
| --- | --- |
| `jianying_<job>_segments.csv` | 每個片段：軌道、片段序號、素材、入出點、時間軸位置、分類與理由。 |
| `jianying_<job>_track_inventory.csv` | 每軌一列：類型、片段數、長度。 |
| `jianying_<job>_relink_map.csv` | 每個素材的原宣告路徑、在 `--material-root` 找到的路徑與比對方式。 |
| `jianying_<job>_missing.csv` | 只列找不到的素材。 |
| `jianying_<job>_text_labels.csv`／`.srt` | 所有文字片段，試算表與字幕兩種。 |
| `source_template_<job>.json` | 來源樣板原樣複本，讓轉換包可獨立稽核。 |
| `conversion_summary_<job>.json` | 機器可讀摘要：時間軸資訊（FPS、解析度、長度）、各項計數、檔案清單。 |
| `fidelity_report_<job>.md` | 什麼帶得過去、什麼變中繼資料、什麼遺失。 |
| `validation_report_<job>.md` | 工具檢查了什麼、哪些無法判定。 |
| `resolve_build_<job>.py` | 依偵測到的 FPS 與解析度產生的 Resolve 匯入器。 |
| `README_<job>.md` | 該轉換包的使用方式。 |

**產生的 `resolve_build_*.py` 不會自己執行。** 請在開啟 DaVinci Resolve Studio 並啟用 External scripting 之後才執行。它在各平台標準位置找 Blackmagic scripting 模組；位置不同時設 `RESOLVE_SCRIPT_API`。

## 測試

測試用 Python 標準的 `unittest`，零外部相依：

```bash
python -m unittest discover -s tests -v
```

## 已知限制

- **範圍照實講：** 重建時間、軌道與重連素材，不重建剪映的視覺外觀。
- **素材用檔名比對**（`--material-root` 底下先完全比對、再不分大小寫）。改過名的找不到；重複檔名取排序第一個並在重連表標示。
- **特效、遮罩、追蹤、變速曲線、濾鏡、貼紙、轉場與文字樣式只匯出成中繼資料。** 出現在 CSV 與 Resolve 標記，不會重建。
- **文字變成純文字。** 字型、大小、顏色、位置、動畫與字幕模板不帶過去；SRT 只有時間與內容。
- **不解密加密草稿。** 支援明文 JSON 草稿（`template.json`／`draft_content.json`）；加密的二進位草稿須先解密。
- **草稿格式沒有文件且會變。** 剪映與 CapCut 各版本會改 JSON；解析器對鍵名做防禦處理，非預期內容記在驗證報告。

## 版本紀錄與貢獻

- 版本歷史見 [CHANGELOG.md](CHANGELOG.md)。
- 貢獻方式與測試說明見 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 授權

MIT，見 [LICENSE](LICENSE)。
