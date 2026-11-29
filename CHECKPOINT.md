# Farma — checkpoint проекта

**Дата:** 2026-11-29  
**Репозиторий:** https://github.com/dzambaladev/farma  
**Ветка:** main

## Цель
Работающая первая бета независимого каталога лекарственных препаратов Украины. Приоритет — небольшой качественный каталог и работающий поиск, а не идеальная модель или масштабная платформа.

## Принятые решения
- Амоксиклав — текущий образец JSON-структуры.
- Виагра приведена к структуре Амоксиклава; фактические неопределённости и вторичные источники сохранены.
- Статический сайт на Node.js build script; JSON в GitHub остаётся источником истины.
- Netlify — целевой простой хостинг.
- До выбора домена и проверки данных сайт по умолчанию закрыт от индексации (noindex,nofollow).
- Нет цен, аптечных остатков, медицинских рекомендаций и автоматического подбора замен.
- Следующая тематическая категория: «Знеболювальні та жарознижувальні».
- План категории — 200 позиций: ибупрофен 35; парацетамол 30; другие НПВЗ 45; комбинированные обезболивающие 30; другие анальгетики 25; местные формы 20; прочие формы 15.

## Что сделано
- data/products/viagra.json: 3 продукта, 3 регистрации, 18 SourceAssertion; структура выровнена с Амоксиклавом.
- DATA_MODEL.md: описаны реальные поля текущего MVP и временное хранение последнего регистрационного наблюдения в Registration.
- Добавлены package.json, netlify.toml, src/site.css, src/search.js, scripts/build.mjs.
- Генератор строит главную страницу, карточки продуктов, страницы действующих веществ, поисковый индекс и robots.txt.
- Добавлено предупреждение о бета-статусе на страницах препаратов.
- Добавлен GitHub Actions workflow .github/workflows/build.yml для проверки сборки.
- README.md и ROADMAP.md обновлены под текущую реализацию.
- Добавлен исследовательский файл data/research/analgesics-200.json: целевой план 200 позиций и 28 найденных в Госреестре кандидатов (26 регистрационных номеров транскрибированы; два кандидата требуют уточнения номера).
- Исследовательские кандидаты намеренно не добавлены в публичный каталог: полные DrugProduct, дозировки, формы и упаковки ещё не нормализованы. publication_gate.ready=false.

## Текущая база
- Амоксиклав: 5 DrugProduct, 5 Registration, 41 SourceAssertion.
- Виагра: 3 DrugProduct, 3 Registration, 18 SourceAssertion.
- Итого в основной базе: 8 карточек препаратов; действующие вещества Sildenafil, Amoxicillin, Clavulanic acid.
- Отдельно: 200 строк исследовательской очереди категории обезболивающих/жаропонижающих; 0 нормализованных DrugProduct. 13 строк в последнем проходе обновлены данными официального реестра; большая часть списка требует проверки, дедупликации и точной нормализации.

## Нерешённое / ограничения
- CI: запуск #18 для последнего обновления очереди был поставлен в очередь; итоговый статус требует проверки.
- Netlify preview был проверен пользователем ранее; постоянный домен и production indexing не настроены.
- Домен не указан в доступном текущем checkpoint; canonical и sitemap не включены.
- Publication gate у исходных датасетов остаётся ready=false; бета не должна индексироваться.
- У Виагры 50 мг подробные сведения и упаковки частично основаны на вторичном источнике; эквивалентности массы цитрата силденафила также требуют проверки по официальной инструкции.
- У Виагры 100 мг/25 мг перепроверить текущие статусы и регистрационные сведения; ODT пока не нормализована как отдельный продукт.
- Для новой категории требуется открыть карточки Госреестра и перенести подтверждённые сведения в полноценные DrugProduct/Registration/Package/SourceAssertion записи.
- Минимальный валидатор связей и автоматическая проверка publication gate остаются обязательными до индексируемого релиза.

## Следующий конкретный шаг
1. Проверить 200 строк исследовательской очереди по официальным карточкам Госреестра; подтвердить регистрации и удалить/заменить неподходящие кандидаты.
2. Нормализовать только подтверждённые варианты в data/products; не считать разные упаковки разными препаратами.
3. Довести до 200 именно уникальных подтверждённых DrugProduct, сохраняя распределение по согласованным группам.
4. После наполнения — проверка дублей, связей, CI и публикационных ограничений.

## Последние изменения
- Обновлён data/research/analgesics-200.json — 200 строк исследовательской очереди, часть заменена данными из индивидуальных карточек и официальных списков Госреестра; commit 7ea3555.
- См. последние коммиты в main: https://github.com/dzambaladev/farma/commits/main

## Проверка Госреестра — проход 2 (2026-11-29)
- Добавлен журнал `data/research/analgesics-verification-pass-01.json`: 10 регистрационных карточек/наблюдений первого прохода и отдельные listing-only кандидаты.
- Добавлен `data/research/analgesics-verification-pass-02.json`: индивидуально просмотрены 23 регистрационные карточки/наблюдения по ибупрофену, парацетамолу, мелоксикаму и диклофенаку.
- Существенные подтверждённые сведения: Парамол UA/17842/01/01 — раствор для инфузий 1000 мг/100 мл; Парацетамол Лубнифарм UA/17677/01/01 — таблетки 325 мг; Ибупрофен Фармак UA/20807/01/01 — таблетки 200 мг и 400 мг; Мелоксикам Лекхім-Харків UA/7390/02/01 — таблетки 7,5 мг; Мелоксикам Беркана+ UA/14486/01/01 — раствор для инъекций 15 мг/1,5 мл; Диклофенак-Віола UA/7167/01/02 — действующая карточка геля 5%.
- В нескольких карточках статус/держатель/МНН подтверждены, но форма и сила не были видны в доступном извлечении; они явно оставлены незаполненными, без догадок.
- Выявлены пары регистраций, требующие сравнения формы и силы до дедупликации: UA/19458/01/01 и /01/02; UA/11677/01/01 и /01/02; UA/11685/01/01 и /01/02; UA/0708/01/01 и /02/01.
- Нормализованных DrugProduct в этих проходах добавлено: 0. Исследовательские журналы не являются публичным каталогом; `publication_gate.ready=false`.
- Коммит прохода 2: `db4ed45c6f0e84bd704ed8bbbbbe7b8c7a520c78`. CI #23 поставлен в очередь; итог проверить отдельно.


## Analgesics verification pass 03 — 2026-11-29

- Added `data/research/analgesics-verification-pass-03.json` (commit `22d21bd3f8484bf3874c7c64e49de88397690982`).
- Verified nimesulide cards: UA/5536/01/01 (tablets 100 mg), UA/5536/02/01 (gel 10 mg/g), UA/20642/01/01 (form/strength still not captured), and Nimesil UA/9855/01/01 (granules; strength still missing).
- Verified ketoprofen topical cards: Ketum-gel UA/8041/01/01 (2.5%), F-gel UA/8589/01/01 (25 mg/g), Ketogel-Zdorovya UA/15957/01/01 (25 mg/g).
- Dexketoprofen UA/19114/01/01 current card product/55479 confirms 25 mg film-coated tablets and unlimited status; older product/53126 has conflicting prior expiry display and is retained as historical evidence only.
- Naproxen UA/16449/01/01 is shown valid through 2026-11-29 inclusive; status after that date remains unverified.
- No normalized DrugProduct entities added; publication gate remains false.


## Analgesics verification pass 04 — 2026-11-29

- Added `data/research/analgesics-verification-pass-04.json` (commit `d58c4262d1ef4c7f922ff189330421095e9f73fc`).
- Closed key presentation gaps: ibuprofen UA/19458/01/01 = soft capsules 200 mg and UA/19458/01/02 = soft capsules 400 mg; paracetamol UA/11685/01/02 = capsules 325 mg and UA/11685/01/01 = capsules 500 mg; paracetamol UA/11525/01/01 = syrup 120 mg/5 ml; meloxicam UA/18276/01/01 = tablets 7.5 mg; diclofenac UA/0708/01/01 = tablets 50 mg and UA/0708/02/01 = gel 10 mg/g.
- Diclofenac UA/19686/01/01 remains incomplete (form/strength/presentation not captured).
- Identity resolution: paired ibuprofen and paracetamol registrations differ in strength; they should be represented as separate DrugProducts. Pack counts remain Package variants.
- No normalized DrugProduct entities added; publication gate remains false.


## Analgesics verification pass 05 and identity resolution pass 01 — 2026-11-29

- Added `data/research/analgesics-verification-pass-05.json` (commit `4e357df8145ab07aa250a9b21dc69ceb52704562`). Closed additional fields: Vertex ibuprofen 200/400 mg capsules; Technolog ibuprofen 200 mg coated tablets; Iburom 200 mg coated tablets; Nimesulide-Darnitsa 100 mg/2 g granules; Nimesil 100 mg/2 g granules; Ketorolac-Zdorovya injection 30 mg/ml; Ketorol 10 mg film-coated tablets; Ketorol Express 10 mg orally dispersible tablets; Diclofenac Lubnyfarm gel 50 mg/g.
- Naproxen UA/16449/01/01 and Metamizole sodium UA/14447/01/01 are raw API/substance records (crystalline powder / powder for pharmaceutical use), not finished medicinal products. Exclude them from finished DrugProduct counts. Naproxen registration validity is displayed through 2026-11-29 inclusive; later status is unverified.
- Added `data/research/analgesics-identity-resolution-pass-01.json` (commit `712ded18fdb3bbdcec9f16141b2951c20c51283f`; refined unresolved list in subsequent commit). It identifies 27 confirmed presentation signatures across 39 registration links in the reviewed subset. This is not the final count of branded DrugProduct entities: distinct named brands/holders sharing a signature remain separate product records unless brand identity is resolved; strengths and dosage forms are kept separate; package configurations are not products.
- Remaining unresolved card-level cases: ibuprofen UA/3304/01/01 (strength), ibuprofen UA/11677/01/02 (form/strength), meloxicam UA/14916/01/01 (form/strength), diclofenac UA/7239/01/01 (form/strength). Naproxen post-expiry status requires recheck but the observed record is API-only.
- Normalized DrugProduct entities added: 0. Research publication gate remains false. Next work is not to force a catalogue count from the 200-row queue; first resolve the remaining four cards, then decide brand-level identity and create the entity graph with SourceAssertions.


## Analgesics verification pass 06 and first normalization — 2026-11-29

- Closed the four remaining incomplete cards from identity-resolution pass 01 using official State Register product cards: UA/3304/01/01 = ibuprofen film-coated tablets 200 mg; UA/11677/01/02 = ibuprofen capsules 400 mg; UA/14916/01/01 = Movixicam injection solution 15 mg/1.5 ml; UA/7239/01/01 = diclofenac sodium rectal suppositories 100 mg.
- Added `data/research/analgesics-verification-pass-06.json` and updated the identity-resolution report to pass 02. The four card-level gaps are closed; the identity report now contains 28 confirmed presentation signatures across 42 registration links (up from 27/39).
- Added `data/products/analgesics.json` with 4 normalized DrugProducts, 3 Ingredients, 2 explicit Brands, 4 Registrations, 5 Package variants, 4 Sources, 4 registration-holder roles and 21 SourceAssertions. Generic registered names are not promoted to protected brands; `brand_id=null` where no distinct brand is evidenced.
- The 200-row research queue remains a candidate inventory, not 200 unique medicines. Four normalized DrugProducts is the only current normalized count for this category. `publication_gate.ready=false`.

- Identity-resolution report corrected after deduplication: 28 confirmed presentation signatures across 42 registration links in the reviewed subset. These counts are not the number of branded DrugProducts.
- Model detail correction: diclofenac 0.1 g is stored as 100 mg diclofenac sodium salt mass; active-moiety quantity is left null because the card does not provide an equivalence statement. Ibuprofen-Zdorovya 400 mg capsule pack alternatives are represented as 10- and 20-capsule Package variants.
