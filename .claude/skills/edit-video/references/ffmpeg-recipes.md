# Рецепты ffmpeg для чернового монтажа

Скрипты пиши по месту (Python через `uv run`, Bash). Здесь — шаблоны, проверяй каждый на коротком куске.

## Что внутри исходника

```bash
ffprobe -v error -show_entries stream=codec_type,codec_name,width,height,r_frame_rate,sample_rate -of default=nw=1 in.mp4
ffmpeg -i in.mp4 -af silencedetect=noise=-35dB:d=0.15 -f null - 2>&1 | grep silence_
```

`noise` подбери по записи: шумная комната — −30 dB, тихая студия — −40 dB.

## Простая резка кусков (3–10 кусков)

```bash
ffmpeg -i in.mp4 -filter_complex \
"[0:v]trim=12.34:18.9,setpts=PTS-STARTPTS[v0];[0:a]atrim=12.34:18.9,asetpts=PTS-STARTPTS[a0];\
 [0:v]trim=20.1:27.5,setpts=PTS-STARTPTS[v1];[0:a]atrim=20.1:27.5,asetpts=PTS-STARTPTS[a1];\
 [v0][a0][v1][a1]concat=n=2:v=1:a=1[v][a]" \
-map "[v]" -map "[a]" -c:v libx264 -crf 18 -preset medium -c:a aac -b:a 192k -ar 48000 out.mp4
```

## Много кусков (сотни)

Длинная строка `filter_complex` падает. Сгенерируй её в файл и подай `-filter_complex_script graph.txt`. Строй граф скриптом из `cuts.json`.

## Кроссфейд 8–10 мс на стыках

Между кусками аудио: `afade=t=out:st=<конец-0.01>:d=0.01` на конце и `afade=t=in:d=0.01` на начале каждого куска, до `concat`. Видео на стыке — прямая склейка.

## Зум (punch-in) на куске

Кроп с центром на лице и возврат к исходному размеру. Для 125 %:

```bash
[0:v]trim=...,setpts=PTS-STARTPTS,crop=iw/1.25:ih/1.25:(iw-iw/1.25)/2+<dx>:(ih-ih/1.25)/2+<dy>,scale=1920:1080[v1]
```

`dx`, `dy` — сдвиг к лицу в пикселях (лицо выше центра — `dy` отрицательное). Положение лица смотри на кадре (`-frames:v 1`). Резкая смена, без анимации.

## Голос: шум, низ, компрессия, громкость

Два прохода: сначала измерь, потом примени.

```bash
# проход 1: замер
ffmpeg -i in.mp4 -af "highpass=f=80,afftdn=nf=-25,acompressor=threshold=-18dB:ratio=2.5:attack=15:release=150,loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json" -f null -
# проход 2: подставь measured_* из вывода в loudnorm (linear=true) и запиши файл
```

`afftdn` на сильном шуме даёт «водянистый» голос: убавь `nf` или оставь как есть. Слушай результат.

## Музыка под голос

```bash
ffmpeg -i voice.wav -i music.mp3 -filter_complex \
"[1:a]volume=-22dB[m];[m][0:a]sidechaincompress=threshold=0.03:ratio=8:attack=20:release=400[mc];[0:a][mc]amix=inputs=2:duration=first:normalize=0[a]" \
-map "[a]" mix.wav
```

Потом общий `loudnorm` до −16 LUFS (п.22a правил монтажа). Музыка — только с лицензией.

## Превью и финал

```bash
# превью
ffmpeg -i draft.mp4 -vf scale=-2:540 -c:v libx264 -crf 28 -preset veryfast -c:a aac -b:a 96k draft-preview.mp4
# финал
ffmpeg -i draft.mp4 -c:v libx264 -crf 17 -preset slow -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart final.mp4
```

## Типичные проблемы

- **Рассинхрон звука** на длинных записях: у исходника переменный fps. Сначала приведи к постоянному: `-vf fps=30 -af aresample=async=1`.
- **Щелчки на стыках:** нет кроссфейда или режешь не по тишине.
- **Слова обрублены:** увеличь запас на границах (п.35 правил).
- **Видео телефона повёрнуто:** `-noautorotate` не нужен, ffmpeg сам учитывает метаданные; если нет — `-vf transpose=1`.
