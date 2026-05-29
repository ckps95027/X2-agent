# 新竹科學園區 X 基地軟體大樓 (X2-agent)

本專案旨在為「新竹科學園區 X 基地軟體大樓」開發相關應用程式。設計脈絡與詳細資料請參閱 `project_context.md`。

## 開發環境規範

*   **語言**：Python **>= 3.11**（建議在根目錄放 `.python-version` 讓 uv 自動鎖版本）
*   **套件管理**：**強烈規定**必須使用 `uv` 與 `.venv` 建立虛擬環境，嚴禁弄髒系統 base 環境。
*   **程式碼風格**：使用 `ruff` 進行 lint 與格式化（格式化 + lint 一體，uv 生態系最佳搭配）
*   **測試框架**：使用 `pytest`

### 快速初始化
```bash
uv python pin 3.11          # 鎖定 Python 版本（產生 .python-version）
uv venv                     # 建立虛擬環境
uv add --dev ruff pytest    # 安裝開發工具
```

### 程式碼品質指令
```bash
uv run ruff check .         # lint 檢查
uv run ruff format .        # 自動格式化
uv run pytest               # 執行測試
```

---

## 分支策略

| 分支 | 用途 |
| :--- | :--- |
| `main` | 穩定版本，只透過 PR 合入 |
| `feature/xxx` | 新功能開發 |
| `fix/xxx` | Bug 修復 |

**工作流程**：開 feature branch → commit → push → 建立 PR → merge 進 main

---

## 💻 異地同步設定指南 (Remote Setup Guide)

如果您需要在另一台電腦上接續本專案的開發，請依照以下步驟設定：

### 步驟一：下載專案 (僅需執行一次)
請確認新電腦已安裝 [Git](https://git-scm.com/download/win) 與編輯器 (如 VS Code)。
打開終端機並輸入以下指令將專案下載到新電腦：
```bash
git clone https://github.com/ckps95027/X2-agent.git
```

### 步驟二：開發與上傳 (新電腦 -> 雲端)
當您在新電腦上完成開發後，請依序輸入以下指令將進度推送到雲端：
```bash
git add .
git commit -m "您的修改內容說明"
git push
```

### 步驟三：同步進度 (雲端 -> 辦公室電腦)
當您回到辦公室的電腦時，只需要在專案資料夾底下輸入：
```bash
git pull
```
這樣就能完美接續您在新電腦上開發的最新進度了！
