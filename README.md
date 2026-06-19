# STT_RAG_HSE_1Y_MAG_DATA — архив экспериментов и raw данных

Сестринский репо для [`../STT_RAG_HSE_1Y_MAG`](../STT_RAG_HSE_1Y_MAG) (основной код).
Здесь живёт всё что **не должно** разбухать кодовый репо: 56 директорий
отчётов, 91 CSV/JSONL прогона, локальные ASR-benchmark'и (~1 GB), исходное
аудио/видео (~2.4 GB, в .gitignore), транскрипты и анонимизированные записи
друзей.

## Структура

```
experiments/
  judge/
    v01/ … v15/        # промпт-версии 1-15 + sweep outputs каждой
    README.md          # хронология эволюции промпта
  asr/                 # ранние ASR eval кампании (compare_4_backends, etc.)

benchmarks/
  local/               # собственноручно собранные benchmark'и из лекций
                       # (формат manifest.json + audio/, см. scripts/build_asr_benchmark.py
                       # в основном репо)

transcripts/           # JSON-транскрипты лекций
  cnn_*.json           # CNN (4 ASR версии)
  recsys/              # RecSys курс
  *.txt                # plain-text дубликаты для grep

recordings/            # human-recorded benchmark от друзей (анонимизированы)
  speaker_001/ … speaker_004/   # 4 разных голоса (соответствие с
                                # исходными именами хранится только локально)
  shared/                       # script.txt/script.csv для начитки
  shared_dl_ml/                 # manifest'ы (с обезличенными именами)

audio/                 # mp3/wav лекций (в .gitignore, физически на диске)
video/                 # mp4 лекций (в .gitignore)

docs/
  judge_evolution.md   # narrative эволюции judge-промпта v1→v15
```

## Зачем разнесли

В основном репо `STT_RAG_HSE_1Y_MAG` оставлен только **код** + финальный
промпт (`prompts/judge/transcription_review_v15.yaml`). Всё что
exploratory — здесь. Это позволяет:
- держать main repo легким для клонирования
- не светить весь experiment trail при code review
- хранить личные данные (recordings) отдельно с собственной access политикой

## Как восстановить связь с main кодом

В основном репо есть `data/` директория, в неё код пишет/читает eval-артефакты.
Если хочешь воспроизвести прогон на текущем материале:

```bash
# Скопировать transcripts обратно (или симлинк)
ln -s /path/to/STT_RAG_HSE_1Y_MAG_DATA/transcripts STT_RAG_HSE_1Y_MAG/data/transcripts

# Аналогично для benchmarks
ln -s /path/to/STT_RAG_HSE_1Y_MAG_DATA/benchmarks/local STT_RAG_HSE_1Y_MAG/data/eval/benchmarks/local
```

## Анонимизация

Имена друзей-волонтёров (записывали голосовые для ASR benchmark'а) заменены
на `speaker_001/002/003/004`. Соответствие исходным именам — только в
локальной памяти автора проекта, в репо не коммитится.

Если друзья захотят отозвать согласие на использование — нужно удалить
соответствующую `speaker_*` директорию + строки в `recordings/shared_dl_ml/manifest_*.json`.
