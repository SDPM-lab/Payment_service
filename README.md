# payment_service
Demo service in microservice architecture

實驗室微服務架構示範中的付款（Payment）服務，負責付款紀錄與錢包。以 CodeIgniter 4 撰寫，並透過 [`sdpmlab/codeigniter4-roadrunner`](https://github.com/SDPM-lab/Codeigniter4-Roadrunner) 在 RoadRunner 上執行；除一般 REST API 外，也提供分散式交易（DTM）實驗用的 `api/vDtm` 路由。

> **專案狀態**：`main` 分支最後一次提交為 2023-07-26，之後沒有再更新，目前不再維護。

## 技術組成

| 項目 | 內容 |
| --- | --- |
| 框架 | CodeIgniter 4（`codeigniter4/framework` `^4`），PHP `^7.3 \|\| ^8.0` |
| 伺服器 | RoadRunner（`sdpmlab/codeigniter4-roadrunner`，設定檔 `app/.rr.yaml`） |
| 容器 | `payment-service`（`webdevops/php:8.1`，主機埠 `8083` 對應容器埠 `8080`） |
| 資料庫 | `payment_DB`（PostgreSQL 11.12，主機埠 `8330`）、`payment_test_DB`（PostgreSQL 11.12，主機埠 `8331`） |

## 指令

### 設定環境

將 `app/env` 複製為 `app/.env`，並取消 `DATABASE` 區段中 `database.default.*` 的註解，即可連線到 `payment_DB` 容器。

`payment-service` 容器啟動時會執行 `./rr serve`。`app/rr`（RoadRunner 執行檔）已在版本庫中，但未設定執行權限，若無法執行請先執行 `chmod +x app/rr`。

### 啟動開發環境

```bash
docker-compose up
```

### 關閉開發環境

```bash
docker-compose down
```

### 初始化安裝依賴（安裝依賴後須重啟容器）

```bash
docker-compose exec payment-service composer install
docker-compose restart
```

### 遷移資料庫結構到最新

```bash
docker-compose exec payment-service php spark migrate
```

會建立 `payment`、`wallet` 與 `history` 資料表。

### 執行資料表資料填充

```bash
docker-compose exec payment-service php spark db:seed PaymentServiceSeeder
```

`PaymentServiceSeeder` 會依序執行 `Payment` 與 `Wallet` 兩個 Seeder。

### 還原資料庫遷移至最舊

```bash
docker-compose exec payment-service php spark migrate:refresh
```

### 清除快取

```bash
docker-compose exec payment-service php spark cache:clear
```

### 執行單元測試

```bash
docker-compose exec payment-service vendor/bin/phpunit
```

### 重建環境

`reset.sh` 會依序執行 `docker-compose down -v`、重新啟動容器、migrate 與 `db:seed PaymentServiceSeeder`。

## 可用 API

路由定義於 `app/app/Config/Routes.php`。除 `GET /api/v1/` 外，`api/v1` 與 `api/v2` 路由都經過 `UserFilter`，需要以 `X-User-Key` 標頭指定使用者。

### `api/v1`

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| GET | `/api/v1/payments` | 付款清單，可帶 `limit`、`offset`、`search`、`isDesc` |
| GET | `/api/v1/payments/{id}` | 付款詳細資訊 |
| POST | `/api/v1/payments` | 建立付款（`o_key`、`total`） |
| PUT | `/api/v1/payments` | 更新付款（JSON） |
| DELETE | `/api/v1/payments/{id}` | 刪除付款 |
| GET | `/api/v1/wallet` | 取得錢包餘額 |
| POST | `/api/v1/wallet` | 儲值（`addAmount`） |
| POST | `/api/v1/wallet/compensate` | 錢包補償（`addAmount`） |

### `api/v2`

提供與 `api/v1` 相同的 `payments` 路由（GET / POST / PUT / DELETE），但 `payments/{key}` 的路徑參數為字串（`(:segment)`），`DELETE` 以訂單 key 找出要刪除的付款。

### `api/vDtm`、`api/vDtm/v2`

供分散式交易實驗使用、全部為 POST 的路由（經過 `UserDtmFilter`）：`payments/list`、`payments/show`、`payments/create`、`payments/update`、`payments/delete`、`payments/createOrderCompensate`，`api/vDtm` 另有 `wallet/show`、`wallet/create`、`wallet/compensate`。

## 專案結構

```
app/                       # CodeIgniter 4 專案根目錄（掛載到容器的 /app）
├── app/
│   ├── Config/Routes.php
│   ├── Controllers/v1/    # api/v1
│   ├── Controllers/v2/    # api/v2
│   ├── Controllers/Dtm/   # api/vDtm 與 api/vDtm/v2
│   ├── Filters/           # UserFilter、UserDtmFilter
│   └── Database/          # Migrations 與 Seeds
├── tests/                 # PHPUnit 測試（v1、vDtm）
├── .rr.yaml               # RoadRunner 設定
└── rr                     # RoadRunner 執行檔
docker-compose.yml
reset.sh
```

## 授權

`app/LICENSE` 為 CodeIgniter 4 app starter 附帶的 MIT License。
