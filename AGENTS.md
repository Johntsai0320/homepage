# AGENTS.md — Homepage NAS 入口儀表板（Synology DS718+）

## 1. 專案範圍與目錄邊界
- **專案類型**：Synology DS718+（2GB RAM、Tailscale）Homepage 容器包裝與 GHCR 多架構映像發布 Repo（預設監聽 `3010`）
- **核心檔案與單一真相來源（SSOT）**：
  - `config/settings.yaml`、`config/widgets.yaml`、`config/services.yaml`、`config/bookmarks.yaml`：預設儀表板設定（`language: zh-Hant`、`title: NAS Services`）
  - `docker-entrypoint-nas.sh`：啟動時自動播種預設設定、保留使用者自訂設定，並於 `AUTO_SYNC_GITHUB=true` 時安全驗證來源並同步
  - `docker-compose.yml`：`mem_limit: 192m`、`memswap_limit: 256m`、`NODE_OPTIONS=--max-old-space-size=128`、不掛載 `docker.sock`
  - `.env.example`：`HOMEPAGE_VAR_*` 私網/Tailscale 位址隔離與所有 Compose 變數文件
  - `synology-docker-config.json`：Synology 匯入設定（環境變數集合須與 `docker-compose.yml` 一致）
  - `tests/test_homepage_init.py`：Entrypoint 行為、安全阻擋（惡意 `GITHUB_REPO`/`GITHUB_BRANCH`）、YAML 佔位符與 Synology JSON 一致性測試
- **嚴禁提交檔案**：`.env`（排除 `.env.example` / `.env.sample` / `.env.template`）、`config/logs/*`、`*.pem`、`*.key`、`cookies.txt`、`allcookie.txt`

## 2. 架構與安全不變量
- 私網 IP／Tailscale 位址須透過 `.env` 的 `HOMEPAGE_VAR_*` 注入，禁止寫死進 Git 追蹤的 `config/services.yaml`。
- `docker-compose.yml` 禁止掛載 `docker.sock`；`AUTO_SYNC_GITHUB` 預設必須為 `false`，避免重啟覆蓋使用者自訂設定。
- `.github/workflows/docker-publish.yml` 內所有 Action 必須鎖定 40-char 小寫 SHA；PR 僅執行 `verify` 與 `smoke`。
- 異動設定結構或 Entrypoint 行為時，須同步更新 [docs/feature-map/nas-ops.md](docs/feature-map/nas-ops.md)。

## 3. 跨平台一鍵驗收指令
- **敏感檔檢查（零憑證入庫）**：
  ```bash
  python3 - <<'PY'
  import os, re, subprocess, sys
  raw = subprocess.check_output(["git", "ls-files", "-z"]).decode("utf-8", errors="surrogateescape")
  files = [f for f in raw.split("\0") if f]
  allow_env_re = re.compile(r"(^|/)\.env\.(example|sample|template)$")
  deny_env_re = re.compile(r"(^|/)\.env(\.|$)")
  deny_ext_re = re.compile(r"\.(pem|key)$")
  bad = [f for f in files if (fn := f.replace("\\", "/").lower()) and ((deny_env_re.search(fn) and not allow_env_re.search(fn)) or os.path.basename(fn) in {"cookies.txt", "allcookie.txt"} or deny_ext_re.search(fn) or fn.startswith("config/logs/"))]
  sys.exit(f"Sensitive files: {sorted(bad)}") if bad else print("OK: 0 sensitive files")
  PY
  ```
- **Shell 語法與單元測試**（與 CI `verify` job 相同）：
  `sh -n docker-entrypoint-nas.sh && python3 -m compileall -q tests && python3 -m unittest discover -s tests -v`
- **容器煙霧測試**（於 CI `smoke` job 自動執行）：驗證 `/api/healthcheck`、首頁含 `"NAS Services"`、播種 4 份 YAML 且重啟不覆蓋自訂內容。

## 4. 已知踩坑與回歸清單
- `config/services.yaml` 的群組鍵順序須與 `config/settings.yaml` 的 `layout` 鍵完全一致，且所有 `{{VAR}}` 佔位符須於 `.env.example` 定義。
- `docker-entrypoint-nas.sh` 不可移除對 `GITHUB_REPO` / `GITHUB_BRANCH` 的參數注入防護。

## 5. 人機權責邊界
- **Agent 可自主執行**：維護 `config/*.yaml`、Entrypoint、測試、CI `verify` 檢查與文件，執行本地驗證與遠端 CI 追綠、產出 30 秒證據卡。
- **必須由老闆決策**：合併 PR 至 `main`、推送版本標籤（`v*`）觸發 GHCR 發布、維護 NAS 實機 `.env`（含真實 Tailscale／網域）。
