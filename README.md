# mistral-chat-example

Минимальный пример chat completion через официальный Python SDK Mistral AI
с моделью `mistral-small-latest`.

## Установка

```bash
pip install mistralai
```

## API-ключ

1. Зайдите в [La Plateforme / Studio](https://console.mistral.ai/api-keys).
2. Откройте раздел **API Keys** и нажмите **Create new key**.
3. Скопируйте ключ — он показывается только один раз.

## Запуск

```bash
export MISTRAL_API_KEY="ваш_ключ"
python main.py
```
