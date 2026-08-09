# Лицензированные publisher media для 36 Games

**Тикет:** [#15](https://github.com/BlackFxTalon/meeplio-ecom/issues/15)

**Срез исследования:** 10 августа 2026 года

**Результат:** **0 из 36** кандидатов имеют найденный first-party asset с явными правами одновременно на скачивание, создание responsive-производных и публичный некоммерческий re-hosting.

> Это исследовательская оценка источников, а не юридическое заключение. Строгий критерий тикета намеренно не заменяется предположением о fair use, доступностью файла или отсутствием технической защиты.

## Вывод для решения seed/media

36 подходящих русскоязычных самостоятельных коробочных игр на Hobby Games существуют, но переносить их изображения в seed или Supabase Storage **нельзя на основании исследованных публичных разрешений**. Для production-safe демо-набора следует:

1. хранить по этим играм только самостоятельно собранные фактические metadata и canonical Hobby Games URL;
2. использовать собственные/сгенерированные изображения без чужих товарных знаков и artwork; либо
3. запросить у каждого правообладателя письменное разрешение, которое прямо покрывает download, resize/crop/format conversion, создание responsive variants и публичный portfolio re-hosting;
4. если разрешения появятся, хранить рядом с media manifest точную версию письма/политики, attribution и ограничения; не считать ссылку на downloadable press kit разрешением сама по себе.

Найденный результат не создаёт 36 безопасных cover/gallery-наборов. Поэтому seed должен быть **metadata-only + original generated media**, а не копией изображений Hobby Games или publisher press pages.

## Критерий допуска

Asset принимался только при одновременном выполнении всех условий:

- источник — сам publisher/rightsholder, а не магазин, BGG, Wikimedia, обзор или CDN третьей стороны;
- есть явная лицензия или media policy, относящаяся к конкретному asset/набору;
- разрешено скачать файл;
- разрешено преобразовать его как минимум в resize/crop/другой формат для responsive delivery;
- разрешено публично разместить производные на некоммерческом portfolio-сайте;
- понятны attribution, scope и ограничения третьих прав.

Если хотя бы один пункт не выражен явно, статус — `не подтверждено`, а не «разрешено».

## Методика и соблюдение robots.txt

- Проверен официальный [`robots.txt`](https://hobbygames.ru/robots.txt): он запрещает `/catalog/search?`, URL с параметрами (`/*?*`, `/*=*`, `/*&*`) и review routes, но допускает обычные product pages; там же указан официальный [`sitemap.xml`](https://hobbygames.ru/sitemap.xml).
- Использовались только 36 фиксированных canonical product URL без query string и без `/review`, `/otzyvy`, `/voprosy`, `/nalichie` и встроенного поиска. Проверка шла последовательно, concurrency `1`, с паузой `1.05 s`; все 36 вернули HTTP 200, `h1` и product code.
- С Hobby Games фиксировались только название и признаки товара. Описания, отзывы и изображения не копировались.
- На каждой странице проверялось отсутствие badge «Дополнение»; ни у одного кандидата его нет. Выбор дополнительно исключает аксессуары, digital и товары 18+.
- Для медиа проверялись first-party product/gallery/press pages и опубликованные publisher/legal policies. Само наличие картинки или download-кнопки не трактовалось как лицензия.
- Отрицательный результат означает «явного публичного grant по всем трём операциям не найдено», а не утверждение, что правообладатель никогда не даст разрешение.

### Матрица разнообразия

| Сегмент | Покрытие в выборке |
|---|---|
| семейные / gateway | Каркассон, Крылья, Азул, Диксит, Пандемия, Эверделл, 7 чудес, Такеноко, Каскадия |
| тяжёлые стратегии / thematic | Остров духов, Дюна: Империя, Древний Ужас, Серп, Руины острова Арнак, Покорение Марса, Агрикола, Кланы Каледонии |
| party / social deduction / карточные | Взрывные котята, Кортекс, Spyfall, Декодер, Манчкин, Цитадели, Бэнг! |
| детские / семейные | Лоскутное королевство, Сырный Замок, Черепашьи бега, Коварный Лис, Палео, Медвежий парк, Каркассон: Сафари |
| дуэльные / малый состав | Пэчворк, 7 чудес: Дуэль |
| локальные российские IP/издания | Шакал, Зомби в доме, Spyfall |

## Итоговая таблица 36 кандидатов

Обозначения результата ссылаются на разобранные ниже политики: `A` — Asmodee/ANA; `S` — Stonemaier; `C` — CGE; `D` — Dire Wolf; `J` — Steve Jackson Games; `M` — Scorpion Masqué; `E` — Exploding Kittens; `U` — first-party media найдены, но явного полного grant не найдено; `N` — однозначный текущий first-party media asset для именно этого издания не найден. Во всех строках итог один: **не принимать**.

| № | Game и canonical Hobby Games source | Сегмент | Publisher/rightsholder и проверенный first-party source | Результат |
|---:|---|---|---|---|
| 1 | [Каркассон](https://hobbygames.ru/karkasson) | gateway / tile laying | Hans im Glück — [официальный каталог](https://www.hans-im-glueck.de/en/our-games/) | U |
| 2 | [Крылья](https://hobbygames.ru/krilja) | семейная стратегия | Stonemaier Games — [Wingspan](https://stonemaiergames.com/games/wingspan/) | U |
| 3 | [Азул](https://hobbygames.ru/azul) | абстрактная | Next Move Games / Asmodee — [официальная карточка Azul](https://store.asmodee.com/products/azul) | A |
| 4 | [Диксит](https://hobbygames.ru/dixit) | ассоциации / party | Libellud / Asmodee — [Dixit](https://www.libellud.com/en/our-games/dixit/) | A |
| 5 | [Пандемия](https://hobbygames.ru/pandemija) | кооператив | Z-Man Games / Asmodee — [Pandemic](https://www.zmangames.com/en/products/pandemic/) | A |
| 6 | [Остров духов](https://hobbygames.ru/ostrov-duhov) | тяжёлый кооператив | Greater Than Games — [Spirit Island](https://shop.greaterthangames.com/products/spirit-island) | U |
| 7 | [Дюна: Империя](https://hobbygames.ru/djuna-imperija) | тематическая стратегия | Dire Wolf Digital + внешняя Dune IP — [Dune: Imperium](https://www.direwolfdigital.com/dune-imperium/) | D |
| 8 | [Древний Ужас](https://hobbygames.ru/drevnij-uzhas) | adventure / co-op | Fantasy Flight Games / Asmodee — [Eldritch Horror](https://www.fantasyflightgames.com/en/products/eldritch-horror/) | A |
| 9 | [Серп](https://hobbygames.ru/serp) | тяжёлая стратегия | Stonemaier Games — [Scythe](https://stonemaiergames.com/games/scythe/) и [art gallery](https://stonemaiergames.com/games/scythe/gallery/) | S |
| 10 | [Эверделл. Базовое издание](https://hobbygames.ru/jeverdell) | семейная стратегия | Tycoon Games — [Everdell Standard Edition](https://tycoongames.com/products/everdell-standard-edition-3rd-edition) | U |
| 11 | [7 чудес](https://hobbygames.ru/7-chudes) | drafting / family | Repos Production / Asmodee — [7 Wonders](https://www.rprod.com/en/games/7-wonders) | A |
| 12 | [Пэчворк](https://hobbygames.ru/pjechvork) | дуэльная абстрактная | Lookout Games / Asmodee — [Patchwork](https://www.lookout-spiele.de/en/games/patchwork.html) | A |
| 13 | [Шакал](https://hobbygames.ru/shakal-obnovlennaja-versija) | локальная семейная | Hobby World — [страница издателя](https://hobbyworld.ru/shakal-obnovlennaja-versija) | U |
| 14 | [Зомби в доме](https://hobbygames.ru/zombi-v-dome) | локальная adventure | Hobby World / Магеллан — [страница издателя](https://hobbyworld.ru/zombi-v-dome) | U |
| 15 | [Взрывные котята](https://hobbygames.ru/vzrivnie-kotjata) | карточная party | Exploding Kittens — [Original Edition](https://www.explodingkittens.com/products/exploding-kittens-original-edition) | E |
| 16 | [Кортекс: Битва умов](https://hobbygames.ru/korteks) | party / викторина | Captain Macaque / Asmodee — [студия](https://www.captainmacaque.com/) | N |
| 17 | [Находка для шпиона / Spyfall](https://hobbygames.ru/nahodka-dlja-shpiona-2-e-russkoe-izdanie) | social deduction | Hobby World — [страница издателя](https://hobbyworld.ru/nahodka-dlja-shpiona-2-e-russkoe-izdanie) | U |
| 18 | [Декодер](https://hobbygames.ru/dekoder) | командная party | Scorpion Masqué — [Decrypto](https://www.scorpionmasque.com/en/decrypto) | M |
| 19 | [Лоскутное королевство](https://hobbygames.ru/loskutnoe-korolevstvo) | семейная tile laying | Blue Orange — [Kingdomino](https://blueorangegames.eu/en/games/kingdomino/) | U |
| 20 | [Сырный Замок](https://hobbygames.ru/sirnij-zamok) | детская | Zoch — [официальный каталог](https://www.zoch-verlag.com/zoch_en/home/) | N |
| 21 | [Черепашьи бега](https://hobbygames.ru/cherepashi-bega) | детская гонка | локализатор Hobby World; глобальная цепочка прав зависит от издания | N |
| 22 | [Коварный Лис](https://hobbygames.ru/kovarnij-lis) | детский кооператив | Gamewright — [Outfoxed](https://gamewright.com/product/Outfoxed) | U |
| 23 | [Руины острова Арнак](https://hobbygames.ru/ruini-ostrova-arnak) | стратегия | Czech Games Edition — [Lost Ruins of Arnak](https://www.czechgames.com/games/lost-ruins-of-arnak) | C |
| 24 | [Покорение Марса](https://hobbygames.ru/pokorenie-marsa) | тяжёлая стратегия | FryxGames — [Terraforming Mars](https://fryxgames.se/product/terraforming-mars/) | U |
| 25 | [Агрикола](https://hobbygames.ru/agrikola-novoe-izdanie) | тяжёлая стратегия | Lookout Games / Asmodee — [Agricola](https://www.lookout-spiele.de/en/games/agricola.html) | A |
| 26 | [Такеноко](https://hobbygames.ru/takenoko) | семейная стратегия | Bombyx — [Takenoko](https://studiobombyx.com/en/jeu/takenoko/) | U |
| 27 | [Манчкин](https://hobbygames.ru/manchkin) | карточная party | Steve Jackson Games — [Munchkin](https://munchkin.game/) | J |
| 28 | [Цитадели Классика](https://hobbygames.ru/citadeli-classic) | роли / стратегия | Z-Man Games / Asmodee — [Citadels](https://www.zmangames.com/en/products/citadels/) | A |
| 29 | [Бэнг!](https://hobbygames.ru/bjeng) | роли / карточная | DV Games — [BANG!](https://www.dvgiochi.com/catalogo/bang/?lang=en) | U |
| 30 | [Повелитель Токио](https://hobbygames.ru/povelitel-tokio) | семейная dice game | IELLO — [King of Tokyo](https://iellogames.com/games/king-of-tokyo/) | U |
| 31 | [Палео](https://hobbygames.ru/paleo) | семейный кооператив | Hans im Glück — [официальный каталог](https://www.hans-im-glueck.de/en/our-games/) | U |
| 32 | [Каскадия](https://hobbygames.ru/kaskadija) | семейная tile laying | Flatout Games / AEG — [Cascadia](https://www.alderac.com/cascadia/) | U |
| 33 | [Медвежий парк](https://hobbygames.ru/medvezhij-park) | семейная tile laying | Lookout Games / Asmodee — [Bärenpark](https://www.lookout-spiele.de/en/games/baerenpark.html) | A |
| 34 | [Кланы Каледонии](https://hobbygames.ru/klani-kaledonii) | тяжёлая экономика | Karma Games — [Clans of Caledonia](https://karma-games.com/clans-of-caledonia/) | U |
| 35 | [7 чудес: Дуэль](https://hobbygames.ru/7-chudes-dujel) | дуэльная стратегия | Repos Production / Asmodee — [7 Wonders Duel](https://www.rprod.com/en/games/7-wonders-duel) | A |
| 36 | [Каркассон: Сафари](https://hobbygames.ru/karkasson-safari) | самостоятельная семейная | Hans im Glück — [семейный каталог, включая Safari](https://www.hans-im-glueck.de/en/unsere-spiele/family-games/) | U |

## Принятые assets

**Нет. Accepted count: 0.** Поэтому не существует строк, для которых можно честно зафиксировать одновременно asset URL, rights holder, разрешающую policy, attribution и допустимые transformation/rehosting.

## Почему доступные publisher assets не прошли

Ниже — ключевые первичные доказательства. Они покрывают явные запреты и пограничные policies; остальные строки с `U`/`N` не принимаются из-за отсутствия явного полного grant.

| Код / примеры | Exact source / rights holder | License / policy и evidence quote | Attribution | Transformation / rehosting | Решение |
|---|---|---|---|---|---|
| Hobby Games images для любых 36 | Любая canonical product page, например [Каркассон](https://hobbygames.ru/karkasson); администрация Hobby Games | Footer: **«Копирование материалов разрешено только по согласию администрации»** | не определена | без согласия копирование, а значит re-hosting, не разрешено; resize/crop также не разрешены | отклонить; crawlability ≠ license |
| `S`: Серп | [Scythe art gallery](https://stonemaiergames.com/games/scythe/gallery/); Stonemaier Games / Jakub Rozalski | **“These images are copyrighted content and may only be used with written permission of Stonemaier Games. Please attribute credit to Jakub Rozalski, Scythe, and Stonemaier Games.”** | Jakub Rozalski, Scythe, Stonemaier Games | только с письменным разрешением; публичного grant на derivatives/rehosting нет | отклонить |
| `C`: Арнак | [CGE Terms §2](https://www.czechgames.com/terms-and-conditions); Czech Games Edition | **“You agree not to reproduce, duplicate, copy … any portion of the Service … without express written permission by us.”** | не определена | download страницы не даёт права копировать, трансформировать или re-host | отклонить |
| `A`: Pandemic, Eldritch Horror, Citadels и студии ANA | [Guidelines for Community Use (PDF)](https://images-cdn.fantasyflightgames.com/filer_public/fa/b1/fab15a15-94a6-404c-ab86-6a3b0e77a7a0/ip_policy_031419_final_v21.pdf); Asmodee North America | **“this policy is not a license”**; также policy действует только на owned IP и предупреждает, что многие игры содержат права других компаний | copyright notice из упаковки/правил рядом с каждым artwork | допускаются Fan Creations, но не дан явный license на скачивание конкретного press asset и его responsive derivatives; third-party IP отдельно не покрыта | не подтверждено |
| `A`: Asmodee corporate/studio website content | [Asmodee GTU §3](https://corporate.asmodee.com/gtu); Asmodee Group | **“Any reproduction or representation … is prohibited without the prior authorization of ASMODEE GROUP and, where applicable, the licensors and rights holders.”** | не определена | prior authorization нужна до rehosting; transformation grant отсутствует | отклонить |
| `D`: Дюна: Империя | [Dire Wolf Terms — Copyright Restriction](https://www.direwolfdigital.com/eula/); Dire Wolf Digital, плюс внешняя Dune IP | **“You will not copy or reproduce … modify … or create derivative works”**; **“All rights not expressly granted … are reserved.”** | не определена | прямо не разрешены copy/modify/derivatives; внешние права усиливают неопределённость | отклонить |
| `E`: Взрывные котята | [Exploding Kittens Terms](https://www.explodingkittens.com/pages/terms-of-service); Exploding Kittens, Inc. | Запрещено **“copy, reproduce, distribute, display, mirror, frame”** материалы неразрешённым способом и **“modify, adapt … or make derivative works”** из Content | не определена | responsive copies и rehosting прямо не покрыты разрешением | отклонить |
| `M`: Декодер | [Scorpion Masqué Terms §6](https://shop.scorpionmasque.com/policies/terms-of-service); Scorpion Masqué | **“You must not reproduce, distribute, modify, create derivative works of, publicly display … download, store, or transmit any … material … without our prior written consent.”** | не определена | перечислены все требуемые операции, но как запрещённые без письменного согласия | отклонить |
| `J`: Манчкин | [SJ Games Online Policy §II](https://www.sjgames.com/general/online_policy.html) и [Image Usage Guidelines](https://www.sjgames.com/general/guidelines/logos/); Steve Jackson Games | Policy разрешает до 10 pieces of art на fan pages и требует **“copy any graphics … to your server”**, artist credit и backlink. Но image guideline ограничена promotion of events и говорит **“Do not modify, crop, distort … or otherwise alter”;** разрешён только resize логотипов в этом узком event scope | artist credit, ссылка на product page, trademark/copyright notice и fan disclaimer | rehosting части art условно разрешён, но явного разрешения преобразовать cover/product art в responsive derivatives для portfolio нет; event-logo resize не расширяет scope | не подтверждено |

### Примеры `U` / `N` (rejected/uncertain)

| Game | Что найдено | Почему не принимается | Следующее действие |
|---|---|---|---|
| Крылья | [официальная product page](https://stonemaiergames.com/games/wingspan/) с media | найденная публичная страница не даёт полного grant download + derivatives + rehosting | запросить письменное разрешение у Stonemaier и художников |
| Остров духов | [официальная product page](https://shop.greaterthangames.com/products/spirit-island) | доступность CDN images не является media license | запросить GTG policy/письмо для конкретных файлов |
| Эверделл | [официальная карточка](https://tycoongames.com/products/everdell-standard-edition-3rd-edition) | downloadable/displayable image без explicit rights | запросить Tycoon Games и проверить права художника |
| Шакал / Spyfall | first-party страницы Hobby World ([Шакал](https://hobbyworld.ru/shakal-obnovlennaja-versija), [Spyfall](https://hobbyworld.ru/nahodka-dlja-shpiona-2-e-russkoe-izdanie)) | публичного media-license с transformations/rehosting не найдено | получить письмо Hobby World с точным asset manifest |
| Черепашьи бега | [Hobby Games product](https://hobbygames.ru/cherepashi-bega) | для конкретной русской коробки не удалось однозначно связать artwork с текущим глобальным rightsholder и policy | запросить цепочку прав у локализатора; до ответа media не использовать |
| Каскадия | [AEG product page](https://www.alderac.com/cascadia/) | publisher page есть, explicit full grant нет; artwork может включать отдельные права | запросить AEG/Flatout и artist clearance |

## Прямые последствия для реализации

- **Seed:** можно детерминированно завести 36 metadata records со ссылками на Hobby Games, но `cover_url`/gallery должны указывать только на наши оригинальные assets. Не hotlink и не копия publisher/Hobby Games CDN.
- **Storage:** для текущего решения не нужно зеркалировать чужие publisher assets. Canonical recoverable source для оригинального media должен быть наш versioned manifest + source files.
- **Attribution model:** всё равно стоит предусмотреть поля `source_url`, `rights_holder`, `license_url`, `attribution`, `license_snapshot`, `transformations_allowed`, `rehosting_allowed`, чтобы письменные разрешения можно было добавить позднее без смены схемы.
- **Нельзя автоматически повышать статус:** press kit, retailer pack, Google Drive/Dropbox download, watermark-free PNG или robots allowance не заменяют grant.
- **Практическая рекомендация:** быстрее и безопаснее сделать 36 оригинальных нейтральных cover illustrations/gradients для портфолио, чем собирать 36 индивидуальных письменных publisher permissions. Если коммерческий запуск потребует настоящих обложек, это отдельный licensing workstream.

## Проверяемая формулировка результата

На дату среза найдены 36 валидных metadata-кандидатов, но **ни одного** publisher asset, для которого первичный публичный источник одновременно и явно разрешает download, responsive transformation и публичный non-commercial re-hosting. Gap не заполнен двусмысленными press assets; accepted count остаётся **0/36**.
