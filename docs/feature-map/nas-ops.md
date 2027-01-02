# NAS 維運 Feature Map — Homepage 入口儀表板

本文件定義 Homepage 容器之核心功能、設定隔離不變量與驗收判準。

## 1. 核心服務與不變量對照

| 功能 / 檢核項 | 檔案 / 端點（SSOT） | 預期行為與不變量 | 對應驗證方式 |
| --- | --- | --- | --- |
| 儀表板預設設定 | `config/{settings,widgets,services,bookmarks}.yaml` | `title: NAS Services`、`language: zh-Hant`；群組與 `layout` 對齊；佔位符皆於 `.env.example` 定義且替換後為合法 `http(s)://` URL | `test_yaml_configs_and_service_substitution` |
| Entrypoint 播種與保留 | `docker-entrypoint-nas.sh` | 空目錄自動播種 4 份 YAML；`AUTO_SYNC_GITHUB=false` 時重啟保留使用者自訂設定 | `EntrypointUnitTests` + CI `smoke` job |
| 遠端同步安全防護 | `docker-entrypoint-nas.sh` | 拒絕惡意 `GITHUB_REPO` / `GITHUB_BRANCH`（選項注入、`ext::`、`ftp://`、非法字元），且不導致容器崩潰 | `test_rejects_unsafe_git_source_without_crashing` |
| 容器資源與健康探針 | `Dockerfile` + `docker-compose.yml` | `mem_limit: 192m`、`memswap_limit: 256m`、`NODE_OPTIONS=--max-old-space-size=128`、無 `docker.sock`、`/api/healthcheck` 可達 | `test_compose_synology_json_and_env_parity` + CI `smoke` job |
| GHCR 多架構發布 | `.github/workflows/docker-publish.yml` | `main` / `v*` 推送才執行 `build`（`amd64` + `arm64`）與 `merge`；PR 僅跑 `verify` 與 `smoke` | CI `verify`、`smoke`（`build`/`merge` 應為 `SKIPPED`） |
| 敏感檔與日誌隔離 | `.gitignore` + CI `verify` | 0 個 `.env`、私鑰、`cookies.txt`、`allcookie.txt` 或 `config/logs/*` 入庫 | CI `Check for sensitive files` |

## 2. 端口規劃

- `3010`（容器內 `3000`）：`homepage`（避開 `novel:3000`、`uptime-kuma:3001`、`LibreTV:8080`、`vaultwarden:8200`、`nginx:8088/8443`）

## 3. 完成判準（Definition of Done）

- `verify`（含 `Check for sensitive files`、`sh -n docker-entrypoint-nas.sh`、`compileall`、`unittest`）與 `smoke` 全綠。
- `pull_request` 上 `build` 與 `merge` 正確顯示 `SKIPPED`。
- 所有 Action 鎖定 40-char SHA。
