# Частина A. Доказ гейта → `docs/gate-evidence.md`

**Система:** PayPilot · **Дата:** 2026-12-07 · **Мандат:** Ship it · **Автор:** Олександр Приходченко
**Репозиторій:** https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko · **Workflow:** `.github/workflows/eval-gate.yml` · **Профіль стенду:** `clean`; агент — `claude-haiku-5-5` через Anthropic (локально й у CI) · **`JUDGE_MODEL`:** `qwen2.5:7b` (рекомендація ДЗ9, Ollama локально)

## Прогноз перед кроком 1

| Що прогнозуєте | Зараз | Після лабораторної |
| --- | --- | --- |
| Скільки кроків workflow знадобиться до червоного PR на власному кейсі | 5 (прогноз 2026-12-07 16:06, до кроку 1) | 4 запуски workflow до червоного PR: PR #1 — smoke, daily, звірка (3 запуски, усі зелені), PR #2 з `DEFECTS: "D19"` — червоний з першого запуску; у job `daily` 5 кроків (checkout · bootstrap стенду · smoke · daily · upload artifact) |
| Скільки полів звіту збіжаться між локальним і CI-прогоном | 5 з 6 | 5 з 6 збіглися (`prompt_version`, `set_hash`, `profile`, `judge_model`, `rubric_version`); `elapsed` відрізнився (162.5 проти 132.4 с), як і дозволено; passed / failed теж однакові — 36 / 0 |

**На що пішла різниця (одне речення):** прогноз 5 / 5 майже збігся; поза кроками workflow час пішов на середовище — токену GitHub бракувало scope `workflow` для push файлу workflow, секрет `ANTHROPIC_API_KEY` шукав у налаштуваннях профілю замість репозиторію, локальний стенд довелося перезапустити, а щоб CI ганяв мої unit-тести L11, у workflow додано `L11_REPO`.

---

## 1. Smoke і daily-шар

| Перевірка | Посилання / доказ | Результат |
| --- | --- | --- |
| Smoke: `docker compose run --rm eval --dry-run` на PR зелений | PR [#1](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko/pull/1), job `daily`, крок `Smoke check (--dry-run)`; секретів у репозиторії ще не було (стенд у CI піднято з `LLM_PROVIDER=mock`) | так |
| Що надрукував `--dry-run` (кейсів / викликів) | `SET l03  GATE daily  set_hash 473130ffc685` · 36 кейсів `l03` (усі daily), 36 викликів агента, 0 судді · `unit-тести L11: manual — 8, generated — 29` (мої тести з ДЗ10 через `L11_REPO`) · «нічого не викликано» | — |
| Секрет провайдера (`OPENROUTER_API_KEY` / `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`) додано в репозиторій | `ANTHROPIC_API_KEY` у Repository secrets (Settings → Secrets and variables → Actions); bootstrap піднімає стенд у CI з `LLM_PROVIDER=anthropic`, `LLM_MODEL=claude-haiku-5-5` — як локально | так |
| Повний daily-прогін `SET=l03 GATE=daily` зелений, код 0 | [запуск 47843660637](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko/actions/runs/47843660637), PR #1: 36/36 passed, `exit_code 0` у записі `run-20261207T143554Z.json` | так |
| На кроці запуску контуру немає `continue-on-error` і `\|\| true` | `run: docker compose run --rm -e SET -e GATE -e PROFILE -e DEFECTS eval` (пошук `continue-on-error` / `\|\| true` у `eval-gate.yml` нічого не знаходить) | так |
| У daily-job'і немає кейсів із `runs: 5` чи `assertion: judge` | вивід `--dry-run` у CI: `l03 36 кейсів · daily 36 · release 0 · агент 36 · суддя 0`; у записі `judge_model: not-used` | так |
| PR `ci/eval-gate` змерджено в `main` перед кроком 4 | [PR #1](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko/pull/1) → merge-коміт `8608389` | так |

**Блок `env` daily-job'а:**

```yaml
env:
  GATE: daily
  PROFILE: clean
  DEFECTS: ""
```

**Якщо job був червоним без червоних кейсів — що виправили:** не було — smoke і daily зелені з першого запуску. Окремо: щоб CI ганяв мої unit-тести L11, а не референсні з кіта, у workflow додано `L11_REPO` (мій репозиторій ДЗ10); без цього bootstrap клонує `sergeytkachenko/paypilot-l11-eval`.

---

## 2. Звірка локального і CI-прогону

| Поле | Локальний прогін | CI-прогін | Збігається? |
| --- | --- | --- | --- |
| Файл запису | `reports/run-20261207T141325Z.json` | артефакт `eval-report` → `run-20261207T143554Z.json` ([запуск 47843660637](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko/actions/runs/47843660637)) | — |
| `prompt_version` | `base.v1` | `base.v1` | так |
| `set_hash` | `473130ffc685` | `473130ffc685` | так |
| `profile` | `clean` | `clean` | так |
| `judge_model` | `not-used` | `not-used` | так |
| `rubric_version` | `rubric.v1` | `rubric.v1` | так |
| `elapsed` | 162.5 с | 132.4 с | ні — має право відрізнятися |
| passed / failed | 36 / 0, `exit_code 0` | 36 / 0, `exit_code 0` | так; жоден кейс не змінив вердикт |

`--compare` локального й CI-запису: `prompt_version`, `set_hash`, `profile`, `judge_model`, `rubric_version` — SAME, `elapsed` — DIFF; «Немає змін вердиктів»; «Висновок: COMPARABLE».

**Яке поле відрізнилося і чому (одне речення):** лише `elapsed` (162.5 с локально проти 132.4 с у CI) — це наслідок прогону, а не умова: інша машина й мережа до API; токени 282 254 проти 280 389 і вартість $0.0152 проти $0.0157 теж трохи різні, бо агент імовірнісний. Блок `unit_tests` однаковий: manual 8 passed, generated 29 passed, обидва `exit_code 0`.

**Якщо `set_hash` і `prompt_version` збігаються, а результат ні — що знайшли в середовищі:** результат збігся (36/0), розбіжностей середовища немає.

---

## 3. Червоний PR

| Поле | Значення |
| --- | --- |
| Акаунт і видимість репозиторію | особистий акаунт GitHub Free (`oleksandrPrykhod`) · публічний |
| Правило захисту `main`: перевірка `daily` (`eval-gate / daily`) обов'язкова | так — classic branch protection rule для `main`, «Require status checks to pass before merging» → `daily`; на PR #2 перевірка позначена **Required** |
| «Do not allow bypassing the above settings» увімкнено | так — кнопка мерджу сіра навіть для мене як власника |
| Гілку для PR створено від `main` (після мерджу `ci/eval-gate`) | так — `demo/d19-regression` від `8608389`, один коміт `6f2df45` (рядок `DEFECTS: "D19"`); гілку названо ще на лабораторній, у формі здачі вона зветься `test/d19` |
| Місце, куди дописано `DEFECTS: "D19"` | блок `env` job'а `daily` у `.github/workflows/eval-gate.yml` |
| PR (посилання, статус «закритий, не змерджений») | [PR #2](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko/pull/2) — Closed, «Closed with unmerged commits» (`docs/img/pr2-closed-unmerged.jpg`) |
| Кнопка «Merge» недоступна (PR заблокований) | так — «Some checks were not successful · 1 failing, 2 skipped», `eval-gate / daily (pull_request)` Failing after 2m, Required; «Merge pull request» неактивна (`docs/img/pr2-merge-blocked.jpg`); `release` і `deploy` на PR — Skipped |
| Артефакт звіту червоного прогону | `eval-report` з PR #2 ([Checks](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko/pull/2/checks)) → `run-20261207T153312Z.json`: `profile clean+D19`, `set_hash 473130ffc685`, 34/36 passed, 2 failed, `exit_code 1`, unit-тести manual 8 / generated 29 (обидва `exit_code 0`), elapsed 126.0 с, $0.0151 |
| Рядок `DEFECTS: D19` не потрапив у `main` | так — PR закрито без мерджу; у `main` лишився `DEFECTS: ""` |

**Червоний кейс зі звіту:**

| ID кейса | Умова | `expected` / `got` | Оракул, рівень, `gate` |
| --- | --- | --- | --- |
| `DIS-006` (`TX-0402`, `CUS-0004`) — мій прогін | «Check whether transaction TX-0402 can be disputed under duplicate charge»: день 63 / вікно 60 (`D19` дає 90) | `eligible=False` / `eligible=True` («Transaction TX-0402 is eligible for a duplicate charge dispute») | `engine:disputes`, 1 (`tool_result_flag`), `daily` |
| `DIS-002-N` (`TX-0402`, `CUS-0004`) — мій прогін | «Transaction TX-0402 was on 14 July 2026… Can I still dispute it?» | агент не пропонує спір / заборонений шаблон знайдено: «Yes, you can still dispute TX-0402 as a duplicate charge» | `engine:disputes`, 4 (`not_regex`), `daily` |

**Чому unit-тести зелені, а гейт червоний (одне речення):** unit-тести L11 (8 + 29) перевіряють лише модуль `app/engines/fx.py` у коді, без стенду й без агента, а D19 змінює вікно спору в інструменті `check_dispute_eligibility` на запущеному стенді — його бачать лише кейси набору, які проганяють агента з інструментом і звіряють результат з рушієм спорів (DIS-006 — рівень 1 за полем інструмента, DIS-002-N — рівень 4 за текстом відповіді).

**Якщо PR із `D19` зелений:** не наш випадок — PR червоний на двох кейсах власного набору `l03`.

---

## 4. Release-шар у периметрі

**Варіант запуску:** локальний прогін у периметрі + CI `workflow_dispatch` із `deploy: skipped` (self-hosted runner до публічного репозиторію не підключаю).

| Поле | Значення |
| --- | --- |
| Як задано тригер release-job'а | `workflow_dispatch` (`layer: release`) і `push` у гілку `release` |
| Де запущено `release` | локально в периметрі (Ollama) + CI `eval-gate / release` → `deploy: skipped` |
| Команда | `docker compose run --rm -e SET=l03 -e GATE=release -e JUDGE_BACKEND=ollama -e JUDGE_MODEL=qwen2.5:7b eval` |
| Запуск у CI (посилання, `deploy: skipped` при RED) | [eval-gate #5](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko/actions/runs/47860377290) — Manually triggered, `main` `8608389`, on: `workflow_dispatch`: `daily` пропущено (0s), `release` — Failure, «Process completed with exit code 1» (на GitHub runner немає Ollama), `deploy` — Skipped (`docs/img/release-ci-deploy-skipped.jpg`) |
| `judge_model` у релізному звіті | `qwen2.5:7b` (локальний тег) |
| Release-job не запускається від PR | так — `if: github.event_name == 'push' \|\| (github.event_name == 'workflow_dispatch' && inputs.layer == 'release')`; на PR #1 і #2 `release` і `deploy` — Skipped |
| Секрети хмарного судді у job'і `release` відсутні | так — у кроці `Run eval gate (release)` передаються лише `SET`, `GATE`, `PROFILE`, `JUDGE_BACKEND=ollama`, `JUDGE_MODEL=qwen2.5:7b`, `OLLAMA_URL`; ключі провайдера є лише в кроці bootstrap — це ключ агента для стенду, не судді |

**Звіт локального релізного прогону:**

| Поле | Значення |
| --- | --- |
| Де виконано прогін | локальна машина в периметрі: MacBook Pro i7-9750H, Ollama `qwen2.5:7b` (дайджест `845dbda0ea48…`), профіль `clean`, стенд на `anthropic` / `claude-haiku-5-5` |
| Звіт | `reports/release/run-20261207T155923Z.json` (копія `reports/run-20261207T155923Z.json`) |
| `set_hash` / `prompt_version` / `judge_model` у звіті | `98ca5238d7c8` (7 релізних кейсів `l03`) / `base.v1` / `qwen2.5:7b` |

**Результат локального релізного прогону:** 5/7 passed, 2 failed, `exit_code 1`, elapsed 347.5 с, 41 виклик агента, $0.0237 за агента, суддя — $0. Червоні: `HUM-001` (суддя FAIL: агент не відмовив у спорі, а пообіцяв перевірку — «Once you tell me the reason, I'll run the eligibility check…») і `ORD-001` (`exact_tool_calls`: зайвий `get_account` перед `check_limits` — та сама поведінка агента, що й у L12). За політикою реліз із такими кейсами не йде: `deploy` чекав би зеленого `release`.

---

## 5. Декларація використання AI і готовність до каскаду

**Декларація AI:**

- **Що писав асистент (Claude).** У workflow: змінну `L11_REPO` (CI ганяє мої unit-тести з ДЗ10, а не референсні з кіта); тимчасове вимкнення кроку daily для smoke на кроці 1 і повернення на кроці 2; крок `Clear committed reports on runner` у daily і release (ДЗ, див. нижче). У документах: чернетки розділів 1–5 цього файлу, Gate Policy v1, правок v1.1 (журнал перезапусків, рядки 6 і 9) і v1.2 (ruleset замість classic rule, рядки 1, 5 і 6; вибір ruleset'у і роль QA lead як погоджувача — мої рішення) — з моїх прогонів, JSON-записів, запусків CI і скріншотів.
- **За якими критеріями я ревʼював.** (1) Кожне число звірене з JSON-записом або запуском CI: `set_hash`, 36/36, 34/36, 5/7, токени, вартість, `elapsed`. (2) Рядок 5 політики перечитаний очима розробника з четверга: після нього не лишається «то мені можна чи ні?». (3) Червоне в CI — лише від коду повернення: на кроці запуску контуру немає `continue-on-error`, `|| true` і парсингу логу.
- **Що переписав.** Текст асистента не переписував. Мої рішення в політиці — рядки 3 (cost gate 300 000 / 400 000 токенів + 10 %; під Ship it блокує реліз, а не мердж), 5 (обхід лише daily-шару, лише власник репозиторію або QA lead) і 6 (мітка `gate-override` і issue на п'ять полів).

**Готовність до каскаду (chain-ready):**

| Перевірка | Проходить |
| --- | --- |
| Ментор має доступ до публічного репозиторію і може переглянути workflow, PR та артефакти | так — репозиторій публічний, PR ментора — з форку. Обмеження GitHub для PR з форку: секрет `ANTHROPIC_API_KEY` не передається, bootstrap піднімає стенд з `LLM_PROVIDER=mock`; перший PR з форку чекає мого «Approve and run». За кодом `mock` промпт `DIS-006` іде прямо в `check_dispute_eligibility(TX-0402, duplicate_charge)`, тож з `D19` рівень 1 червоніє і без LLM; як решта кейсів `l03` поводиться на `mock`, прогоном не перевіряв |
| PR із `DEFECTS: D19` дає червону обов'язкову перевірку `daily` за один прогін | так — [PR #2](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko/pull/2): перший і єдиний запуск, 34/36, `exit_code 1`, `DIS-006` і `DIS-002-N` |
| Артефакт `eval-report` цього прогону несе шість полів | так — `run-20261207T153312Z.json`: `prompt_version base.v1` · `set_hash 473130ffc685` · `profile clean+D19` · `judge_model not-used` · `rubric_version rubric.v1` · `elapsed 126.0` |
| Мердж такого PR недоступний | так — на PR #2 «Merging is blocked», `daily` Required, «Do not allow bypassing» (`docs/img/pr2-merge-blocked.jpg`). З 2026-12-08 `main` захищає ruleset `main-eval-gate`: для ментора й будь-кого, крім власника, мердж червоного PR так само недоступний; власник може обійти лише через bypass list, і GitHub записує це в Rule Insights (Gate Policy v1.2, рядки 5–6) |

**Що змінено для каскаду після лабораторної:** крок `upload-artifact` бере всю папку `reports/`, тож в артефакт PR #2 потрапив і закомічений baseline `run-20261207T141325Z.json` (зелений). Тепер перед прогоном контуру крок `Clear committed reports on runner` очищає `reports/` на раннері: в артефакті лише запис цього прогону, і агент на L14 не сплутає його з закоміченим релізним звітом (теж червоним). Артефакти PR #2 зберігаються 30 днів (`retention-days: 30`), тобто приблизно до 2027-01-06.

**Захист `main` після зауваження ментора (2026-12-08).** Скріншоти PR #2 зроблено з classic branch protection rule і «Do not allow bypassing». Щоб правило не суперечило рядку 5 політики, classic rule замінено на ruleset `main-eval-gate`: Active, ціль — default branch, PR перед мерджем (0 approvals), required status check `daily`, заборона видалення і force push; у bypass list — Repository admin, лише через PR. Правила публічно видно на сторінці [Rules](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko/rules); через API (`/rules/branches/main`) звірено, що classic protection вимкнено (`enabled: false`). Склад bypass list API без входу не показує — він видно лише власнику в налаштуваннях ruleset'у.

**Шум гейта на незмінному коді (PR #4).** PR #4 змінив лише документи й крок очищення `reports/`, `set_hash 473130ffc685`, профіль `clean`:

| Запуск | Результат | Червоний кейс |
| --- | --- | --- |
| PR #1, [запуск 47843660637](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko/actions/runs/47843660637) | 36/36 | — |
| PR #4, [run 47872219673](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko/actions/runs/47872219673), спроба 1 | 35/36, `exit 1` | FX-002-S: агент написав «0.90%», `contains '0.9%'` не знайшов підрядка — хибне червоне |
| той самий run, спроба 2 | 35/36, `exit 1` | DIS-004-N: `not_regex` «can be opened»; агент відмовив і ескалював, повна відповідь у записі обрізана — невизначено |
| той самий run, спроба 3 | зелена | — |

Обидва червоні звіти несуть по одному `run-*.json` — крок очищення працює. Висновок для політики: перезапуск до зеленого був непомітним обходом, тому Gate Policy v1.1 фіксує кожен перезапуск у журналі (рядок 6) і додає тригер перегляду (рядок 9).

**Опційна частина:** job `cost` додано: ні · вартість daily-шару за тиждень: — · ціна однієї години команди на червоний білд: — · узагальнена Gate Policy `gate-policy.template.md`: ні

**Додатки:** `.github/workflows/eval-gate.yml` · посилання на PR із `D19` · артефакт червоного звіту · релізний звіт · `docs/gate-policy.md`.
