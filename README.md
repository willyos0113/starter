# Docker Compose Full Stack: React + Flask + MySQL Product List

以 Docker Compose 一鍵部署的 full stack 商品清單應用：React 前端、Flask 後端、MySQL 資料庫。

## 架構

```text
瀏覽器 ──▶ react (nginx :80) ──/api/──▶ backend (Flask :5000) ──▶ mysql8 (:3306)
           host :8000                    host :5001                 host :3306
```

| 服務      | 說明                                                            | 對外連接埠 |
| --------- | --------------------------------------------------------------- | ---------- |
| `react`   | Vite 建置後由 nginx 提供靜態檔，並將 `/api/` 反向代理到 backend | `8000`     |
| `backend` | Flask API（`/api/health`、`/api/products`）                     | `5001`     |
| `mysql8`  | MySQL 8.0，資料存放於 volume `mysql8-data-full`                 | `3306`     |

## 專案結構

```text
.
├── backend/              # Flask API（Dockerfile、app.py、requirements.txt、test_app.py）
├── frontend/             # React + Vite（多階段 Dockerfile、nginx.conf）
├── compose.yaml          # 服務編排
└── .github/workflows/    # CI：後端測試 + 映像檔建置
```

## 事前準備

- Docker 與 Docker Compose v2

複製範本檔建立 `.env`，並把 `change-me` 改成自己的密碼：

```bash
cp .env.example .env
```

`compose.yaml` 會讀取以下變數：

```dotenv
MYSQL_ROOT_PASSWORD=change-me
MYSQL_DATABASE=testdb
MYSQL_USER=testuser
MYSQL_PASSWORD=change-me
```

> `.env` 含有密碼，請勿提交到版本控制（已列在 `.gitignore`）。`.env.example` 只放佔位值，可以提交。

## 啟動

```bash
docker compose up -d --build
```

啟動後可驗證：

```bash
curl http://localhost:5001/api/health
curl http://localhost:5001/api/products
```

也可透過前端的 nginx 代理存取：

```bash
curl http://localhost:8000/api/health
```

瀏覽器開啟 <http://localhost:8000> 即可看到商品清單。

## 常用指令

```bash
docker compose ps                  # 查看服務狀態
docker compose logs -f backend     # 查看後端日誌
docker compose logs -f react       # 查看前端日誌
docker compose logs -f mysql8      # 查看資料庫日誌
docker compose down                # 停止並移除容器（保留資料）
docker compose down -v             # 連同資料庫 volume 一併刪除
```

## 開發說明

- `backend` 以 bind mount 掛載 `./backend:/app`，修改後端程式碼會同步到容器內（Flask 需重啟容器才會套用：`docker compose restart backend`）。
- 前端修改後需重新建置：`docker compose up -d --build react`。
- 後端資料庫連線由環境變數控制：`MYSQL_HOST`、`MYSQL_PORT`、`MYSQL_DATABASE`、`MYSQL_USER`、`MYSQL_PASSWORD`。其中 `MYSQL_DATABASE`、`MYSQL_USER`、`MYSQL_PASSWORD` 沒有預設值，必須設定，否則後端會啟動失敗。

## 測試

```bash
cd backend
pip install -r requirements.txt
pytest test_app.py -v
```

## CI

推送到 `main` 時，GitHub Actions（`.github/workflows/cicd.yml`）會：

1. 在 Python 3.11 下執行後端 `pytest`。
2. 測試通過後，建置 `backend` 與 `frontend` 的 Docker 映像檔。
