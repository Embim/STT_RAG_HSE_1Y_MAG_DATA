# experiments/judge

15 итераций LLM-judge промпта на одной CNN лекции, 4 ASR-модели каждая.
Полная история — [docs/judge_evolution.md](../../docs/judge_evolution.md).

## Структура папки версии

Каждая `v<N>/` содержит:
- `prompt.yaml` — сам промпт (model_hints + system_prompt + json_schema)
- `judge_*.csv` — CSV-таблицы прогонов в canonical schema
- `judge_*.jsonl` — JSONL sidecars с reasoning trace на каждый chunk
  (главный артефакт для тюнинга — открываешь, читаешь как модель думала)
- `cnn_v<N>_4way_leaderboard/` — HTML отчёт сравнения 4 ASR (если был sweep)
- `judge_cnn_v<N>_*_<asr>_*/` — per-ASR child report (один на каждый из 4)

## Быстрая навигация

| Что хочешь | Куда смотреть |
|---|---|
| Финальный production prompt | `v15/prompt.yaml` |
| Сравнение 4 ASR на лекции | `v15/cnn_v15_4way_leaderboard/leaderboard.html` |
| Reasoning trace конкретного chunk | `v<N>/judge_*.jsonl` → grep по `chunk_id` |
| Что когда сломалось | `../../docs/judge_evolution.md` |

## Особые версии

- **v10** — первый «зрелый», но дал 23.5% parse_errors на Qwen3 →
  ложный leaderboard. Хороший «контр-пример» для презентации.
- **v12** — пик confusion: убрали один промпт-конфликт, открыли другой
  (truncation вместо runaway). Хороший пример как фикс может ухудшить.
- **v14** — переход от prompt-based к server-side фиксу
  (`--reasoning-budget=4000` в llama-server). Первая версия с 0% parse_errors.
- **v15** — финальная: то же что v14 + DS-сленг + decision tree.
