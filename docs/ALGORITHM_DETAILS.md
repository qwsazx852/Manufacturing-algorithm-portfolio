# 演算法與系統技術說明

[返回首頁](../README.md)

## 1. 問題與求解器

### 裝配線平衡（獨立應用）

在指定週期時間與前置關係限制下，搜尋工序排列和工作站數。現有 API 有四種求解方法：

| 方法 | 搜尋策略 |
|---|---|
| GA | 遺傳搜尋與可行性修復 |
| PSO | 粒子群搜尋與離散工序排列 |
| ACO | 依費洛蒙及啟發資訊建構候選排列 |
| SA | 溫度控制的單解搜尋 |

[原碼](../solvers/single_objective)；[API 路由](../app/routers/scheduler.py)。

### 選擇性拆裝（碩士研究延伸）

同時考量回收利潤最大化與碳足跡最小化。Python API 目前載入釘書機資料（StaplerData），可比較六組求解器配置：

| 配置 | 概念 |
|---|---|
| NSGA-II Standard | 非支配排序與多目標搜尋 |
| NSGA-II Baseline | 同家族的另一實作，用於比較 |
| PSO+PPX | 粒子群結合前置關係保留交配 |
| NPSO | 多目標粒子群搜尋 |
| K&G | 拆裝規劃比較方法 |
| BlockGA | 區塊式遺傳搜尋 |

[原碼](../solvers/multi_objective)；[API 路由](../app/routers/disassembly.py)。NSGA-II 的兩組配置不計為兩個獨立演算法家族。

## 2. 軟體結構

求解器以不同 Python 模組及類別實作，各自有參數與演化方法；FastAPI 路由負責組裝相應求解器、執行搜尋及整理結果，未宣稱皆繼承同一基底類別。

- 單目標路由回傳站數、序列及歷史（比較端點則依各方法回傳比對資料）。
- 多目標路由回傳 `hypervolume`、`history`、`pareto_front` 及執行時間。
- 多目標 HV 使用累積最大值；最後顯示值代表搜尋歷史最佳值，不一定等於最後一代原始值。

## 3. API 入口

啟動方式見[首頁](../README.md)。Swagger UI：`http://127.0.0.1:8000/docs`。

| HTTP | 路徑 | 說明 |
|---|---|---|
| GET | / | 專案首頁 |
| GET | /scheduler/ | 裝配線平衡介面 |
| GET | /static/disassembly.html | 選擇性拆裝介面 |
| POST | /scheduler/optimize/ga | GA |
| POST | /scheduler/optimize/pso | PSO |
| POST | /scheduler/optimize/aco | ACO |
| POST | /scheduler/optimize/sa | SA |
| POST | /scheduler/optimize/compare | 四組比較 |
| POST | /disassembly/optimize/nsga2 | NSGA-II Standard |
| POST | /disassembly/optimize/nsga2_legacy | NSGA-II Baseline |
| POST | /disassembly/optimize/pso_ppx | PSO+PPX |
| POST | /disassembly/optimize/npso | NPSO |
| POST | /disassembly/optimize/kg | K&G |
| POST | /disassembly/optimize/block_ga | BlockGA |
| POST | /disassembly/optimize/compare | 六組比較 |

路由前綴由 [main.py](../main.py) 掛載。

## 4. 驗證與適用範圍

此 repository 為研究與互動應用原型。效能比較需保存案例資料、隨機種子、參數、軟體版本、硬體與重複實驗結果，並分別考察求解時間、解品質與多樣性。原先未附條件的平均秒數與「單一方法全面最佳」說法已移除。

已知待驗證事項：現行排程的自訂設定上傳／重設儲存路徑與讀取路徑不一致，使用自訂資料前須確認讀取來源；前端外部 CDN、輸入邊界及完整整合驗證也仍須依使用環境檢查。不將資料夾結構或 API 路徑核對當作端到端測試通過。

研究原始 MATLAB、後續 Python 應用與網頁展示之定位分開，不將 AI 協作應用誤列為獨立手刻的碩士原始程式。
