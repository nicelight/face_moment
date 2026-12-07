---
description: Compact current Memory Bank state; historical task evidence stays in task records.
status: active
---
# Changelog

## [2026-12-07] Опубликована краткая политика обработки персональных данных

- По подтверждению владельца оператор — ИП Доманов Анатолий Александрович, обращения принимаются на magnet-nsk@bk.ru. [Политика](https://face.moment-studio.ru/client/prices-and-terms.html#privacy-info) описывает поиск, хранение в браузере и на сервере, передачу сведений о заказе в ЮKassa и права посетителя. Релиз `d48bb46` проверен на обоих доменах.

## [2026-12-07] Повторная проверка перед подачей в ЮKassa

- На основном домене `face.moment-studio.ru` доступны оферта, цены, условия выдачи и контакты. Тариф сервера соответствует опубликованным 350 ₽. Запрос из действующего backend подтвердил, что на единственной активной площадке «СПА Сибирь 1» нет активных фотографий. Галерея персональная и открывается после поиска по селфи. Формат демонстрации этого сценария предстоит согласовать с ЮKassa. [Требование о наличии товара](https://yookassa.ru/questions/q282/).

## [2026-12-07] Опубликована оферта, настроена цена фотографии

- Владелец утвердил 350 ₽ за каждый платный кадр, личную печать, скачивание и публикацию в личных некоммерческих соцсетях с соблюдением прав изображённых людей. Условия опубликованы в [оферте](https://face-moment.ru/client/prices-and-terms.html#purchase-terms) в релизе `f8ff78f` из исходников igorprod. [Руководство](runbooks/app_guide_ru.md#информация-для-покупателей).
- На nskserver настроен действующий тариф. Расчёт на тестовых наборах с рабочим тарифом проверен для 0, 1, 2, 5, 6, 20 и 21 платного кадра с добавлением бесплатного. Опубликованный HTML совпал с исходным на обоих публичных доменах. Реальные платежи и окончательная политика обработки данных остаются отдельными вопросами.

## [2026-12-07] Проверка сайта перед подключением ЮKassa

- На действующем сайте доступны [реквизиты ИП и контакты](https://face-moment.ru/client/feedback.html). На странице [цен и условий](https://face-moment.ru/client/prices-and-terms.html) указаны 350 ₽ за фото, выдача ZIP и порядок возврата. Оферта и политика обработки данных обозначены как незавершённые. [Требования ЮKassa к сайту](https://yookassa.ru/docs/support/payments/onboarding/arrangement).
- Проверка на nskserver в режиме чтения показала, что единственная активная площадка платная, а таблица `photo_tariff` пуста. В backend отсутствуют настройки `YOOKASSA_SHOP_ID`, `YOOKASSA_SECRET_KEY` и `YOOKASSA_RETURN_URL`. Статус договора и магазина в кабинете не проверялся.

## [2026-10-30] Информация покупателям на главной

- По решению владельца опубликованы описание JPEG, 350 ₽ за платное фото,
  получение/возврат, проекты условий и информации о данных, вымышленные
  контакты с явной пометкой. Реальный тариф и настройки платежей не менялись.
- `8f55e69` pushed/deployed; unit tests 110/110, isolated packaged smoke
  и 10 публичных HTTP-проверок PASS. HTML/CSS совпадают с target.
- Данные, env, модели и retention timer сохранены.
  [Деплой и ограничения](runbooks/server-deployment.md#verified-buyer-information-release--2026-10-30).

## [2026-10-07] Capture/retry deployment

- Deployed reviewed commit `47f9a19` to facecentral via exact Git bundle.
  Three application roles healthy; models loaded, public routes 9/9 and assets 5/5.
- Cached builds downloaded no dependencies. Existing schema, venue, volumes,
  environment and enabled retention timer preserved; migrate/initialize were no-ops.
- Retained separate release and exact-source rollback image tags. No production
  selfie/payment/email test writes. [Acceptance and image IDs](runbooks/server-deployment.md#verified-captureretry-follow-up--2026-10-07).

## [2026-10-07] Wave 16 / FT-013 capture/retry development closure

- Updated: root как explicit manual owner закрыл indexed
  [TASK-146..151](features/FT-013.md#sdd-design-gate) после применимых
  independent functional PASS и T3 semantic-pass. TASK-151 подтвердил
  preparing-order continuity: [functional PASS](../.protocols/TASK-151-T3-FT-013-W16/verification.md),
  [semantic-pass](../.protocols/TASK-151-T3-FT-013-W16/red-verification.md).
- Updated: [FT-013](features/FT-013.md) и [EP-004](epics/EP-004.md) имеют
  development lifecycle `verified`; текущий
  [feature semantic-pass](../.tasks/FT-013/FT-013-S-RED-VERIFY-final-report-docs-01.md)
  покрывает AC-001..014. [RTM](requirements.md#public-extension-rtm)
  согласована: REQ-PUB-001/002/006/007/008/009 verified;
  REQ-PUB-003..005 и FT-014..016 остаются verified без новых изменений.
  Исторический [FAIL](../.tasks/FT-013/FT-013-S-RED-VERIFY-final-report-docs-03.md)
  и прежний [PASS AC-001..009](../.tasks/FT-013/FT-013-S-RED-VERIFY-final-report-docs-02.md)
  сохранены. [План](tasks/plans/IMPL-FT-013.md), индексы и навигация
  отражают это решение; Planning Revision 4 и canonical specs не менялись.
- Fixed: ссылки на исторический FAIL в TASK-151 card, claim и текущих
  протоколах направлены на report 03. Native captured reports TASK-145/150
  и report 03 не переписывались.
- Runtime: текущий checkout `47f9a19`; существующий server deployment runbook
  сохраняет operator exception с включённым retention timer, проверкой уже
  текущего Alembic head и no-op initialization. Эта синхронизация не выполняла
  deployment; production payment/SMTP и fiscal proof отдельно не заявлены.
  Root выполняет post-sync lint/doctor до следующего handoff.

## [2026-10-07] Central public search/archive deployment

- Deployed exact `cf498fd` with full migration to `0033_promo_session_gallery`;
  existing venue, environment values and PostgreSQL/MinIO volumes preserved.
- Application roles ready; production recognition models loaded, public route
  acceptance passed. Operator restored the retention timer after startup.
- [Deployment record](runbooks/server-deployment.md#verified-public-searcharchive-release--2026-10-07)
  records current image and evidence. Real-shop YooKassa and SMTP remain
  unconfigured; deployment is not live-payment/fiscal or participant-photo E2E proof.

## [2026-10-06] Wave 15 / development closure FT-016 и EP-004

- Updated: root закрыл [TASK-144](tasks/TASK-144-T3-FT-016-W15.task.json)
  и [TASK-145](tasks/TASK-145-T3-FT-016-W15.task.json) после отдельных
  independent functional PASS и semantic-pass. Они подтверждают browser
  FT-016-AC-001/005; done TASK-137/138 подтверждают AC-002..004.
- Updated: [решение владельца](../.protocols/AUTONOMOUS-RUN/decision-log.md#wave15-closure-owner-decision)
  разрешило [FT-016](features/FT-016.md), [EP-004](epics/EP-004.md) и
  [RTM REQ-PUB-001..008](requirements.md#public-extension-rtm) development
  lifecycle verified. [Feature router](features/index.md),
  [epic router](epics/index.md), [plan](tasks/plans/IMPL-FT-016.md),
  [plan router](tasks/plans/index.md) и [root navigation](index.md#product-decomposition)
  согласованы. TASK-139 остаётся failed с неизменными отчётами; успешен только
  successor run. Production activation, fiscal issuance, real-shop SBP, SMTP
  и deployment не подтверждены. Root GENERAL владеет post-sync lint,
  strict doctor и bounded advisory.

## [2026-10-06] Wave 14 / browser purchase failed after final verification

- Updated: root записал [TASK-139](tasks/TASK-139-T3-FT-016-W14.task.json)
  `failed` после начальной попытки и двух ограниченных повторов. Финальная
  independent [functional проверка](../.protocols/TASK-139-T3-FT-016-W14/verification.md)
  выявила free-to-paid POST 422 без формы оплаты и отсутствие owner status GET
  после pending provider return и нового поиска. Ранее исправленные пути и
  [semantic-fail второй попытки](../.protocols/TASK-139-T3-FT-016-W14/red-verification.md)
  сохранены как историческая evidence; [BUG](bugs/public-photo-purchase-browser-continuation.md)
  направляет обычное FT-016 successor planning/review/readiness после возобновления.
- Updated: [FT-016](features/FT-016.md), [EP-004](epics/EP-004.md),
  [RTM](requirements.md#public-extension-rtm), [feature index](features/index.md),
  [historical implementation plan](tasks/plans/IMPL-FT-016.md) и
  [root index](index.md#product-decomposition) отражают 19 done
  (TASK-120..138) и TASK-139 failed. FT-013/014/015 verified; FT-016/EP-004
  planned. REQ-PUB-002/003/004 verified, REQ-PUB-001/005/006/007/008 planned.
  Browser FT-016-AC-001/005 и overall SUCCESS не заявлены. Текущий запуск
  остановлен с `HALT_FAILURE_BUDGET`; remote writes/deployment не было.
- Updated: для локального packaged smoke официальный Bookworm APT source
  переключён на HTTPS в обоих Docker build stages после наблюдавшегося
  несоответствия размеров пакетов при HTTP доставке. Почему и где применять
  проверку описано в [local test deployment](runbooks/local-test-deployment.md#packaged-smoke);
  локальный smoke PASS не заменяет browser acceptance. Task registry
  [index.json](tasks/index.json) уже ссылается на authoritative TASK-139,
  поэтому состав и зависимости задач не менялись.
- Next owner: root `/autopilot` выполняет post-sync lint и strict doctor и
  сохраняет failure halt; после возобновления оператором нужен обычный
  `/feature-to-tasks FT-016`, отдельный `/review-tasks-plan FT-016` и readiness.

## [2026-10-05] Wave 13 / server-confirmed paid delivery partial closure

- Updated: [TASK-138](tasks/TASK-138-T3-FT-016-W13.task.json) закрыта root
  scheduler после исправленного attempt 1, независимого
  [functional PASS](../.protocols/TASK-138-T3-FT-016-W13/verification.md) и
  отдельного [semantic-pass](../.protocols/TASK-138-T3-FT-016-W13/red-verification.md).
  FT-016-AC-003/004 подтверждают authenticated server payment truth,
  paid entitlement и selected bearer ZIP с исходным ready+3days.
- Updated: [FT-016](features/FT-016.md), [EP-004](epics/EP-004.md),
  [RTM](requirements.md#public-extension-rtm), [feature index](features/index.md),
  [implementation plan](tasks/plans/IMPL-FT-016.md) и [root index](index.md#product-decomposition)
  отражают 19/20 done (TASK-120..138). TASK-139 остаётся blocked до отдельного
  scheduler promotion. FT-016/EP-004 и REQ-PUB-001/005/006/007/008 planned;
  REQ-PUB-002/003/004 verified. Planning Revision 4 и task-plan APPROVE
  сохранены; contract/spec semantics не менялись.
- Next owner: root `/autopilot` выполняет post-sync lint/strict doctor, затем
  advisory `/tech-debt wave 13` и отдельный promotion pass.

## [2026-10-05] Wave 12 / payment initiation closed after resumed verification

- Updated: [TASK-137](tasks/TASK-137-T3-FT-016-W12.task.json) закрыта root owner
  после independent [functional PASS](../.protocols/TASK-137-T3-FT-016-W12/verification.md)
  и [semantic-pass](../.protocols/TASK-137-T3-FT-016-W12/red-verification.md).
  FT-016-AC-002 подтверждает ready paid ZIP admission, YooKassa TEST card
  redirect и frozen receipt payload; режим регистрации и выпуск фискального
  чека не заявлены. Исторический preflight stop сохранён в task evidence.
- Updated: [FT-016](features/FT-016.md), [EP-004](epics/EP-004.md),
  [RTM](requirements.md#public-extension-rtm), [feature index](features/index.md)
  и [root navigation](index.md#product-decomposition) отражают 18/20 done
  (TASK-120..137). TASK-138/139 пока blocked до отдельного scheduler promotion.
  FT-016/EP-004 и REQ-PUB-001/005/006/007/008 planned; REQ-PUB-002/003/004
  verified. Planning Revision 4 и task-plan APPROVE сохраняются.
- Next owner: root `/autopilot` выполняет post-sync lint/strict doctor,
  advisory `/tech-debt wave 12` и отдельный promotion pass.

## [2026-10-04] Wave 10 — Optional fullscreen second slide
- TASK-143 closed after independent AC-007 PASS: local toggle/duration, fixed
  fullscreen 4×3 gallery, timed opacity transition, late fill and direct replay.
- [Evidence](../.protocols/TASK-143-T2-FT-005-W10/verification.md):104 unit tests,
  five controlled-clock tests, three browser scenarios; Playwright CLI confirms
  Configuration/reload and landscape/portrait gallery without extra ACK/search.
- [Kiosk guide](runbooks/app_guide_ru.md#киоск-promo-и-qr) updated. Bounded
  second-slide implementation complete; broader deferred acceptance unchanged.

## [2026-10-04] Wave 9 — Authorized Promo gallery media
- TASK-142 closed after independent functional PASS and semantic-pass: fixed
  gallery membership, real display auth, issuing previews and reduced commons.
- [Evidence](../.protocols/TASK-142-T3-FT-005-W9/verification.md): HTTP denial matrix,
  unchanged all-table snapshots, strict legacy teaser route. Client TASK-143 next.

## [2026-10-04] Wave 8 — Fixed Promo gallery publication
- TASK-141 closed after independent AC-010 PASS: nullable gallery snapshot,
  additive initial/repeat response, no reselection and preserved legacy sessions.
- [Evidence](../.protocols/TASK-141-T2-FT-004-W8/verification.md): disposable migration
  roundtrip, atomic rollback and exact-repeat checks. FT-004 production acceptance
  remains deferred; FT-005 media/display continues.

## [2026-10-04] Wave 7 — Optional Promo gallery selection
- TASK-140 closed after independent AC-009 PASS: unchanged four teasers and full N,
  up-to-12 diverse matches, bounded same-venue commons across dates; phone scope preserved.
- [Evidence](../.protocols/TASK-140-T2-FT-004-W7/verification.md): 11 tests plus
  independent 100-case comparison. Persistence/media/client remain separate tasks.

## [2026-10-04] Wave 12 / free delivery verified; payment preflight blocked

- Updated: [TASK-136](tasks/TASK-136-T2-FT-015-W12.task.json) owner closure done
  после independent [functional PASS](../.protocols/TASK-136-T2-FT-015-W12/verification.md)
  отражено в [FT-015](features/FT-015.md). Все TASK-133..136 done;
  [feature semantic-pass](../.tasks/FT-015/FT-015-S-RED-VERIFY-final-report-docs-01.md)
  и явное owner completion приняты: FT-015 active/verified.
- Updated: [FT-016](features/FT-016.md), [EP-004](epics/EP-004.md),
  [RTM](requirements.md#public-extension-rtm), feature/root indexes согласованы
  с terminal queue: TASK-120..136 done (17/20), TASK-137..139 blocked.
  REQ-PUB-002/003/004 verified; REQ-PUB-001/005..008 planned — free subset
  закрыт, mixed paid profile/payment/delivery ещё требует FT-016.
- Blocking: [TASK-137 preflight stop](../.tasks/TASK-137-T3-FT-016-W12/TASK-137-T3-FT-016-W12-S-EXECUTE-final-report-docs-01.md):
  required YooKassa TEST merchant/fiscal configuration и authorization отсутствуют;
  implementation, provider calls и execution attempt не было. TASK-138/139
  dependency-blocked. [Checkpoint](../.protocols/AUTONOMOUS-RUN/status.md) сохраняет
  HALT_BLOCKING_QUESTIONS: после local TEST config и разрешения external test calls
  продолжить `/autopilot`, затем fresh `/exe TASK-137-T3-FT-016-W12`.
- Preserved: accepted Planning Revision 4/task-plan APPROVE, canonical specs,
  source и task/scheduler ownership. Это полный sync terminal boundary;
  FT-016/EP-004 planned, overall SUCCESS не заявлен. Root `/autopilot` владеет
  post-sync lint, strict doctor и advisory.

## [2026-10-04] Wave 11 / public order HTTP и free integration

- Updated: [FT-015](features/FT-015.md) отражает owner closure
  [TASK-135](tasks/TASK-135-T3-FT-015-W11.task.json) как done после independent
  [functional PASS](../.protocols/TASK-135-T3-FT-015-W11/verification.md) и
  [semantic-pass](../.protocols/TASK-135-T3-FT-015-W11/red-verification.md).
  AC-001 order HTTP/owner status/entitled ready link подтверждён; вместе с
  AC-003/004 это partial coverage, browser AC-002 ещё planned.
- Updated: [RTM](requirements.md#public-extension-rtm), [Epic](epics/EP-004.md),
  [feature router](features/index.md) и [navigation](index.md#product-decomposition):
  TASK-120..135 done (16/20), TASK-136..139 planned. FT-013/014 и
  REQ-PUB-002/003/004 verified; FT-015/016/EP-004 и остальные public REQ planned.
- Preserved: Planning Revision 4, current APPROVE reviews, canonical specs,
  task records и scheduler checkpoint. Post-sync lint/strict doctor, promotion
  и `/tech-debt wave 11` после gates принадлежат GENERAL/root.

## [2026-10-04] Wave 10 / private bearer ZIP streaming и expiry

- Updated: [FT-015](features/FT-015.md) отражает owner closure
  [TASK-134](tasks/TASK-134-T3-FT-015-W10.task.json) как done после independent
  [functional PASS](../.protocols/TASK-134-T3-FT-015-W10/verification.md) и
  [semantic-pass](../.protocols/TASK-134-T3-FT-015-W10/red-verification.md):
  AC-003 private bearer delivery/entitlement/expiry подтверждён, вместе с
  AC-004 это partial feature coverage; order HTTP/browser ещё planned.
- Updated: [RTM](requirements.md#public-extension-rtm),
  [Epic](epics/EP-004.md), [feature router](features/index.md) и
  [navigation](index.md#product-decomposition) отражают 15/20 done
  (TASK-120..134), TASK-135..139 planned. REQ-PUB-002/003/004 verified;
  REQ-PUB-007/008 и FT-015/016/EP-004 lifecycle planned.
- Preserved: Planning Revision 4, current APPROVE reviews, canonical specs,
  task records и scheduler checkpoint. Post-sync lint/strict doctor,
  promotion и `/tech-debt wave 10` после gates принадлежат GENERAL/root.

## [2026-10-04] Wave 9 / combined selection, ZIP runtime и завершение FT-014

- Updated: [FT-014](features/FT-014.md) active/verified после owner closure
  TASK-129, всех TASK-127..132 done и [feature semantic-pass](../.tasks/FT-014/FT-014-S-RED-VERIFY-final-report-docs-01.md).
- Updated: [FT-015](features/FT-015.md) содержит TASK-133 functional PASS и
  semantic-pass ZIP runtime/recovery/failure notification; AC-004 done,
  TASK-134..136 и feature lifecycle planned. FT-016/EP-004 остаются planned.
- Updated: [RTM](requirements.md#public-extension-rtm) отмечает REQ-PUB-003/004
  verified по полному accepted coverage; REQ-PUB-002 сохраняет verified,
  REQ-PUB-001/005..008 planned с подтверждёнными supplier subsets.
  [Epic](epics/EP-004.md), [feature router](features/index.md) и
  [navigation](index.md#product-decomposition) отражают 14/20 done, TASK-134..139 planned.
- Preserved: Planning Revision 4, current APPROVE reviews, canonical specs,
  task records и scheduler checkpoint. Post-sync lint/strict doctor, promotion
  и следующая handoff принадлежат GENERAL/root; `/tech-debt wave 9` рекомендован
  после успешных owner gates.

## [2026-10-04] Wave 8 / gallery, frozen orders и завершение FT-013

- Updated: [FT-013](features/FT-013.md) active/verified после closure TASK-126
  и [feature semantic-pass](../.tasks/FT-013/FT-013-S-RED-VERIFY-final-report-docs-02.md);
  все TASK-120..126 done, FT-013-AC-001..009 подтверждены.
- Updated: [FT-014](features/FT-014.md) отражает closure TASK-132 после
  functional PASS и semantic-pass frozen core; TASK-129 и feature verification
  ещё предстоят. FT-014..016 и [EP-004](epics/EP-004.md) lifecycle planned.
- Updated: [RTM](requirements.md#public-extension-rtm) отмечает REQ-PUB-002
  verified; REQ-PUB-001/003/008 сохраняют planned с проверенным FT-013 subset
  и незавершённым покрытием selection/purchase/delivery. [Navigation](index.md#product-decomposition)
  и [feature router](features/index.md) согласованы. Revision 4, accepted plans
  и canonical specs сохранены; post-sync gates/promotion принадлежат root owner.

## [2026-10-04] Wave 7 / previews, browser search, quote и paid/free administration

- Updated: [FT-013](features/FT-013.md), [FT-014](features/FT-014.md),
  [RTM](requirements.md#public-extension-rtm) и [navigation](index.md#product-decomposition)
  отражают уже записанные scheduler closures TASK-124/125/128/131 как done.
  Все имеют independent functional PASS; T3 TASK-124/128/131 — semantic-pass,
  TASK-125 — expert UX assessment. Feature evidence связывает свежие проверки
  private previews/executor, explicit search states, exact quote и staff free mode.
- Updated: оставшиеся TASK-126/129/132 и feature semantic verification ещё
  предстоят; features/REQ lifecycle planned, Planning Revision 4, accepted plans
  и canonical specs сохранены. Post-sync lint/strict doctor и promotion — owner.


## [2026-10-04] Wave 6 / публичный API и текущий результат

- Updated: [FT-013](features/FT-013.md), [RTM](requirements.md#public-extension-rtm)
  и [navigation](index.md#product-decomposition) отражают scheduler closure
  [TASK-123](tasks/TASK-123-T3-FT-013-W6.task.json) как done после independent
  [functional PASS](../.protocols/TASK-123-T3-FT-013-W6/verification.md) и
  [semantic-pass](../.protocols/TASK-123-T3-FT-013-W6/red-verification.md).
  Подтверждены own current result, scope/privacy/limits, native HTTPS,
  persisted paid/free supplier, Promo/QR и atomic rollback profile/result.
- Updated: TASK-124–126, preview/gallery и feature semantic verification ещё
  предстоят; feature/REQ lifecycle остаётся planned. Revision 4, accepted plans
  и canonical specs сохранены.

## [2026-10-04] Wave 4 / staff editor единого тарифа

- Updated: [FT-014](features/FT-014.md#execution-evidence--task-130),
  [RTM](requirements.md#public-extension-rtm) и [navigation](index.md#product-decomposition)
  отражают scheduler closure [TASK-130](tasks/TASK-130-T2-FT-014-W4.task.json)
  как done после independent [functional PASS](../.protocols/TASK-130-T2-FT-014-W4/verification.md).
  Operator/developer сохраняют и перезагружают authoritative Base/d1/d2/d3;
  ошибки validation/CSRF видимы и сохраняют confirmed values. Native browser
  checks обеих ролей и 1280/390, unit87 и mypy116 подтверждены.
- Updated: feature/REQ lifecycle остаётся planned; четыре оставшиеся задачи
  FT-014 и feature semantic verification ещё предстоят. Revision 4, accepted
  plans и canonical specs сохранены.

## [2026-10-04] Wave 3 / public profile, native search и tariff API

- Updated: [FT-013](features/FT-013.md), [FT-014](features/FT-014.md),
  [RTM](requirements.md#public-extension-rtm) и [navigation](index.md#product-decomposition)
  согласованы с scheduler closure TASK-121/122/127: done, independent functional
  PASS, для T3 TASK-121/127 также semantic-pass. Остальные задачи и feature
  verification ещё предстоят; features/REQ остаются planned.
- Fixed: TASK-121 numeric endpoints подтверждены после exact-equality и cosine
  clamp в [−1,1]; TASK-127 canonical tariff route подтверждён через HTTPS Caddy
  после matcher correction. Предыдущие FAIL и representative SFace large 0/0
  observation сохранены; native compression proof не даёт accuracy guarantee.
  Accepted plans/Revision 4 и canonical specs не изменены.

## [2026-10-03] Wave 1 / FT-013 camera and local selfie history

- Updated: scheduler закрыл [TASK-120](tasks/TASK-120-T2-FT-013-W1.task.json)
  как done после independent [PASS](../.protocols/TASK-120-T2-FT-013-W1/verification.md).
  [FT-013](features/FT-013.md) связывает camera JPEG/IndexedDB implementation
  с execution/claim/verification evidence; остальные шесть задач не завершены.
- Fixed: [index](index.md) и [backbone routing](spec-backbone.md#new-scope-design-routing)
  отражают уже завершённые design и 20 approved task cards FT-013–016 при
  Revision 4. Foundation, canonical contracts и прежняя evidence сохранены;
  feature/REQ lifecycle остаётся planned, feature semantic gate ещё предстоит.

## [2026-10-03] Execution readiness — TASK-106 evidence labels

- Fixed: три подписи существующего Attempt 1 в `.protocols/TASK-106-T3-FT-011-W4/progress.md` приведены к формату claim-linked evidence. Наблюдения, independent PASS, semantic verdict и lifecycle не изменены; ранняя синхронизация нужна для strict readiness новой очереди FT-013–FT-016.

## 2026-10-03 — Публичный поиск и покупка: задачи спланированы

FT-013–016 разложены в 20 indexed задач TASK-120–139: 7/6/4/3 самостоятельных
результата. [Планы](tasks/plans/index.md) переиспользуют profile/search,
quote/frozen-order и ZIP/bearer suppliers без повторного владения доказательствами.
Все четыре task-plan review — APPROVE, Planning Revision 4 сохранена.
Уточнён staff free-mode API; исправлены supplier `is_free` и native compression proof.
Только planning/docs; implementation, deploy, реальные email/payment и commit
не выполнялись.

## 2026-10-03 — Public extension: bounded SDD design

Приняты четыре коротких [subject contracts](index.md#public-extension-contracts):
profile А/Б, public search/gallery, frozen orders/ZIP и purchase/provider.
Gallery JPEG формируется по запросу без изменения no_faces/исторического backfill;
ZIP готовится до оплаты, ошибки вызывают automatic admin mail.
[Impact](spec-backbone.md#new-scope-design-routing) bounded: FT-013..016, Revision4
и Foundation сохранены; прежние tasks/evidence/approvals не менялись.
Следующий шаг — свежий `/feature-to-tasks FT-013`.

## 2026-10-03 — Публичный поиск и покупка: требования перед design

[PAYMENS_TS.md](../PAYMENS_TS.md) фиксирует принятый сценарий камеры сайта,
скрытого профиля А/Б, выбора 1–3 площадок, галереи, ЮKassa и архива. Общие
`no_faces` ограничены датами личных совпадений своей площадки и бесплатны;
защита архивов/исходников от удаления не добавляется. [PRD](prd.md) фиксирует
единый marginal тариф для operator/developer, cross-venue заказ, бесплатную
выдачу, email, ручной возврат, frozen quote и сохранение профиля/last visit.
Приняты IndexedDB JPEG Blob/960 px/quality 0.85 с проверкой качества,
quota warning с продолжением без удаления истории, снимаемый frontend watermark,
private originals и preview шириной не менее 320 px, оплата после готовности ZIP.
[Backbone](spec-backbone.md) отмечает готовность к `/prd-to-features` после
проверки clarified PRD/vocabulary; новый design ещё предстоит. Baseline/Revision 4 и Foundation
сохранены; impact не классифицирован, task lifecycle/approvals/evidence не менялись.

## 2026-09-16 — Уточнение серверного развёртывания

[Серверный runbook](runbooks/server-deployment.md) дополнен первым checkout,
проверкой хоста, отличиями server `.env`, созданием сотрудника, retention,
порядком миграций с остановленными writers и границами отката без backup.
В [VPS runbook](runbooks/vps-caddy.md) исправлено применение переменной
доверенного peer через пересоздание edge и добавлена диагностика FRP `502`.
Изменения только в документации; деплой не выполнялся.

## 2026-09-16 — Руководство приложения и единый набор runbook'ов

Актуальные действия сотрудников, киоска и телефона собраны в
[русском руководстве](runbooks/app_guide_ru.md); порядок локального запуска
остаётся в [локальном runbook](runbooks/local-test-deployment.md). Три файла
из `guides/` с историческими проверками и описаниями удалены вместе с папкой.
Ссылки активных контрактов, feature, task cards и навигации перенаправлены
на действующие runbook'и. Приложение и серверы не менялись.

## 2026-09-16 — Slower Promo paper entrance

Operator requested a twofold slower appearance of the four Promo photos.
Photo stagger and travel now use 540 ms and 2700 ms respectively; the fallback
CSS animation follows the same rate. QR remains sequenced after photo four, so
scan-ready confirmation now occurs after about 5.22 seconds rather than 3.06.
The client unit suite (82 tests) passed.

## 2026-09-16 — First venue from verified SFace assets

Approved post-migration initialization creates «СПА Сибирь 1» on `opencv_sface`
only when no venue exists. Native model loading/inference, actual embedding
dimension and combined asset SHA-256 precede atomic revision/venue/search-settings
publication. The staff create API reuses the same flow behind existing role/CSRF
checks. New venue defaults are GMT+7, YuNet .7, BlazeFace .5, similarity .38,
minimum query quality .5, quality version 1 and today-only search. Existing
venues, model selection and historical data are not changed. Backend gets a
read-only model mount; edge no longer waits for realtime readiness. See
[deployment](runbooks/server-deployment.md), [creation contract](contracts/boundary-map.md#staff-площадка-names)
and [regression coverage](testing/index.md).

## 2026-09-16 — Consolidated deployment operations

Deployment instructions now have one entrypoint:
[Server deployment](runbooks/server-deployment.md), with linked boundary
runbooks for [VPS Caddy/FRP](runbooks/vps-caddy.md) and
[local test deployment](runbooks/local-test-deployment.md). The obsolete
SERVER installation journal and parameter snapshot were removed; recovery and
local-development docs now link to the canonical procedures instead of copying
them. Default public-origin configuration and its regression expectations now
use face-moment.ru; no server configuration was changed in this documentation
update.

## 2026-09-16 — Bound display-client authentication limiter state

The public display-client limiter now checks an exhausted IP budget before
tracking another token digest, removes expired token/IP identities, and caps
each active-key set at 10,000 per process. New identities at capacity receive
`429`; known identities keep their normal per-token/IP limits. See
[Display Client Access](domains/display-client-access.md#authentication-contract).
Focused no-database limiter tests and mypy passed; the DB-backed auth suite
could not run because local PostgreSQL on port 55432 was stopped.

## 2026-09-16 — Rename local developer login

The local Docker staff account `tester` was renamed to `developer` without
changing its UUID, role or password hash. Existing browser sessions were revoked
and the ignored local credentials file plus local-development guide now use the
new login. No production account was changed.

## 2026-09-16 — Manual cleanup of orphan original uploads

«Медиа площадки» now offers operator/developer a confirmation-gated cleanup of
unreferenced `candidates/` originals across all venues. The backend excludes
new staging with a PostgreSQL advisory lock, waits for in-flight admissions,
compares paged MinIO keys with committed Photo references and reports checked/
deleted counts. Uploads return retryable `503` while cleanup holds the lock.
No schema migration or background job state is added. See
[Photo Admission](domains/photo-admission.md) and
[Staff Venue Media](contracts/photo-inventory-api.md#candidate-original-cleanup).
Validation: 8 focused disposable-DB admission/media tests, 80 client unit tests,
the operator confirmation browser test and mypy over 107 source files passed.

## 2026-09-16 — Address Promo media by session and Photo

Display media now loads one session by `session_id` and checks its СПА plus
teaser `photo_id`; signed references and historical-session scans are removed.
Phone media now uses the active access cookie plus `{photo_id}` and checks the
same issued session directly; the shared HMAC media-reference code is removed.
No schema migration is needed. Validation passed: mypy over 106 source files,
80 client unit tests, 64 focused phone/display backend tests, and the native
two-СПА PostgreSQL/MinIO integration path.
Local mounted-source backend and realtime roles were restarted healthy; no
managed local kiosk process was present to reload.

## 2026-09-16 — Apply preview pHash migration to local Docker runtime

Explicit operator request: applied `0026_advertising_playlists ->
0027_preview_phash` to the existing local `face-moment` Compose database using
the current repository migrations in a one-off migrate container. Preserved
`.env.testing` and `.protocols/local-testing/compose-source.yaml` runtime setup.
Restarted backend, background-worker and realtime to load mounted current source;
all three are healthy and their `/healthz` endpoints report `ready: true`.
Both model-consuming roles report loaded models and completed recovery (0 recovered).
Photo processing states remain 35 ready and 12 no_faces, all with null pHash;
no backfill or reprocessing was performed. These legacy ready Photos are now
excluded from new searches. This was a local deployment, not a remote-server update.

## 2026-09-16 — Persist preview pHash outside realtime search

Operator-authorized KISS change: compute pHash v1 when creating the preview,
persist it in the existing Photo/revision state, and load it directly in exact
search. No backfill or reprocessing of old photos; null hashes exclude a Photo
from new search results and N. Four-teaser diversity stays unchanged.
See [Photo Processing](domains/photo-processing.md) and
[Realtime Search](domains/realtime-search.md). Migration: `0027_preview_phash`.
Validation: 60 focused processing/Promo/diagnostics tests passed on disposable
PostgreSQL/MinIO, including migration downgrade/re-upgrade, null/zero/full-range
hashes, repeated search without media reads and transactional publication.
Mypy and Python package build passed. Existing runtime/database were not upgraded.
Evidence: [.tasks/preview-phash/pytest.log](../.tasks/preview-phash/pytest.log).


## [2026-09-16] Подготовлено исправление IP и публичного origin в прокси

- [Public proxy contract](contracts/qr-continuation-api.md#public-proxy-identity-operator-decision-2026-09-16):
  VPS сохраняет публичный Host и задаёт XFF из адреса посетителя; внутренний
  Caddy принимает `face-moment.ru`, доверяет только заданному FRP peer
  и передаёт один проверенный IP приложению на всех маршрутах.
- Старый hostname сохранён для WSS/SSH control channel; публичный DNS обслуживает
  REG.RU. Backend rate limit и Origin-проверка не ослаблялись.
- Настройка `FACE_MOMENT_FRP_PROXY_IP` отделена от доверенного IP edge для
  Uvicorn. Перед деплоем нужно заменить placeholder `192.0.2.1` фактическим
  адресом FRP/Docker ingress, как описано в [VPS Caddy runbook](runbooks/vps-caddy.md).
- Изолированный тест двух Caddy подтвердил публичный origin, отдельные лимиты
  посетителей, отказ поддельному XFF и сохранение localhost-доступа.
  Изменения подготовлены локально; на серверах ничего не применялось.

## [2026-09-16] Проверен SSH-доступ пользователя приложения

- [Server deployment runbook](runbooks/server-deployment.md#topology-and-access):
  для деплоя использовать `ssh -l facemoment facecentral`, каталог
  `/opt/face-moment`. SSH-ключ рабочей машины добавлен оператором; вход,
  группы `docker`/`sudo` и доступ к Docker проверены. Обычный alias продолжает
  входить под `face`; системные sudo-команды требуют интерактивного пароля.
- Доступ готов, но актуальное развёртывание приложения ещё предстоит:
  старый checkout и частично работающие контейнеры не считаются готовым deploy.

## [2026-09-16] KISS-восстановление клиента после зависшего realtime-запроса

- [Realtime contract](contracts/realtime-attempt-api.md#bounded-client-waiting-and-realtime-io):
  watchdog клиента 20 секунд (увеличен с 10 по уточнению оператора) охватывает
  подготовку запроса, fetch и JSON body;
  abort возвращает рекламу и разрешает новый capture, поздний ответ игнорируется.
  Серверный default остаётся 7000 мс, без гарантии общего HTTP-дедлайна.
- Только realtime: DB connect/pool/lock wait 3 секунды, SQL/TCP timeout по
  realtime deadline; MinIO connect/read 2 секунды без SDK retries.
  Native hang по-прежнему требует ручного restart; новых процессов нет.
- Проверки: `npm run test:unit` — 80 passed; mypy — 106 source files без ошибок.
  На временном PostgreSQL прошли 41 профильная Python-проверка из
  `test_realtime_io_timeouts.py`, `test_realtime_orchestration.py`,
  `test_realtime_startup_recovery.py`, `test_realtime_attempt_integration.py`
  и `test_model_asset_admission.py` (40 в общем запуске, startup recovery после
  исправления устаревшего fixture — отдельным запуском). MinIO stalls проверены
  локальным HTTP fixture, без обращения к рабочим объектам.
- Для повторения Python-проверок: `uv run --locked --env-file .env.local python
  -m pytest` с указанными файлами; нужен доступный изолированный PostgreSQL.
  Рабочие сервисы в рамках этого исправления не перезапускались.

## [2026-09-16] Добавление экрана с выбором площадки

- По запросу оператора добавлена форма «Добавить экран» в «Экраны»: название,
  обязательный выбор активной площадки, создание и отмена. Каждый экран получает
  свой token через существующий owner; несколько экранов одной площадки разрешены.
- Карточка показывает название площадки; UUID остаётся в таблице. API защищён
  session/CSRF и operator/developer, отклоняет неизвестные/неактивные площадки.
- [Контракт и проверки](domains/display-client-access.md): реальная DB/API
  проверка scope, отдельных токенов и сохранности существующих экранов.
- 6 Python/API и 2 JS проверки прошли; mypy — 106 файлов без ошибок.
  Локальный backend перезапущен, Caddy validated/reloaded. HTTPS форма, JS asset
  и отказ POST с неверным UUID проверены; тестовые экраны в рабочей БД не создавались.
  Изолированный PostgreSQL с тестовыми данными удалён.

## [2026-09-16] Список часовых поясов при создании площадки

- По запросу оператора свободное поле заменено списком GMT+1…GMT+10,
  default GMT+7. Значения `Etc/GMT-N` дают соответствующие фиксированные
  положительные смещения; существующие площадки не менялись.
- Проверены все десять смещений через ZoneInfo, выбор default, mypy и JS
  формы. Изменение применено перезапуском локального backend.

## [2026-09-16] Создание площадки через админку

- По подтверждению оператора добавлены кнопка, форма названия/часового пояса и
  POST `/api/serving/spas`. Общая revision назначается сервером; свои настройки
  поиска создаются в той же транзакции. Права operator/developer и CSRF обязательны.
- [Контракт](contracts/boundary-map.md#staff-площадка-names): defaults и ошибки.
  Проверки: `tests/serving_control/test_spa_creation.py` (изолированный PostgreSQL)
  и `tests/client/test_spa_creation.mjs` (форма, CSRF, повторная отправка, ошибки).
- 3 PostgreSQL/API и 4 JS проверки прошли, mypy — 106 файлов без ошибок.
  Применено на локальном стенде: backend restart, Caddy reload. HTTPS форма и
  POST validation проверены; рабочие площадки/данные не создавались и не менялись.

## [2026-09-16] Functional multi-venue runtime

- Direct operator request, without a new DevRails queue: aligned product,
  architecture, boundary, processing and lifecycle docs with PRD Multi-venue
  operation, FR-SRCH-01, NFR-ARCH-01 and AC-27.
- Model consumers resolve one shared eligible revision across active venues.
  Empty/conflicting selection fails explicitly. Creation rejects another
  active revision; global switches serialize with creation/admission and guard
  every venue before atomically changing all pointers. No migration/data reset.
- Local preprocessing application supports multi-venue snapshots. Existing
  per-venue settings/search/worker paths, one realtime slot and sequential
  worker are retained. Historical data and inactive Calibration remain intact.
- 69 focused tests passed, including native two-venue PostgreSQL/MinIO/SFace
  search/Promo/QR, production lifecycles twice, conflict startup and cross-venue
  busy. Mypy passed for 106 source files. Updated the existing rename test to
  match the current Library venue links.
- [Verification scope](testing/index.md#functional-multi-venue-operation-ac-27)
  and [local test deployment](runbooks/local-test-deployment.md).
- Fresh dependency image build failed its downloaded-package SHA-256 check;
  the check was not bypassed. Packaged runtime verification uses current source
  layered on the previously working local image, with a recorded build limit.
- Two-venue packaged smoke passed, including actual container/dependency
  restarts and HTTPS. Existing local backend/realtime/worker were restarted and
  are healthy; existing display token/config and HTTPS probes passed. Before/after
  hashes preserve 42 Photos, settings, tokens, all 54 prior Attempts, 26 prior
  sessions and 270 prior objects. Two new sessions appeared through ongoing
  local activity; prior rows were independently compared unchanged. No test
  venues or revision changes were made in the working database.
- [Detailed evidence](../../.protocols/multi-venue-report.md): checks, local
  preservation and build limitation. All owned temporary test resources removed.

## [2026-09-16] Venue advertising playlists

- Added local screen configuration for an advertising caption and numeric text
  size (8–200 px), replacing three presets while preserving legacy values.
  Plain text overlays all advertising media at top left, hides outside
  advertising and persists in the kiosk's existing localStorage.

- Operator-approved Promo entrance: four staggered paper-card arrivals, then
  matching QR arrival, then text pressed into place one second after QR settles.
  Timing refined by operator: photo travel/stagger 50% longer (1350/270 ms),
  text duration subsequently increased to 6000 ms with linear easing so motion
  no longer settles early; full sequence approximately 10 seconds.
  Authored layout/reduced motion preserved; display ACK/timer follow actual
  QR entrance completion (~3.06 sec).

- Operator presentation update: finished Promo fades to black in 3 seconds,
  then advertising reveals in 1 second after its first material is ready.
  Existing server session/QR/ACK and advertising crossfade settings are preserved.

- Operator refinement: removed global advertising navigation/dashboard entry;
  each screen card now opens its venue playlist with «Реклама» below token copy.
  Playlist back navigation returns to «Экраны»; venue ownership is unchanged.

- Operator-approved direct KISS implementation: staff advertising for
  operator/developer, shared venue order/settings, existing private MinIO.
  Migration 0026 adds independent tables without changing Photo/Promo/history.
- Sequential display, first/random restart after unsuccessful recognition and
  personalized display, native crop/crossfade and audio stop. Cache Storage
  warms media; 30-second polling applies updates between materials.
- Codec validation and automatic tests waived by operator.
  [Contract and code](contracts/advertising-playlists.md): behavior and limitations.
- Applied locally: migration 0026, backend restart and Caddy reload succeeded;
  original data volumes retained. Functional checks remain operator-owned.

## [2026-09-15] Capture identity и ручной similarity threshold

- [Capture identity](domains/capture-identity.md): глобальные люди, связи с
  существующими photo faces, private crops и независимая диагностика. Crops
  хранятся обычные 90 суток; оценки верно/неверно и пропуски временные.
- Порог сходства перенесён в карточку площадки для текущей serving model,
  без второго хранилища. Calibration отключена от меню, HTTP и worker,
  включая startup interruption; прежние код и данные оставлены.
- Применено к локальным контейнерам по разрешению оператора: migration 0025,
  исходники, Caddy, существующий retention timer. Ручной cleanup не запускался.
  [Порядок локального запуска](runbooks/local-test-deployment.md).

## [2026-09-14] Per-площадка YuNet/BlazeFace controls

- Each площадка now exposes independent guarded edits for photographer-photo
  YuNet and browser BlazeFace confidence. Save locks the value; cancelling edits
  restores the last saved value. Today's-only mode saves automatically and
  hides the manual date range and its save button.
- Migration `0024_spa_detector_thresholds` adds venue values (`0.90` / `0.50`)
  and freezes the admission-time YuNet setting on new Photos. Existing Photos
  are not reprocessed. Native photo processing restores the detector threshold
  after each operation; reference matching and Calibration retain their paths.
- Authenticated display config carries the venue's BlazeFace threshold and is
  consumed before each browser detection, then reused for Promo. Caddy routes
  the two protected setting writes to backend. Existing three-field display
  responses remain readable during rollout.
- Verified mypy, 31 focused Python checks, 60 client checks, 25/26 initial
  PostgreSQL regressions, then five focused integration checks including the
  populated migration round-trip and worker snapshot. Two Chromium UI checks
  cover desktop/mobile. Caddy config validation passes. The single existing
  inventory-selector assertion failure is recorded in
  session findings in the existing PAPERCUTS log.
- The shared running database/application/edge were not migrated or restarted.
  Rollout requires migration to `0024`, updated backend/worker and Caddy config,
  then a browser refresh. No task statuses or planning revision were changed.
- [Settings contract](contracts/boundary-map.md#per-площадка-detector-thresholds),
  [browser config](contracts/promo-display-api.md),
  [processing ownership](domains/photo-processing.md).

## [2026-09-11] Per-площадка exit-camera search dates

- Operator requested direct KISS implementation: each «Площадки» card offers
  automatic today in its timezone or an inclusive manual «С»/«По» range.
  The separate settings menu is removed; its old page redirects to площадки.
- `serving_control` resolves each Attempt's range; exact search, result/session,
  diagnostics and phone continuation preserve both bounds. Additive fields
  retain historical one-day records without rewriting them.
- Migration `0023_search_date_ranges` enables automatic mode while preserving
  the old day as the saved manual range. No new task workflow was launched;
  Planning Revision 4, Foundation and existing task statuses remain unchanged.
- Verified scoped Python tests, migration round-trip, real Caddy save/reload,
  browser controls and phone tests; mypy passes. The shared running app was not
  restarted or migrated while the gallery agent works in parallel.
- [Search contract](domains/realtime-search.md),
  [staff API](contracts/boundary-map.md#active-search-date),
  [phone compatibility](contracts/qr-continuation-api.md#search-date-range-compatibility).

## [2026-09-11] Fix blank площадка page through HTTPS

- Added `/staff/spas` and `/api/serving/spas/*/name` to Caddy backend routing.
  Missing matchers had returned empty `200` responses before reaching FastAPI.
- Caddy validated and reloaded. Authenticated real HTTPS requests verified page
  content for operator/developer and mutation CSRF rejection. A real Chromium
  session rendered the page successfully; 3 routing/live-Caddy regression tests
  passed, including successful renaming in disposable state.
- [Live browser screenshot](../.tasks/spa-edge/spas-live.png).

## [2026-09-11] Compact single-field time controls

- Replaced three time dropdowns with one `HH:mm:ss` field and clock icon across
  all staff period forms. Supports `HH:mm` shorthand, keyboard segment adjustment
  and strict 24-hour validation, with no added dependency.
- Verified: 4 Python checks, 11 browser checks, mypy and visual inspection.
- [Current controls](runbooks/app_guide_ru.md#фото-библиотека-и-диагностика).

## [2026-09-11] Separate площадка administration and administrator access

- `/staff/spas` lists active площадки with per-card rename forms for both
  operator and developer. Name editing moved out of search-date settings.
- Administrator (`developer`) can now use all operator sections, including
  `/staff/search-settings` and its date read/write API. Navigation and backend
  checks agree; photographer restrictions and CSRF remain enforced.
- Verified: 10 PostgreSQL-backed/route tests, 10 browser tests and mypy.
- [Access contract](domains/staff-access.md#administrator-access-to-operator-sections),
  [площадка names](contracts/boundary-map.md#staff-площадка-names).

## [2026-09-11] Readable staff timestamps

- Processing/statistics, event/Attempt, Calibration and retention displays use
  `dd.mm.yyyy HH:mm:ss` in UTC+7, without microseconds or `Z`. API and database
  timestamp precision remain unchanged. The shared footer identifies UTC+7.
- Verified: 4 Python checks, 8 browser checks and mypy; local backend restarted
  and current HTTPS page checked successfully.
- [Staff date and time display](runbooks/app_guide_ru.md#фото-библиотека-и-диагностика).

## [2026-09-11] Locale-independent 24-hour time selectors

- All staff period forms now select hours 00–23, minutes and seconds explicitly;
  no locale-dependent AM/PM input remains. Saved intervals and UTC+7-to-UTC
  conversion are preserved.
- Verified: 3 Python checks, 7 browser tests and mypy for 97 source files.
- [Time selection](runbooks/app_guide_ru.md#фото-библиотека-и-диагностика).

## [2026-09-11] Fixed dd.mm.yyyy date selectors

- All staff date fields now use locale-independent `dd.mm.yyyy` text with a
  native calendar trigger, including period filters, upload and search settings.
  Invalid dates are rejected; ISO API values and UTC+7 conversion are preserved.
- Verified: 10 Python checks, 6 browser checks (including calendar/text sync,
  leap date validation and mobile layout), mypy for 97 source files.
- [Date selection](runbooks/app_guide_ru.md#фото-библиотека-и-диагностика).

## [2026-09-11] UTC+7 and calendar/time filters

- Server application roles and PostgreSQL now default to `Asia/Novosibirsk`.
  Shared staff controls show calendar left/time right in UTC+7; event Severity
  and Component selects include `all` and explanations. Date-only upload and
  search-settings fields use calendars and a UTC+7 today default.
- [Current date and time controls](runbooks/app_guide_ru.md#фото-библиотека-и-диагностика),
  [event form contract](contracts/server-event-api.md#staff-filter-controls-operator-update-2026-09-11).
- Verified: 41 Python checks passed, 5 browser tests passed, mypy passed for
  97 source files. One existing Attempt-role test fails because the common
  hidden navigation includes `/staff/calibrations`; reproduced with HEAD
  presentation/diagnostics code, independently of this change.
- Applied to the local source-overlay stack: all three roles healthy and
  reporting `+0700`; PostgreSQL `timezone` and `log_timezone` report
  `Asia/Novosibirsk`. HTTPS serves the new date/time asset. Disposable test
  PostgreSQL removed; existing application data volumes retained.

## [2026-09-11] Named площадка selectors and editing

- «Библиотека» and «Обработка» now use saved active площадка names, select the
  first available entry and preserve valid URL selection. The operator edits
  names in «Настройки поиска»; omitted configuration names become «Площадка N».
- [Name ownership and API](contracts/boundary-map.md#staff-площадка-names),
  [inventory UI](contracts/photo-inventory-api.md#staff-inventory-page-and-selection)
  and [processing UI](contracts/photo-processing-api.md#processing-health-and-slo).
- Verified: 13 PostgreSQL-backed API/owner tests, mypy over 96 source files,
  JavaScript syntax for populated/empty states of all three pages. No deployment
  or existing площадка rename was performed during implementation.
- Follow-up: restarted the local source-mounted backend at the operator’s
  request; live health returned 200 and OpenAPI includes the new rename route.

## [2026-09-10] Quiet kiosk menu and editable screen names

- Added hamburger navigation and editable screen names; Configuration shows
  the name and last five ID characters. [Usage](runbooks/app_guide_ru.md#сотрудники-площадки-и-экраны).
- Verified: 15 backend tests, mypy, 57 client unit checks, 22 browser tests; local HTTPS identity,
  no-op rename and CSRF rejection passed.

## [2026-09-10] Advertising shortcut and simpler configuration

- Renamed replay to «Фотки вновь» and made the button transparent at the bottom
  right of the advertising screen.
- Central-token and passage-sensor controls now start collapsed under
  «доп настройки» in Configuration.
- Operator confirmed the manual no-face flow works; camera recovery remains
  deferred as previously agreed.

## [2026-09-10] Last-result replay and local display duration

- Advertising now replays the last successful four-photo result on demand;
  Configuration saves the visible duration in whole seconds for both original
  and repeated displays. Replay returns to advertising after a full interval.
- Replay re-fetches the same authorized previews and uses the saved design,
  without another search or display acknowledgement. It does not renew the QR;
  an expired QR has an explicit notice. Last-result references remain in page
  memory, while the seconds preference persists in this browser.
  See [current kiosk behavior](runbooks/app_guide_ru.md#киоск-promo-и-qr).
- Validation: 57 client unit checks and all 19 browser tests passed, including
  the actual-app replay/duration flow, failed-media retry and absence of a new
  search or duplicate display acknowledgement.

## [2026-09-10] Mouse-operated Promo composition editor

- Configuration now opens a full-screen editor for all four photo cards, QR
  and copy. Pointer gestures change position, size and rotation; text has three
  size presets. Toolbar sliders keep size/rotation accessible for cards that
  extend beyond the screen.
- Save persists local viewport-relative geometry and returns to Configuration;
  real Promo results reuse the same renderer and saved design. Cancel preserves
  the prior design, and storage failure keeps the unsaved draft visible.
  See the [editor controls](runbooks/app_guide_ru.md#киоск-promo-и-qr).
- Validation: 55 client unit checks, the existing 17 browser tests and
  the new editor regression passed; mouse interactions and slider fallback
  were independently checked in isolated desktop/mobile browser viewports.

## [2026-09-10] USB reconnection and reload diagnostics

- Added the operator-requested 2-second settling delay before automatic USB
  camera recovery, with cancellation when selection or device state changes.
  All 54 client unit checks passed; physical color recovery remains to be
  checked after loading the updated client.
- Promo cards now overlap at 125% of grid-cell size and the stationary QR
  fills its allocated square. Wide-screen text clearance was corrected;
  six layout cases plus 1450x833 passed after the final CSS change. The local
  server serves the updated stylesheet. See the
  [kiosk guide](runbooks/app_guide_ru.md#киоск-promo-и-qr).
- Per operator request, the previously selected camera now reopens when the
  same deviceId returns. Other identities still require explicit selection.
- Bounded safe client diagnostics survive reload using sessionStorage, include
  camera transitions and preserve HTTP failure status. Denied storage is
  non-blocking. All 54 client unit tests and 17 browser tests passed; isolated
  Chromium also confirmed retained history rendering after reload.
- Browser evidence identified certificate distrust as the prior transport
  failure; the next actual Attempt reached the server with `no_proposals`.

## [2026-09-09] Native Promo fetch binding

- Bound `Window.fetch` in `PromoDisplayController`; native Chromium configuration
  and ACK calls now work. Added a receiver regression; 53 client tests passed.

## [2026-09-09] Developer manual threshold control

- Added independent manual threshold input/save/current value to Calibration;
  stale forms are rejected and other settings/history are preserved. Nine
  disposable HTTP tests cover the route.

## [2026-09-09] Issued preview revision and display diagnostics

- Display and phone media now use the issuing Attempt's immutable revision;
  bounded browser diagnostics expose safe render-failure codes. Local SFace
  threshold was set to 0.4.

## [2026-09-09] Camera Attempt investigation presentation

- Added developer search summaries with pre-threshold best similarity and
  eligible-Photo count for fresh searches; historical missing values remain
  explicit. Twelve focused tests passed.

## [2026-09-09] Wave 8 — Preserved local Photo reprocessing

- [TASK-118](tasks/TASK-118-T3-FT-002-W8.task.json): local `opencv-photo-640-v2`
  deployment, six ready Photos, preserved originals/admission/history and
  repeat-run proof. Fixed revision filtering; 34 focused tests, mypy, lint,
  build and semantic reviews passed. Camera identity still needs labelled attempts.

## [2026-09-09] Wave 7 — Measured SFace Photo preprocessing

- [TASK-117](tasks/TASK-117-T2-FT-002-W7.task.json): bounded original-pixel
  detection with shared EXIF decode. Six portraits recovered at 640; 1280 added
  no faces in supplied groups. 62 focused tests, mypy, lint and native measurements passed.

## [2026-09-07] Adaptive Promo photo cards

- Implemented the operator-approved paper-card presentation and exact download/domain copy in the existing Chromium client. Landscape, square and portrait layouts replace the fixed display assumption; QR remains stationary.
- [Current kiosk guide](runbooks/app_guide_ru.md#киоск-promo-и-qr) describes
  the presentation that supersedes the earlier IDEA_APP six-cell/cursor animation.
- Validation: 52 client unit tests and all 17 browser tests passed; browser layout coverage at six viewport sizes with synthetic landscape/portrait fixtures, reduced motion and stationary QR checks.

## [2026-09-07] Extended quality Calibration removed from pilot plans

- Operator explicitly deferred FR-DEV-08 / FT-011-AC-002, including extra measurement collection and shared redesign, outside the pilot. [PRD](prd.md) and [FT-011](features/FT-011.md#ft-011-ac-002--one-dimensional-quality-recommendations) retain the decision and historical criterion identity.
- Requirements, Calibration scope/testing and planning checkpoints now exclude that work from current obligations; the shared-measurement blocker is withdrawn. Existing search, threshold Calibration, comparison and manual apply remain in scope.
- No runtime, task lifecycle, historical verification or Global Backbone Planning Revision changed. Revised-scope semantic acceptance is not claimed.


## [2026-09-07] Operator defers measurements; remaining code confirmed

- Operator postponed FT-011 quality measurements/shared redesign and requested implementation-only continuation for TASK-115 → TASK-116. [Decision and code evidence](../.protocols/AUTONOMOUS-RUN/decision-log.md) supersede the earlier immediate design question for this scope.
- Both implementations already exist in the committed baseline: canonical Caddy forwarding and the working staff login form. Fresh Caddy validation, mypy (94 files), five routing/shell tests and six local login-script cases passed; no duplicate runtime edit was needed.
- Full acceptance remains deferred; task statuses and accepted criteria are unchanged. The [scheduler checkpoint](../.protocols/AUTONOMOUS-RUN/status.md) distinguishes this completed code handoff from full queue success.

## [2026-09-07] Wave 4 / Promoted Calibration case actions and design blocker

- Closed: [TASK-106](tasks/TASK-106-T3-FT-011-W4.task.json), AC-008, after independent functional PASS and task semantic-pass. Existing Calibration detail actions now promote only the selected curated case and delete its whole subset with separate confirmation; 11 tests, mypy and lint passed.
- Blocked: the [FT-011 feature review](../.tasks/FT-011/FT-011-S-RED-VERIFY-final-report-docs-01.md) proved missing production quality analyses for AC-002. Fresh local tasking traced this to absent shared per-occurrence measurements, not TASK-106 behavior; no follow-up task or implementation contract was invented.
- Next owner: operator decision and `/spec-redesign` for the bounded [shared measurement proposal](../.protocols/FT-011/clarification.md#shared-measurement-boundary--2026-09-07). Query-image retention and serving changes are not proposed. [Scheduler checkpoint](../.protocols/AUTONOMOUS-RUN/status.md) records `HALT_BLOCKING_QUESTIONS`; TASK-114/106 remain done and TASK-115/116 unselected.
- Cleanup: owned TASK-106 PostgreSQL and temporary connection file removed; default/operator data untouched. This records the completion/blocker handoff, not a completed wave sync or strict-readiness claim.

## [2026-09-07] Wave 6 / Buffalo native readiness closure

- Closed: [TASK-114](tasks/TASK-114-T3-FT-002-W6.task.json), AC-009, after fresh functional PASS and independent task/feature semantic-pass. Existing committed correction needed no further source change during resume.
- Verified: 26 tests, actual non-skipped native ONNX warmup, 16 serving/Calibration failure cases, mypy and lint. Dynamic detector preparation and both native inference calls precede readiness; failures remain closed.
- Reconciled: [FT-002](features/FT-002.md) maintenance completion and [testing evidence](testing/photo-processing.md). All 24 FT-002 tasks are closed; baseline ownership and current Planning Revision 4 approval are preserved. Cross-feature requirement/epic lifecycle is unchanged.
- Cleanup: task-owned tmpfs PostgreSQL removed after independent reviews; no deployment or default/operator data change. Scheduler owns post-sync lint and strict doctor before TASK-106.

## [2026-09-07] Multipilot prerequisite evidence reconciliation

- Normalized existing RED/GREEN field labels and full acceptance IDs in [TASK-110 progress](../.protocols/TASK-110-T3-FT-012-W3/progress.md), [TASK-110 verification](../.protocols/TASK-110-T3-FT-012-W3/verification.md) and [TASK-113 progress](../.protocols/TASK-113-T3-FT-003-W5/progress.md) so strict readiness can recognize retained closure evidence. Observations, attempts, verdicts, task lifecycle and runtime are unchanged.
- Explicit GENERAL owner requested this bounded early `/mb-sync` prerequisite for queue 114 → 106 → 115 → 116; scheduler owns subsequent lint and strict-doctor gates.

## [2026-09-07] ASTRA finding 10 — packaged runtime proof

- Updated smoke-runtime.sh and local-development guide for isolated project/network/volumes, migrated product schema, real SFace serving seed and current role readiness.
- Live packaged smoke passed HTTPS route/auth checks, dependency/application restart, storage persistence and owned cleanup; all 13 ASTRA findings are now accepted. No indexed lifecycle or deployment change.
- [Retained handoff and evidence](../.tasks/ASTRA-findings/10-packaged-smoke/implementation-report.md): logs, redacted topology and source links for the next deployment agent. User asked to retain useful artifacts and remove the obsolete test image after checks. The image was removed and its cleanup added to the script. The first preflight null-IPAM failure is also retained. Other project tasks remain untouched.

## [2026-09-07] ASTRA findings — operator pause

- Findings 3–9 and 11–13 are accepted; finding 9 source review and independent client gates confirm 52 unit and 11 browser passes, including 400/400 Blob URL cleanup.
- Finding 10 remains open: accepted plan and read-only preparation only; no script changes or packaged runtime run. Work stopped at operator request.
- The out-of-scope default-Compose pytest incident remains recorded; disposable-data clarification removes the preservation blocker without establishing retrospective isolation.
- [Session handoff](../.tasks/ASTRA-findings/session-handoff.md): accepted work, incident evidence and exact continuation boundary.

## [2026-09-06] Wave 5 / Responsive realtime admission

- Closed: [TASK-113-T3-FT-003-W5](tasks/TASK-113-T3-FT-003-W5.task.json), audit finding 2, after root functional PASS and independent semantic-pass.
- Fixed: blocking request work owns Sessions inside framework worker threads; only the unique insert winner starts processing. Concurrent health, same-key in_progress and distinct-key busy responses arrive before inference release.
- Evidence: 47 tests, real PostgreSQL insert/row-lock arbitration, Session cleanup, terminal replay and unchanged rate budgets; mypy/lint passed. JPEG hardening from TASK-112 is preserved. No deployment occurred.

## [2026-09-06] Wave 4 / Realtime JPEG admission hardening

- Closed: [TASK-112-T3-FT-003-W4](tasks/TASK-112-T3-FT-003-W4.task.json), audit finding 1, after root functional PASS and independent semantic-pass.
- Fixed: auth/rate checks precede multipart/crop work; JPEG header dimensions reject oversized crops before allocation. Existing full decode still validates bounded input before Attempt creation.
- Evidence: 15 current-source ASGI tests, independent 513x1/1x513/512x512 probes, mypy and lint. TASK-113 owns the remaining concurrent realtime fix; no runtime deployment occurred.

## [2026-09-06] TASK-104 KISS repair closed

- Repaired: production Calibration completion now composes one stored
  `Balance` threshold recommendation only from homogeneous selected Attempts
  for the exact current serving revision and their one common finite historical
  threshold; mixed or undefined input truthfully produces no recommendation.
- Preserved: the proposal changes only the threshold. Current server-owned
  query-quality and quality-gate settings remain unchanged; no grid search,
  weighting, inferred outcome, quality candidate or automatic apply was added.
- Repaired: the post-apply success notice now requires the current owner state
  to match both the returned settings revision and Calibration run ID, so a
  forged query value cannot report success.
- Hardened within the same KISS boundary: the stored recommendation now retains
  the exact calibrated `pipeline_revision_id`. A supported switch to another
  revision with the same pipeline code makes the old recommendation stale;
  owner apply and the success notice both reject that mismatch.
- Closed: `TASK-104-T3-FT-011-W3` is `done` after fresh focused and adjacent
  tests, mypy, Memory Bank lint, `git diff --check`, the required real-browser
  flow, independent functional `PASS` and task-scoped `semantic-pass`.
- Adversarial proof covers both switch-before-apply rejection and
  switch-after-apply stale-success suppression. No dependent was promoted and
  no unrelated workflow stage was run.

## [2026-09-05] Wave 2 / Calibration missing-original recovery

- Closed: `TASK-111-T3-FT-011-W2` is `done` after independent functional
  `PASS`, task-scoped `semantic-pass` and scheduler-owned closure.
- Reconciled: the supported S3 `NoSuchKey` path now terminalizes the claimed
  Calibration run as `failed/dataset_unavailable`, releases the singleton
  worker and permits queued Photo progress without replacement execution or a
  serving change; `REQ-CAL-003` is `verified` through `FT-011-AC-005`.
- Dependency state: TASK-104 is authoritatively `ready`; TASK-106 remains
  blocked on TASK-104. TASK-110 retains `blocked` status even though its former
  TASK-111 dependency condition is satisfied, pending the scheduler-owned
  post-sync gate and promotion pass. No task status was changed by this sync.
- Evidence: `.memory-bank/tasks/TASK-111-T3-FT-011-W2.task.json`,
  `.tasks/TASK-111-T3-FT-011-W2/TASK-111-T3-FT-011-W2-S-VERIFY-final-report-docs-01.md`
  and `.tasks/TASK-111-T3-FT-011-W2/TASK-111-T3-FT-011-W2-S-RED-VERIFY-final-report-docs-01.md`.

## [2026-09-05] Wave 2 / FT-012 role-scoped Photo visibility

- Closed: `TASK-107-T3-FT-012-W2` is `done` after independent functional
  `PASS`, task-scoped `semantic-pass` and scheduler-owned closure.
- Implemented: inventory-owned role-safe half-open Photo selection and
  idempotent `Photo.is_active` visibility change; inactive Photos leave new
  search and counters while issued media remains readable.
- Preserved: FT-012 and `REQ-INV-001..003` remain `planned`; TASK-110 remains
  blocked through failed TASK-101 and no blocked path was promoted.
- Evidence: `.memory-bank/tasks/TASK-107-T3-FT-012-W2.task.json` and
  `.tasks/TASK-107-T3-FT-012-W2/TASK-107-T3-FT-012-W2-S-RED-VERIFY-final-report-docs-01.md`.

## [2026-09-05] Wave 2 / FT-011 independent completed slices

- Closed: `TASK-102-T2-FT-011-W2`, `TASK-103-T2-FT-011-W2` and
  `TASK-105-T3-FT-011-W2` are `done` after their required task-scoped evidence;
  TASK-105 additionally has independent `semantic-pass` and scheduler closure.
- Implemented: threshold-profile locator validation, five independent quality
  recommendations including lower-is-better `blur_score <= cutoff`, and
  existing-owner expiry of old terminal ordinary Calibration runs under the
  shared strict 90-day cutoff.
- Preserved: FT-011 and its requirements remain `planned`; TASK-101 is failed,
  TASK-104 and TASK-106 remain blocked, and no dependent is promoted through
  that failed path.
- Evidence: task records `TASK-102`, `TASK-103`, `TASK-105`; TASK-105 reports
  `.tasks/TASK-105-T3-FT-011-W2/TASK-105-T3-FT-011-W2-S-VERIFY-final-report-docs-01.md`
  and `.tasks/TASK-105-T3-FT-011-W2/TASK-105-T3-FT-011-W2-S-RED-VERIFY-final-report-docs-01.md`.

## [2026-09-05] Wave 1 / FT-012 statistics and processing-cleanup providers

- Closed: `TASK-108-T3-FT-012-W1` and `TASK-109-T3-FT-012-W1` are `done`
  after their independent T3 functional `PASS`, task-scoped `semantic-pass`
  and scheduler-owned closure decisions.
- Implemented: the closed W1 providers cover exact direct recent per-СПА
  counters (`FT-012-AC-006`) and the processing-owned Photo derivative/row
  cleanup boundary needed by the later fixed-snapshot purge.
- Reconciled: `REQ-INV-004` is `verified` through the closed
  `FT-012-AC-006` slice. FT-012 and `REQ-INV-001..003` remain `planned`
  because TASK-107 and TASK-110 still own the remaining feature acceptance
  outcomes; no feature lifecycle transition or dependent promotion is made by
  this sync.
- Evidence: `.memory-bank/tasks/TASK-108-T3-FT-012-W1.task.json`,
  `.memory-bank/tasks/TASK-109-T3-FT-012-W1.task.json` and
  `.tasks/TASK-AUTONOMOUS/TASK-AUTONOMOUS-S-MB-SYNC-W1-final-report-docs-02.md`.

## [2026-09-04] FT-012 task decomposition closure

- Closed: fresh `/review-tasks-plan FT-012` approved the four-card task plan
  for Global Backbone Planning Revision `4`; no architecture review was
  required.
- Reconciled: `TASK-107..110` retain their reviewed scopes and statuses;
  `FT-012-AC-001..007` and `REQ-INV-001..004` keep complete, unambiguous
  task ownership and traceability.
- Evidence: `.tasks/TASK-MB-REVIEW-TASKS-PLAN/TASK-MB-REVIEW-TASKS-PLAN-S-TASKS-FT-012-final-report-docs-01.md`.
- Preserved: FT-012 and its requirements remain `planned` until implementation
  and verification; the applicable `/mb-doctor` gate precedes execution.

## [2026-09-04] Wave 2 / FT-010 feature closure

- Closed: `TASK-097-T3-FT-010-W2`, `TASK-098-T3-FT-010-W2` and
  `TASK-099-T3-FT-010-W2` are `done` after their required T3 functional
  `PASS`, task-scoped `semantic-pass` and scheduler-owned closure decisions.
- Verified: FT-010 is `verified` after all `FT-010-AC-001..005` outcomes and
  feature-level `semantic-pass`; `REQ-ANN-001` is reconciled to `verified`.
- Evidence: `.tasks/FT-010/FT-010-S-RED-VERIFY-final-report-docs-01.md` and the
  durable marker in `.memory-bank/features/FT-010.md#semantic-verification`.
- Preserved: EP-003 remains `planned` while FT-007 production acceptance and
  FT-011 are unfinished. Their tasks, all FT-012 work and all production-
  acceptance task statuses remain unchanged.

## [2026-09-04] Wave 1 / FT-010 normalized annotation provider closure

- Closed: `TASK-096-T3-FT-010-W1` is `done` after Attempt 2 functional `PASS`,
  required task-scoped `semantic-pass` and scheduler-owned closure.
- Implemented: the diagnostics-owned normalized provider persists valid
  detection `correct|false` and person-level `missed` semantics, exposes an
  immutable ordered calculation projection and rejects mutation after
  committed evidence expiry or removal.
- Evidence: `.tasks/TASK-096-T3-FT-010-W1/TASK-096-T3-FT-010-W1-S-VERIFY-final-report-docs-02.md`
  and `.tasks/TASK-096-T3-FT-010-W1/TASK-096-T3-FT-010-W1-S-RED-VERIFY-final-report-docs-02.md`.
- Preserved: `TASK-097..099`, FT-010 and `REQ-ANN-001` remain `planned` because
  the Wave 2 developer flow, promoted subset and ordinary-retention outcomes
  are unfinished. The current Planning Revision `4` task-plan `APPROVE` remains
  valid because this closure changes status and evidence only.

## [2026-09-04] FT-010 task decomposition closure

- Closed: fresh `/review-tasks-plan FT-010` approved the four-card task plan for
  Global Backbone Planning Revision `4`; no architecture review is required.
- Reconciled: `TASK-096..099` remain `planned`, every `FT-010-AC-001..005` has
  one owner, and the implementation-plan router now links IMPL-FT-010.
- Evidence: `.tasks/TASK-MB-REVIEW-TASKS-PLAN/TASK-MB-REVIEW-TASKS-PLAN-S-TASKS-FT-010-final-report-docs-01.md`.
- Preserved: FT-010 and `REQ-ANN-001` remain `planned` until implementation and
  verification; the applicable `/mb-doctor` gate precedes execution.

## [2026-09-04] Wave 3 / FT-009 feature closure

- Closed: FT-009 is `verified` after all `FT-009-AC-001..004` task outcomes,
  required T3 gates and feature-level `semantic-pass` completed.
- Reconciled: `REQ-LOG-001` is `verified`, and the feature router now reflects
  the closed persistence, developer-search and retention outcome.
- Evidence: `.tasks/FT-009/FT-009-S-RED-VERIFY-final-report-docs-01.md` and the
  durable marker in `.memory-bank/features/FT-009.md#semantic-verification`.
- Preserved: EP-003 remains `planned` while FT-010 and FT-011 are unfinished.

## [2026-09-03] Wave 3 / FT-009 server-event retention closure

- Closed: `TASK-093-T3-FT-009-W3` is `done` after functional PASS and required
  per-task `semantic-pass`.
- Implemented: the existing owner-ordered cleanup now expires diagnostics-owned
  structured server events strictly before the 30-day cutoff, reports the
  confirmed count and preserves truthful failure, overlap and rerun behavior.
- Verified: current and bookmarked search, FT-008 navigation and browser history
  cannot recover deleted event content; equal/newer events and 90-day
  Attempt/evidence state remain intact.
- Reconciled: all `FT-009-AC-001..004` implementation slices are closed, FT-009
  and `REQ-LOG-001` are `implemented`, and feature-level semantic verification
  remains the final gate before `verified`.

## [2026-09-03] Wave 2 / FT-009 server-event search closure

- Closed: `TASK-091-T3-FT-009-W2` is `done` after fresh Attempt 4 functional
  PASS and required per-task `semantic-pass`.
- Implemented: the effective release HTTPS route exposes the exact
  developer-only bounded server-event search with usable optional filters,
  fixed-field escaped HTML, paired FT-008 navigation and truthful uncorrelated
  rows; internal `event_id` values are not rendered.
- Preserved: FT-008 retains target authorization/projection ownership, denied
  and stale sessions disclose no rows, and diagnostics performs no Promo-table
  read for navigation.
- Reconciled: FT-009 now has closed producer/persistence and search/navigation
  slices. `TASK-093-T3-FT-009-W3` remains `planned` for retention expiry; its
  dependencies are satisfied, but this sync does not promote or select it.
- Lifecycle: FT-009 and `REQ-LOG-001` remain `planned` until the W3 retention
  outcome is implemented and receives its required verification.

## [2026-09-02] FT-008 closure and FT-009 producer slice

- Verified: FT-008 is complete. TASK-088 and TASK-089 are `done`, the
  feature-level adversarial review is `semantic-pass`, and `REQ-DIAG-003` is
  verified.
- Implemented: FT-009's isolated redacted persistence slice
  (`FT-009-AC-002`) is closed by TASK-094 with functional PASS and
  task-scoped semantic-pass.
- Reconciled: TASK-090 remains failed historical evidence and its resolved bug
  note is archived. TASK-091 and TASK-093 no longer carry the obsolete failed-
  dependency block; TASK-091 is `in_progress`, while TASK-093 remains `planned`.
- Clarified: one explicit bounded Promo-owned QR correlation query after commit
  is accepted ordinary owner access, not diagnostics writer latency. No global
  zero-SQL requirement was introduced.
- Local development now runs current editable Python source through locked
  `uv`; only PostgreSQL/pgvector and MinIO stay in the daily Compose overlay.
  The unchanged base Compose topology remains the packaged-runtime smoke.
- Backend HTTP adapters now reuse one composition-owned SQLAlchemy Engine and
  open a short Session per request. The Engine is disposed at backend shutdown;
  the diagnostics writer keeps its contract-required independent Session path.
  API, transaction ownership, schema and capability ownership are unchanged.
- Promo now derives effective `pending -> unconfirmed` display state through
  one pure `PromoAttempt` helper reused by display outcome and diagnostics
  timeline reads. The persisted state, expiry boundary and API remain unchanged.

## [2026-08-29] Development baseline after FT-001…FT-007

- All development work for `FT-001` through `FT-007` is terminal. Their
  completed task records are historical evidence, not active work or blockers.
- `TASK-075-T3-FT-004-W5` is `done_for_prod`. Its development evidence is
  accepted; `FT-004-AC-004` remains production-only and does not block
  development scheduling.
- `TASK-078-T3-FT-005-W2`, `TASK-081-T3-FT-006-W2` and
  `TASK-086-T3-FT-007-W3` are `done`. Their earlier failures, retry limits and
  halted-run records are superseded historical checkpoints.
- The remaining non-terminal `FT-001`…`FT-007` records are title-prefixed
  `Production acceptance:` tasks. They remain deferred until production and
  are excluded from development autopilot.
- No active bug or development blocker remains for `FT-001`…`FT-007`.

Current lifecycle authority is `.memory-bank/tasks/*.task.json`. Historical
verification entries inside terminal task records preserve provenance but do
not override the record's top-level status.

## 2026-09-08 — Local application deployment for operator testing

Rebuilt current source and started the persistent local Compose stack using
existing storage. Migrated to 0022, provisioned local SFace/SPA/display settings
and separate operator, photographer and developer accounts. Application roles
are healthy; HTTPS login and role-scoped page checks passed. Access paths,
current restart commands are in
[local test deployment](runbooks/local-test-deployment.md).

## 2026-09-08 — Motion Atlas visual integration

Added distinct public and role-aware staff homepages, common staff styling,
selected motion effects and a phase-driven kiosk loading scene. Existing paper
Promo and QR continuation retain their behavior. Public camera capture UI is
presented explicitly as prelaunch: visitor search and payment are not connected;
gallery upload and Google OAuth remain deferred. Current routes and limits are
in the [app guide](runbooks/app_guide_ru.md#адреса-и-доступ).

### Motion Atlas operator visual correction

Restored the original Fluid gradient tiling, color/background and rotation;
removed the added dark overlay. The operator confirmed that the reference's
visible rectangular boundaries are intentional. Earlier QA advice to smooth
those boundaries is superseded. The public portrait frame is now the
«Найти меня» link; the old hero CTA and registration tagline are removed.

### Fluid browser controls

Added the requested collapsible live-preview sliders on `/site`: spot size,
drift, speed (including pause), rotation and blur. Values apply immediately
to the public hero; reset restores the original preset. Settings are local to
the current page and do not change server configuration.

### Fluid hover zoom

The public «Найти меня» hit area now smoothly enlarges the existing Fluid layers
to an effective 100% spot size, returning to the slider-selected size on leave.
The effect uses CSS scale, with no gradient-size animation or JS frame loop.
Speed tuning now targets only drift animations so pause does not stop hover.

### Fluid hover timing refinement

Per operator feedback, increased the hover target from effective 100% to 200%
and changed scale easing to a slow 4-second ease-in-out transition. Pointer
leave reverses smoothly from the current scale; clicking never waits for zoom.

The operator subsequently adjusted the final Fluid hover target to 150%;
the 4-second transition and smooth return remain unchanged.


## 2026-09-11 — Staff venue media request

Recorded the operator's Library → venue Media table, date filters, thumbnail /
original viewing and per-row soft-delete request in PRD, FT-012 and the existing
inventory contract/boundary map. Existing processing creates 320px thumbnails
and 1024px previews by default. Bounded FT-012 planning delta; revision 4 and
historical task evidence unchanged. Implementation and checks remain pending.

## 2026-09-12 — Staff media implementation

TASK-119 adds Library links to venue media, upload-date filtering in UTC+7,
private thumbnails/native originals, persisted metadata and existing soft delete.
The operator clarified that no_faces Photos must be omitted. API tests (9),
real HTTPS/Playwright CLI journey (1), mypy and mb-lint pass; independent task
verification is next. See `.protocols/TASK-119-T3-FT-012-W3/handoff.md`.
Shared runtime was not restarted during concurrent FT-006 work.


## 2026-09-12 — Staff media independently verified

TASK-119 closed as done by GENERAL after independent functional PASS and
semantic-pass. Feature extension, task-plan handoff and task evidence are
synchronized; Planning Revision4 and historical requirement acceptance remain
unchanged. The operator also explicitly requested applying migration0023 and
updating shared services for both agents' changes after completion; rollout
preflight confirms live0022 and isolated search-settings tests23PASS.


## 2026-09-12 — Both changes deployed

On explicit operator request, applied migration0023_search_date_ranges to the
shared database and updated backend/realtime/background-worker to the newly
built image; validated/reloaded Caddy. All services healthy. Live HTTPS checks
as operator and developer passed Library, venue Media, actual thumbnail/original,
venue settings and search-dates API. Photo/Attempt/session counts preserved
(6/17/12). Evidence: `.tasks/staff-media-release/`.
