# Эволюция LLM-judge промпта v1 → v15

История 15 итераций промпта `transcription_review_v*.yaml`, который
оценивает качество русскоязычных ASR-транскрипций лекций по DL/ML/RecSys.

**Судья:** Qwen3.5-9B GGUF Q4_K_M на llama.cpp/server-cuda (RTX 5080, 16 GB).
**Material:** одна лекция «Глубинное обучение / CNN (31.01.26)»,
транскрибированная 4 ASR-моделями (whisper, qwen3-asr, vibevoice, parakeet),
итого 137 чанков на корпус.

## TL;DR

1. **v1-v9** — exploratory: пробовали разные JSON-схемы, severity-шкалы,
   formats — без серьёзного контроля reasoning loops.
2. **v10** — первый «зрелый» промпт с SGR (candidates + analysis + findings).
   Дал 23.5% parse_errors на Qwen3-ASR транскрипте → искусственный
   leaderboard где Qwen3-ASR победил (вообще-то его транскрипт ломал
   судью, а не был самым чистым).
3. **v11** — chunks 8K → 4K, надеялись что меньше материала = меньше
   loops. Улучшило до 6.6% parse_errors но не убило.
4. **v12** — убрали противоречие «куда писать reasoning» в промпте
   (root vs analysis vs free text). Загрузило судью на 2× findings (727
   vs 375), но parse_errors **выросли до 12%** — новый failure mode
   труrncation вместо loops.
5. **v13** — попытка `max_tokens 8000 → 20000`. На smoke test первый же
   adversarial chunk #003 ушёл в **20K reasoning runaway** за 4 минуты.
   Подтвердило: просто бюджет не лечит — модель находит способ
   зациклиться шире.
6. **v14** — **server-side `--reasoning-budget=4000`** в docker-compose
   для llama-server. После 4K reasoning токенов сервер физически
   вставляет `</think>` и форсирует JSON output. **0 parse_errors на 137
   чанках**, ровно как и заявлено в апстрим-документации llama.cpp
   ([discussion #21445](https://github.com/ggml-org/llama.cpp/discussions/21445)).
7. **v15** — quality polish: добавили DS-сленг (заобузить, тюнить,
   инферить, дропнуть) в whitelist + decision tree для классификации
   (бессмысленность → hallucination, искажённый термин → terminology,
   и т.д.). Total findings уменьшилось с 801 до 641 (-20%) за счёт
   отбрасывания false-positive шума, при этом **Q-Score у всех 4 ASR
   вырос на 7-11 пунктов**.

## Хронологическая таблица

| Версия | Главное изменение | Findings | parse_err | Top Q-Score | Что выявило |
|---|---|---|---|---|---|
| v1-v9 | exploratory, разные форматы | — | — | — | подбирали JSON-схему |
| v10 | первый «зрелый» SGR | 224 | ~10% | qwen3 **94.6** (артефакт!) | leaderboard rank — артефакт reasoning loops |
| v11 | chunks 8K → 4K | 375 | 6.6% | vibevoice 90.1 | размер chunk помогает но не лечит loop |
| v12 | убрали contradiction «куда писать reasoning» | **727** | **12%** ⚠ | whisper 75.6 | новый failure mode: truncation вместо loops |
| v13 | max_tokens 8K → 20K (smoke only) | — | — | — | модель использует весь бюджет на runaway, не лечит |
| **v14** | **--reasoning-budget=4000 (server-side)** | 801 | **0%** ✓ | vibevoice 73.6 | архитектурный фикс работает |
| **v15** | DS-сленг + decision tree | 641 | **0%** ✓ | **vibevoice 80.2** | quality polish без потери надёжности |

## Главные уроки

### 1. Server-side fix > prompt engineering для известных багов модели

`Qwen3.5 серия страдает от infinite reasoning loops` —
[официально известный баг](https://github.com/QwenLM/Qwen3.6/issues/145).
Мы потратили **5 итераций промпта (v10-v13)** пытаясь обойти его prompting'ом —
безрезультатно. **v14 решил за 1 строку** в docker-compose:

```yaml
asr-judge:
  command:
    - ...
    - --reasoning-budget
    - "4000"
```

`--reasoning-budget` физически вставляет `</think>` после N токенов в
reasoning. Промпт может быть любым — петля прервётся принудительно.

**Принцип:** если фикс возможен в инфраструктуре, не лечи симптом
промптом. См. [llama.cpp discussion #21445](https://github.com/ggml-org/llama.cpp/discussions/21445).

### 2. JSON-schema strict НЕ enforce'ится в reasoning mode

[llama.cpp issue #20345](https://github.com/ggml-org/llama.cpp/issues/20345):
> When `response_format` (JSON schema) is used with `enable_thinking: true`,
> grammar enforcement is completely inactive.

То есть GBNF-grammar из нашей schema **не работает** пока включён thinking.
Это объясняет почему v12 показал `recovered from truncation` errors —
output JSON оборвался посередине finding'а, хотя теоретически schema
должна была завершить структуру.

**Принцип:** не полагайся на grammar constraint с reasoning models —
парсер должен быть устойчив к мусорному JSON.

### 3. Демонстрация запрещённого паттерна **активирует** его

В v10 мы написали:
```
Запрещено: "Wait, X → Y? Maybe Y → X? Actually..."
```

В reasoning v11 модель писала:
```
*Wait, check "Reasoning" constraint:* "Запрещено: 'Wait, X → Y?...'"
*Wait, check "Reasoning" constraint:* "МАКСИМУМ 500 СЛОВ..."
*Wait, check "Reasoning" constraint:* "Сразу заполняй JSON..."
... 20 раз
```

Само упоминание слова «Wait» в инструкции триггерило модель проверять,
не пишет ли она «Wait». В v12 убрали demonstration, заменили на
позитивную формулировку:
```
Reasoning монотонный: каждый кандидат рассматривается один раз,
без возврата.
```

**Принцип:** в reasoning-моделях нельзя описывать антипаттерны
демонстрацией. Только позитивно («reasoning должен быть таким») или
constraint-decision tree.

### 4. Противоречивые инструкции = бесконечный loop

В v10/v11 мы говорили модели:
- «МАКСИМУМ 500 СЛОВ в reasoning» (write reasoning)
- «Сразу заполняй JSON, не разглядывай долго» (no reasoning before JSON)
- `additionalProperties: false` в schema (нет поля `reasoning` в JSON)

Это **физически невозможно одновременно** — модель не может ни
написать reasoning текстом (запрещено «Сразу JSON»), ни внутри JSON
(запрещено схемой), ни не написать (запрещено «МАКСИМУМ 500 СЛОВ»).
Reasoning trace показал точную точку срыва:

> *Wait, "Сразу заполняй JSON" suggests NO text before JSON.*
> *But "Reasoning: ... Максимум 500 слов".*
> *Conflict. I will prioritize the JSON structure but include a `reasoning` field in JSON.*
> *Where? `analysis` object? Or root?*
> *I will add `reasoning` at root level.*
> *Wait, I'll check if `analysis` is a required key. Yes.*
> *Okay, I will add `reasoning` at root level.*
> *Wait, one more thing: "WHITELIST..."*
> *(infinite loop)*

В v12 разрулили явно:
```
Стадия 1 — REASONING (это твой рабочий черновик)
Стадия 2 — JSON по schema (не дублируй reasoning внутри JSON)
```

**Принцип:** проверяй промпт на внутреннюю непротиворечивость.
Если модель находит conflict — она зациклится.

### 5. DS-сленг как false-positives

В v14 нашлись findings типа:
- «**заобузить** эту фичу» → hallucination (на самом деле от англ. **abuse**)
- «модуль.**трейн** или модуль.**эвал**» → terminology (устное `model.train()`)

Это нормальная DS-речь в живом курсе, не ошибки ASR. В v15 расширили
блок литературных приёмов разговорной DS-лексикой (`заобузить`, `тюнить`,
`инферить`, `катить`, `апнуть`, `дропнуть`, `захайпить`, и т.п.) —
false positives ушли.

**Принцип:** в domain-specific eval доменный сленг должен быть в
prompt explicit, иначе судья без контекста интерпретирует его буквально.

## Финальные ranking-и (3 чистые версии)

| Rank | v11 (с loops) | v14 (no loops, raw) | v15 (no loops, clean) |
|---|---|---|---|
| 🥇 | vibevoice 90.1 | vibevoice 73.6 | **vibevoice 80.2** |
| 🥈 | whisper 87.7 | whisper 72.3 | **whisper 80.1** |
| 🥉 | qwen3 87.4 | qwen3 65.6 | **qwen3 77.0** |
| 4 | parakeet 86.9 | parakeet 63.4 | **parakeet 73.8** |

**Vibevoice стабильно 1-я**, **parakeet стабильно 4-я** — порядок
**воспроизводим через все версии**, что валидирует методологию.

## Что в archive

```
experiments/judge/
  v1/  prompt.yaml                  — старые exploratory версии
  v2/  prompt.yaml
  ...
  v10/ prompt.yaml + judge_*.csv/jsonl + outputs/   — первый зрелый
  v11/ prompt.yaml + sweep артефакты
  v12/ prompt.yaml + sweep артефакты
  v13/ prompt.yaml (без full sweep — smoke провалил)
  v14/ prompt.yaml + sweep артефакты + leaderboard
  v15/ prompt.yaml + sweep артефакты + leaderboard   — финальный
  _legacy_pre_v10/    — самые ранние pilot прогоны
  _logs/              — sweep logs для воспроизведения хронологии
```

Финальный production-промпт (`v15`) живёт в **основном репо** как
[`prompts/judge/transcription_review_v15.yaml`](../../STT_RAG_HSE_1Y_MAG/prompts/judge/transcription_review_v15.yaml).
