# Gemini API для видео

Официальный источник: https://ai.google.dev/gemini-api/docs/video-understanding. Перед первым запуском проверь там имя модели и формат запроса: они меняются. На момент написания в документации — `gemini-3.8-flash`. Если в доке другое имя, бери его.

Ключ — в `GEMINI_API_KEY`, заголовок `x-goog-api-key`. Загрузи его из `~/.config/content-zavod/.env`, в чат не печатай.

## YouTube-ссылка (публичная, функция в превью)

```bash
set -a; . ~/.config/content-zavod/.env; set +a
curl "https://generativelanguage.googleapis.com/v1beta/models/<МОДЕЛЬ>:generateContent" \
  -H "x-goog-api-key: $GEMINI_API_KEY" -H 'Content-Type: application/json' -X POST \
  -d '{"contents":[{"parts":[
    {"text":"<промпт>"},
    {"file_data":{"file_uri":"<ссылка на YouTube>"}}]}]}'
```

Ответ — `candidates[0].content.parts[].text`. Разбирай через `jq -r`.

Лимиты: бесплатный тариф — до 8 часов YouTube-видео в сутки; только публичные ролики (не приватные и не «по ссылке»).

## Файл с диска

- До ~20 МБ всего запроса — `inline_data` (base64) вместе с текстом.
- Больше — Files API: resumable upload (`/upload/v1beta/files`), потом опрос `GET /v1beta/files/<name>` до `state: ACTIVE`, потом `generateContent` с `file_data: {mime_type, file_uri}`. Полный пример на curl — в документации выше.
- Сожми, если файл огромный: `ffmpeg -i in.mp4 -vf scale=-2:720 -crf 28 out.mp4`.

## Полезные параметры

- Кусок видео: `video_metadata: {start_offset: "60s", end_offset: "120s"}` рядом с `file_data`.
- Частота кадров: по умолчанию 1 кадр/с. Для хука подними `video_metadata.fps` (например, 5) — работает для файлов, не для YouTube-ссылки.
- Таймкоды в вопросе пиши как `MM:SS`.

## Промпт для разбора

> Посмотри видео целиком. Дай хронологию с таймкодами MM:SS: что говорит автор (близко к тексту), что показано на экране, какой текст виден. Отдельно: хук (первые 15 секунд), структура, призыв к действию. Если не уверен — пиши «не уверен», не придумывай.

## Если не вышло

- 400/403 — проверь ключ и имя модели.
- 429 — лимит; подожди или иди в локальный путь (Путь Б).
- Ролик приватный/с ограничением — скачай через `yt-dlp` и передай файлом, либо локально.
