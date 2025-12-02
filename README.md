# Ollama + Open WebUI Docker Setup

Официальный сайт Ollama: https://ollama.com/

Официальная документация Ollama: https://docs.ollama.com/


## Простой запуск Ollama и Open WebUI с помощью Docker Compose.

Склонировать репозиторий, создать необходимые папки и запустить контейнер можно, применив следующую команду:
```bash
# TODO 
git clone https://gitlab.avpt.ru/ml-team/ollama-webui-docker.git && cd ollama-webui-docker && mkdir -p ollama_data openwebui_data && docker compose up -d
```
## Проверьте работу:
```bash
# Проверить статус контейнеров
docker-compose ps

# Проверить логи Ollama
docker logs ollama

# Проверить доступность GPU
docker exec -it ollama nvidia-smi

# Проверить API Ollama
curl http://localhost:11434/api/tags
```

## 📥 Установка моделей

Список доступных моделей [**тут**](https://ollama.com/search)
```bash
# Проверка установленных моделей
docker exec -it ollama ollama list

# Загрузка через контейнер Ollama
docker exec -it ollama ollama pull llama2

# Или через REST API
curl -X POST http://localhost:11434/api/pull -d '{"name": "llama2"}'
```

## 🌐 Доступ к сервисам

- Open WebUI: http://localhost:3000

- Ollama API: http://localhost:11434

**Примечание:** Чат через веб-интерфейс (Open WebUI) доступен по адресу: http://localhost:3000. Для доступа к Open WebUI с другого компьютера, необходимо вместо `localhost` указать ip-адрес хоста, например: http://10.10.50.35:3000

## 🛑 Остановка

```bash
# Остановка контейнеров
docker compose stop

# Остановить и удалить контейнеры
docker compose down
```

## 💡 Примечания

- Модели сохраняются в папке ollama_data/

- Данные WebUI сохраняются в папке openwebui_data/

- Для работы без GPU удалите секции runtime: nvidia