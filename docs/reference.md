# AANS 0.3 · Reference / Справочник

[English](../README.md) · [Русский](../README.ru.md) · [简体中文](zh-CN/reference.md) · [日本語](ja/reference.md)

## ASTER

Choose a series once. Its association helps with naming. Check the inventory for actual placement.<br>
Серию назначают один раз. Ассоциация помогает выбрать имя. Фактическое размещение смотрите в каталоге.

| Series / Серия | Association | Ассоциация |
| --- | --- | --- |
| `aster` | Control center | Центр управления |
| `veyra` | Network gateway | Сетевой шлюз |
| `caelis` | Cloud | Облако |
| `nerion` | Compute cluster | Вычислительный кластер |
| `thalor` | Storage | Хранилище |
| `oryx` | Recovery infrastructure | Резервная инфраструктура |

## AXIOMA

Use **Code** in a name and **Packet** in a transfer. The element names are mnemonic labels.<br>
В имени используйте **код**, в пакете — **слово**. Названия элементов помогают запомнить соответствия.

| Code / Код | Element / Элемент | Packet / Слово | Значение |
| --- | --- | --- | --- |
| `or` | Orvium | `compute` | Вычисления |
| `va` | Valeron | `storage` | Хранение |
| `ne` | Nexarium | `network` | Сети |
| `ae` | Aetheron | `ai` | Искусственный интеллект |
| `ke` | Kervium | `security` | Безопасность |
| `sy` | Sylion | `education` | Образование |
| `te` | Tervion | `testing` | Тестирование |
| `ar` | Archeon | `archive` | Архивы |
| `ve` | Vexion | `management` | Управление |
| `el` | Elvarium | `monitoring` | Мониторинг |
| `so` | Solvium | `automation` | Автоматизация |
| `ny` | Nyxeron | `research` | Эксперименты |

`none` is allowed only as the second role in a packet. Write `thalor-va-01` for `thalor storage none 01`.<br>
`none` допустимо только вместо уточнения в пакете. Строке `thalor storage none 01` соответствует имя `thalor-va-01`.

## Context / Контекст

| Field / Поле | Values / Значения |
| --- | --- |
| Scope / Пространство | 1–24 lowercase ASCII letters / 1–24 строчные латинские буквы (`a`–`z`) |
| Environment / Среда | `dev` development / разработка · `test` testing / проверка · `stage` staging / предпродакшен · `prod` production / эксплуатация · `lab` lab / лаборатория |
| Kind / Тип | `host` physical server / физический сервер · `vm` virtual machine / виртуальная машина · `ws` workstation / рабочая станция · `net` network device / сетевое устройство · `vol` volume / том · `db` database / база данных · `svc` service / сервис · `cl` cluster / кластер · `job` job / задание |
| Number / Номер | `01`–`99`, exactly two digits / ровно две цифры |

Use one ASCII space between fields, one record per line, lowercase names and no blank lines inside a packet. Keep the source registry and version alongside the packet.<br>
Между полями ставьте один обычный пробел. Каждая запись занимает отдельную строку. Имена пишутся в нижнем регистре. Пустых строк в пакете нет. Источник и версию передавайте отдельно.

[For people](en/people.md) · [For AI](en/ai.md) · [Для людей](ru/people.md) · [Для ИИ](ru/ai.md)
