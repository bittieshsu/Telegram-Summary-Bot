# Telegram 群組摘要機器人

收集 Telegram 群組的文字訊息，用 OpenAI 依排程或指令產生摘要。

![Telegram 群組摘要範例](example.jpg)

## 安裝

1. 在 BotFather 建立 Bot，並用 `/setprivacy` 設為 **Disable**，Bot 才收得到群組訊息。
2. 建立設定檔並填入 `TELEGRAM_BOT_TOKEN`、`OPENAI_API_KEY`、`OWNER_TELEGRAM_USER_ID`：

   ```bash
   cp .env.example .env
   ```

3. 啟動：

   ```bash
   docker compose up -d --build
   ```

4. 由 owner 帳號把 Bot 加入群組並設為管理員。owner 與訂閱者需先私訊 Bot `/start`，Bot 才能私訊他們。

只有 owner 加入的群組會被授權，其他人加入時 Bot 會自動離開。資料庫在 `./data/bot.db`。

## 設定

| 環境變數 | 預設值 | 說明 |
| --- | --- | --- |
| `DEFAULT_TIMEZONE` | `UTC+8` | 新群組時區 |
| `DEFAULT_CRON_EXPR` | `0 9 * * *` | 新群組排程 |
| `DEFAULT_MODEL` | `gpt-5.6-luna` | 新群組模型 |
| `DEFAULT_REASONING_EFFORT` | `default` | reasoning 程度 |
| `MAX_MESSAGES_PER_SUMMARY` | `10000` | 單次摘要最多訊息數 |
| `MIN_MESSAGES_TO_SUMMARY` | `8` | 自動摘要最低訊息數 |
| `MAX_SUMMARY_GAP_HOURS` | `24` | 訊息不足時，超過此時數仍會摘要 |
| `MESSAGE_RETENTION_DAYS` | `180` | 訊息保存天數 |
| `PREVIEW_WINDOW_HOURS` | `24` | `/preview` 的時間範圍 |
| `DAILY_USER_SUMMARY_LIMIT` | `0` | 一般使用者每日私訊摘要次數，`0` 為停用 |
| `OPENAI_MAX_OUTPUT_TOKENS` | `25000` | 輸出 token 上限 |

## 指令

### owner（在群組內）

| 指令 | 說明 |
| --- | --- |
| `/summary` | 摘要上次摘要後的訊息 |
| `/summary <條件>` | 依時間或主題摘要，例如 `/summary 這兩週討論露營的事` |
| `/preview` | 私訊預覽最近的摘要 |
| `/status` | 查看群組設定 |
| `/set_schedule <cron>` | 設定排程，例如 `0 9 * * *` |
| `/set_timezone <tz>` | 設定時區，例如 `Asia/Taipei` |
| `/set_model <model>` | 設定模型 |
| `/set_reasoning <level>` | 設定 reasoning 程度 |
| `/set_style <normal\|funny\|roast>` | 設定摘要風格 |
| `/set_auto <on\|off>` | 開關自動摘要 |
| `/set_channel <@channel\|chat_id\|off>` | 摘要改發到指定 channel（Bot 須為該 channel 管理員） |
| `/authorize_group` | 授權舊版既有群組 |

owner 也可以私訊 `/summary <條件>`，或用 `/user_summary_history` 查看使用者的摘要紀錄。

### 一般使用者（私訊 Bot）

| 指令 | 說明 |
| --- | --- |
| `/subscribe` | 訂閱群組的排程摘要 |
| `/unsubscribe` | 取消訂閱 |
| `/summary <條件>` | 取得群組摘要（需設定 `DAILY_USER_SUMMARY_LIMIT`） |

## 部署

推送到 `master` 時，GitHub Actions 會建置 image 推到 GHCR，再透過 SSH 在主機上用 Docker Compose 重啟。主機需先準備好部署目錄、`.env` 與 `data`。

在 GitHub 的 `production` Environment 設定：

- Variables：`DEPLOY_HOST`、`DEPLOY_PORT`、`DEPLOY_USER`、`DEPLOY_PATH`
- Secrets：`DEPLOY_SSH_KEY`、`DEPLOY_HOST_KEY`

## 補回舊訊息

Bot 讀不到加入前的訊息，可以用自己的 Telegram 帳號補回（API ID/hash 在 [my.telegram.org](https://my.telegram.org) 申請）：

```bash
export TELEGRAM_API_ID=123456
export TELEGRAM_API_HASH=your_api_hash
python3.14 -m app.backfill \
  --chat @group_username \
  --from 2025-01-01T00:00:00Z \
  --to 2025-02-01T00:00:00Z \
  --session ~/.local/share/telegram-summary-backfill
```

## License

[MIT](LICENSE)
