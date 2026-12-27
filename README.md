
n8n workflow for service request validation, Telegram notifications, and error handling
# n8n Service Request Automation

Готова зв'язка автоматизації на **n8n** для прийому, валідації та маршрутизації сервісних заявок із окремим модулем обробки помилок.

## Архітектура

1. **Основний workflow (`service-request-workflow.json`)**
   - **Webhook (POST `/service-request`)** — приймає JSON-заявку (`name`, `phone`, `object`, `issue`).
   - **Validate & Format (JS Code node)** — перевіряє обов'язкові поля (`name`, `phone`), нормалізує номер телефону, додає дату/час (`uk-UA`) і формує готове повідомлення.
   - **Telegram Notification** — надсилає відформатовану заявку в робочий чат/групу.

2. **Обробник помилок (`error-handler-workflow.json`)**
   - **Error Trigger** — перехоплює будь-який збій в основному сценарії.
   - **Send Error Alert (Telegram)** — надсилає сповіщення з назвою workflow, проблемної ноди та текстом помилки.

## Як запустити локально

1. Імпортуйте обидва `.json` файли в **n8n** (`Workflows → Import from File`).
2. Додайте свої Telegram credentials та замініть `YOUR_TELEGRAM_CHAT_ID` на реальний `chat_id`.
3. У налаштуваннях основного workflow (`Settings → Error Workflow`) виберіть `Error Handler`.
4. Надішліть тестовий POST-запит:

```bash
curl -X POST http://localhost:5678/webhook-test/service-request \
  -H "Content-Type: application/json" \
  -d '{"name":"Олександр","phone":"+38 (099) 123-45-67","object":"СЕС Дніпро-1","issue":"Впала генерація на інверторі"}'
```
