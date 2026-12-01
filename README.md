# 製造最佳化研究與互動應用
**Manufacturing Optimization Research & Interactive Applications**

本專案收錄兩項製造最佳化應用：裝配線平衡，以及源自碩士研究的選擇性拆裝與中止點雙目標規劃。以 Python 求解器與 FastAPI 互動介面，呈現限制條件、候選解搜尋、演算法比較與決策取捨。

## 兩項應用與我的貢獻

| 作品 | 問題與方法 | 成果 |
|---|---|---|
| 選擇性拆裝與中止點設計 | 同時考量回收利潤及碳足跡，設計拆裝順序和中止點 | MATLAB 研究模型、演算法實作，以及後續 Python 多目標比較介面 |
| 裝配線平衡 | 考量工序先後限制及節拍，在指定週期時間下搜尋較少的工作站 | 四種求解方法、工序排列、工作站數及搜尋歷史 |

**研究與開發脈絡：** 裝配線平衡為獨立應用，並非碩士論文主題。碩士研究聚焦選擇性拆裝與中止點設計；研究方法與 MATLAB 演算法由本人實作。後續 Python／FastAPI 互動應用採 AI 協作開發，結合既有研究方法、參數介面與結果呈現。核心價值在於問題建模、搜尋策略及結果驗證，而非單純建立網頁。

## 快速查看

- [單目標求解器](solvers/single_objective)：GA、PSO、ACO、SA。
- [多目標求解器](solvers/multi_objective)：NSGA-II（Standard／Baseline）、PSO+PPX、NPSO、K&G、BlockGA，共六組求解器配置；其中兩組 NSGA-II 為不同實作，非兩個演算法家族。
- [原始 MATLAB 歷史程式](matlab_legacy)。
- [詳細技術說明與 API](docs/ALGORITHM_DETAILS.md)。

## 設計與結果

```mermaid
flowchart LR
    A[輸入與限制] --> B[候選解搜尋]
    B --> C[可行性與目標評估]
    C --> D[工作站數或雙目標候選解]
    D --> E[FastAPI JSON]
    E --> F[圖表及比較介面]
```

裝配線平衡模組回傳搜尋所得工作站數、工序排列及搜尋歷史；選擇性拆裝模組回傳利潤與碳足跡的 Pareto 候選解及歷史最佳超體積（HV）。這些資訊可供使用者比較方法與取捨，並不代表已證明全域最優。

目前網頁以研究展示為目的。HV 圖使用歷史最佳值（best-so-far），不能解讀為每一代原始 HV 單調上升。不同求解器的效能須在相同資料、參數、重複次數及環境下比較；不將單次測試或未標明條件的秒數當成通用基準。

## 本機操作

請從 repository 根目錄使用 Python 虛擬環境：

```bash
python -m venv .venv
# 啟用虛擬環境後：
python -m pip install -r requirements.txt
python main.py
```

- 首頁：`http://127.0.0.1:8000/`
- 裝配線平衡：`http://127.0.0.1:8000/scheduler/`
- 選擇性拆裝：`http://127.0.0.1:8000/static/disassembly.html`
- API 文件：`http://127.0.0.1:8000/docs`

本專案保留歷史實作與研究原型性質，非商用排程系統；本機需安裝依賴，部分前端資源使用外部 CDN。演算法詳細說明與已知限制見[技術文件](docs/ALGORITHM_DETAILS.md)。

## 技術結構

| 路徑 | 用途 |
|---|---|
| [main.py](main.py) | FastAPI 入口與路由掛載 |
| [app/routers](app/routers) | 請求模型、求解器調用與 JSON 回應 |
| [solvers](solvers) | Python 求解器及問題資料 |
| [static](static) | 互動頁面 |
| [matlab_legacy](matlab_legacy) | 歷史 MATLAB 研究程式 |
| [requirements.txt](requirements.txt) | Python 套件需求 |

作者：Jun
