# PROMPT — Kaspi Объявления: исследование и расширение поиска OLXmonitor

Самостоятельный документ-задание. Исследование 26.12.2026, сайт `https://obyavleniya.kaspi.kz`. Метки: **[наблюдалось]** — из реального ответа сайта или его JavaScript,
**[не проверено]** — гипотеза.

> **Kaspi Объявления ≠ Kaspi Shop.** Это доска частных и бизнес-объявлений (аналог OLX), а не каталог товаров с продавцами. У них свои категории, свои id, свои фильтры и свой API.
> Не объединять с `PROMPT_KASPI_SHOP_RESEARCH.md`; общими могут быть только технические компоненты OLXmonitor.

## 1. Цель
Подготовить требования для четвёртого направления поиска OLXmonitor «Kaspi Объявления» с учётом **реальных** категорий и фильтров площадки, а также данных для LLM-анализа.

## 2. Использованные инструменты и метод
* **Website Replication Skill** — только как методика исследования (метки evidence, read-only, редактирование персональных данных, запрет копирования интерфейса/вёрстки). Сайт не воспроизводился.
* Браузерная автоматизация не использовалась: сайт — Nuxt 2 с серверным рендерингом, и **публичные HTML-страницы содержат полное состояние приложения** (`window.__NUXT__`, Pinia): дерево категорий, определения фильтров, первая страница объявлений. Читались: главная страница, 44 страницы категорий, одна страница объявления, 19 публичных JS-файлов (`/_nuxt/*.js`). Всего ≈ 70 GET-запросов к публичным страницам с паузой 1–2 с.
* **robots.txt площадки** (`https://obyavleniya.kaspi.kz/robots.txt`) для `User-agent: *` запрещает: `/api/*`, `/gateway/*`, `/app/*`, `/msg/*`, `/oauth/*`, `/*?query`, `/*sortBy`, `/*view=`, `/*&`, `/?page=*`; разрешает `/*.js`, `/*.css`. **Поэтому вызовов `/api/*` и URL с параметрами запроса не выполнялось.** Формат параметров API ниже взят из JavaScript клиента и **вживую не проверен**. Это принципиальное ограничение и одновременно требование к реализации (§9).
* Данные из объявлений (имена, телефоны, текст) в отчёт не включены; сохранена только структура.
* Сохранены сведения (без персональных данных): `docs/research/kaspi-classifieds-tree.json` (458 узлов), `docs/research/kaspi-classifieds-filters.json` (фильтры 44 категорий).

## 3. Структура сайта [наблюдалось]
* Три уровня: **10 разделов** (уровень 0), 101 узел уровня 1 и 347 узлов уровня 2; всего 458 узлов (60 «section» и 398 «category»). **Идентификаторы уникальны только в пределах типа**: `section 5` («Электроника») и `category 5` («Кофеварки и кофемашины») — разные узлы. В объявлениях `categoryIds` — цепочка `['5','12','268']` (раздел, подраздел, категория).
* URL категории — путь из `breadcrumbs`: `/elektronika/computery/noutbuki/`; объявление: `/a/{id}` (или `/a/{alias}-{id}`).
* Регионы: 433 населённых пункта в справочнике, ключ вида `kz/alm/abay` (страна/область/город), у каждого `lo/la` (координаты) и тип (`town`…).

### Разделы верхнего уровня
Таблица считает всех потомков раздела (подразделы и листья). Иерархия в данных: у листа `sectionId` — прямой родитель, `parentSectionId` — раздел верхнего уровня.

| id | Alias | Раздел | Descendants (all levels) | Examples |
|---|---|---|---|---|
| 8 | uslugi | Услуги | 82 | Строительство и ремонт; Транспорт и перевозки; Автоуслуги; Образование, курсы; Ремонт и обслуживание техники; Красота и здоровье |
| 199 | prokat-i-arenda | Прокат и аренда | 11 | Прокат товаров; Аренда авто; Спецтехника; Все для мероприятий; Прочие товары; Платья и костюмы |
| 200 | apple | Apple | 8 | Смартфоны; Смарт-часы; Наушники; Ноутбуки и компьютеры; Планшеты; Клавиатуры и мыши |
| 107 | biznes | Для бизнеса | 50 | Сырье и материалы; Оборудование и техника; Продукты питания; Промышленные товары; Канцтовары; Мебель для офиса |
| 10 | lichnye-vezchi | Личные вещи | 33 | Одежда; Обувь; Для свадьбы; Аксессуары; Подарки; Товары для красоты и здоровья |
| 5 | elektronika | Электроника | 89 | Компьютеры; Фото- и видеокамеры; Телефоны, гаджеты; ТВ и видео; Аудиотехника; Игровые приставки |
| 6 | dom-dacha | Для дома и сада | 50 | Мебель и интерьер; Ремонт и строительство; Инструменты и инвентарь; Растения; Домашний текстиль; Бытовая химия |
| 3 | detyam | Детям | 27 | Детская одежда; Детская обувь; Детская мебель; Автокресла; Детские велосипеды; Детский транспорт |
| 9 | hobby-otdyh | Хобби и спорт | 78 | Коллекционирование; Музыкальные инструменты; Спорт и отдых; Книги, журналы; Велосипеды; Билеты |
| 4 | zhivotnye | Животные | 20 | Услуги для животных; Бюро находок; Аквариумные рыбки; Грызуны; Кошки; Птицы |

Полные таблицы: см. Приложение A и файл `docs/research/kaspi-classifieds-tree.json`.

### Чего в дереве НЕТ (важно для задания)
Поиск по названиям всех 458 узлов: **нет** «Недвижимость» (ни продажи, ни аренды, ни комнат, ни площади), **нет** «Транспорт/Автомобили» (есть только «Аренда авто» как прокат, «Автокресла», услуги «Автосервис/Эвакуатор/Автострахование»), **нет** «Работа/Вакансии» (в коде клиента вакансии ведут на отдельный сервис `KASPI_JUMYS_BASE_URL = https://jumys.kaspi.kz`), нет раздела «Автотовары». Поэтому требования по недвижимости (комнаты, этажность, тип здания, срок аренды) для этого источника **невыполнимы**: таких данных на площадке нет. Эти категории остаются за OLX.kz (`filter_float_etazh`, `filter_enum_kolichestvokomnat`… — см. `docs/RESEARCH-OLX-KZ.md`).

## 4. Фильтры [наблюдалось в SSR-состоянии 44 страниц категорий]
Страница категории содержит `filter.parameters.category` — определения **параметров категории**: `label`, `type` (`selectbox`, `radio`, `check`, `range`), `htmlType` (`string`, `boolean`, `integer`), `paramId`, `inUrl`, `options[] {key, value, data{value_en, value_kz}}`, а `filter.narrow.price` — `min`/`max` цены в категории (диапазон слайдера). Общее число объявлений категории — `filter.advertCount`.

**Общие (статические) фильтры любой категории** — из клиентского JS **[не проверено вживую]**: цена от/до; «Бесплатно» (`deal-type=besplatno`); «Торг» (`deal-type=4`); «Обмен» (`interested-in-exchange`, paramId 234); «С фото»; «Рядом» (геолокация `map-latitude/map-longitude`); «Возможна доставка» (`vozmozhna-dostavka`, paramId 668) или «Возможен выезд» (`vozmozhen-vyezd`, paramId 669, у услуг и проката); зарплата `salary-min/max` (вакансии); регион (ключ города).

**Сортировка** (ключи клиента): `relevant`, `firstNew` (дата ↓), `firstOld` (дата ↑), `priceLow` (цена ↑), `priceHigh` (цена ↓), `distance`, а для вакансий `salaryLow/High`.

**Параметры категорий (сводка по выборке из 44 страниц):**
* **Производитель** есть только у 5 из 44: Мобильные телефоны (152 значения), Телевизоры (128), Ноутбуки (30), Мониторы (45), Кофеварки и кофемашины (183). Модельного фильтра **нет нигде**; зависимостей «бренд → модель» (`parentId`) нет — у всех 90 определений `parentId = null`.
* **Состояние** (`radio`: Новый / Б/у) — у 24 из 44; у категорий услуг и строительных материалов нет.
* **Возможна доставка** — у 33 из 44; **Возможен выезд** — у 8 (услуги).
* **Диапазоны** (`range`) — только размер одежды и обуви (4 категории).
* **Тип/вид** (список) — у части категорий (фитнес, охота и рыбалка, велосипеды «Тип», игрушки «Тип», плиты «Тип плиты» и «Тип варочной поверхности», кофеварки «Тип» и «Используемый кофе», одежда «Тип одежды» и «Возраст», мониторы «Диагональ экрана»), порода у кошек (36) и собак (77).
* **Строительство и ремонт и инструменты** — Стройматериалы, Инструменты, Двери, Окна, Сантехника, Электрика, Строительное оборудование, Станки: **нет ни бренда, ни модели, ни технических характеристик**; максимум — «Состояние» (Инструменты) и «Возможна доставка». Услуги (Отделка, Сантехник, Электрик) — только «Возможен выезд». Прокат строительных инструментов — «Возможен выезд».
* Мебель (Диваны, Кровати, Кухонные гарнитуры, Шкафы) — «Состояние» и «Возможна доставка», **без** материала, размера, цвета.
* Apple (Смартфоны) — **0** параметров.
* Аренда авто и Спецтехника — **0** параметров (ни марки, ни года, ни типа).

Полная таблица A (44 категории × фильтры) приведена ниже (раздел «Приложение A»).

## 5. Объявления: что доступно для поиска и LLM-анализа [наблюдалось]
**Список (SSR первой страницы, 24 объявления)** — поля: `id`, `storage`, `alias`, `categoryIds`, `appliedServices`, `photoNumber`, `photoUrl`, `price` (строка), `priceType`, `title`, `text` (начало описания), `region`, `date`, `owner{ id, name, dateOnSite, kaspiAccount.isBusiness }`, `template`, `actionButtons`, `isPromoted`; пагинация по токену (`token`, `offset`), общее число — `count`.
**Страница объявления (SSR HTML)** — блок «Параметры» (`params__label`/`params__value`: Состояние, Производитель и т. п.), полное описание, фото, владелец. Структурированных `params` в списке **нет**, поэтому состояние/бренд для объявления доступны только со страницы объявления (+1 запрос на объявление).
**Недостатки данных для LLM:** нет модели/технических характеристик/комплектации как полей — только свободный текст описания; цена — строка; нет единого признака «обмен» в списке.

## 6. Сравнение с OLX.kz и текущим OLXmonitor
| Возможность | OLX.kz (реализовано в OLXmonitor) | Kaspi Объявления |
|---|---|---|
| Категории | дерево + глубокие уровни, 2053 id в каталоге фильтров | 3 уровня, 458 узлов |
| Недвижимость / авто / работа | есть | **нет** (работа — отдельный `jumys.kaspi.kz`) |
| Характеристики по категории | 523 enum + 164 диапазона | единицы: бренд у 5 категорий, тип/вид, состояние, доставка, размеры |
| Бренд → модель | есть (марка = категория, модель = зависимый список) | нет |
| Диапазоны (год, пробег, площадь) | есть | только размер одежды/обуви |
| Состояние | `filter_enum_state` не везде | `sostoyanie` у 24 из 44 |
| Обмен | клиентский признак | серверный фильтр `interested-in-exchange` [из JS] |
| Тип продавца | `owner_type` | `kaspiAccount.isBusiness` в объявлении, фильтра не обнаружено |
| Бесплатно / торг / рядом | нет | есть (из JS) |
| Публичный API для автоматического использования | да, `/api/v1/offers` | **запрещён robots.txt для краулеров** (`/api/*`, параметры) |

## 7. Выявленные недостатки площадки (для планирования)
1. Нет серверных фильтров по моделям, техническим характеристикам, материалам, размерам мебели.
2. В категориях строительства нет брендов и характеристик: поиск только по тексту.
3. Нет недвижимости, транспорта и вакансий.
4. Состояние объявления нет в списке — нужен запрос страницы объявления.
5. Доступ к API для сторонних программ не предусмотрен (robots.txt), формат не документирован.
6. `sitemap.xml` указан в robots.txt, но отвечает 404.

## 8. Предложения по улучшению OLXmonitor (самостоятельные находки)
* Показывать в диалоге поиска **только те фильтры, которые реально есть у категории** источника; для Kaspi Объявлений — состояние, производитель, тип/вид, доставка/выезд, размеры.
* Локальные «характеристики из текста» для Kaspi Объявлений (модель, объём памяти, диагональ) — извлечение LLM из заголовка и описания с кэшем: частично заменяет недостающие серверные фильтры (помечать как «оценка модели»).
* Единая нормализованная модель объявления (`source`, `category_path`, `params{}`, `price`, `currency`, `seller_kind`, `region`) — OLX и Kaspi заполняют её каждый своим адаптером.
* Для категорий без бренда — фильтры по ключевым словам и «исключающие слова» (уже есть).
* Мониторинг «снижение цены» и «повторное появление» работают одинаково для любого источника.

## 9. Требования к реализации в OLXmonitor
**Соответствие правилам площадки (обязательно)**
1. Адаптер перед запросами читает и **выполняет** `robots.txt` (разбор `Disallow`/`Allow` с шаблонами `*`), отказывается от запрещённых URL, логирует отказ как диагностическое событие `kaspi_classifieds: robots`.
2. Допустимые запросы по умолчанию — публичные HTML-страницы категорий и объявлений без query-строки. API (`/api/*`, `/gateway/*`) и URL с параметрами **не вызывать**, пока владелец площадки не разрешит (или не появится официальный API). Эту границу вынести в конфигурацию профиля источника (`respect_robots = true`, нельзя отключить в интерфейсе без явного предупреждения).
3. Частота: не более 1 запроса в 2 с; опрос поиска не чаще 15 мин; идентифицируемый `User-Agent` приложения; уважать `429`/`Retry-After`.
4. Без обхода защит, прокси-ротации и подмены отпечатка.
**Данные и архитектура**
5. Источник `kaspi_classifieds` — отдельный тип в `searches.source`; пространство id: `(type, id)` для категорий (type ∈ section/category!) и `advert_id` для объявлений; категории, фильтры, избранное хранятся с префиксом источника (тест на изоляцию от OLX и Kaspi Shop).
6. Справочник категорий: из `categoriesByLevel` главной страницы (кэш в БД, обновление раз в неделю, миграция); справочник фильтров категории: из `filter.parameters.category` страницы категории (кэш на категорию).
7. Поиск: выбор категории (раздел/подраздел/лист), регион, текст — **локальная фильтрация** по заголовку/описанию, цена от/до — локально (в первых 24 объявлениях страницы), состояние/производитель — только через параметры, подтверждённые разрешённым способом (иначе локально по странице объявления с кэшем `params`).
8. Парсер SSR-состояния: извлечение `window.__NUXT__` (вызываемая функция с аргументами) **без исполнения чужого JS в приложении** — разбор безопасным интерпретатором выражений либо выделение JSON-подобных литералов; при изменении формата — диагностика `format_changed`, а не падение.
9. Поля `Listing` расширить `params: Vec<(key,label,value)>` и `source`; `Listing.price` из строки с валютой «₸».
**GUI, бот, AI**
10. В диалоге поиска выбор источника; раздел «Характеристики» строится из определений выбранной категории; если у категории только «Состояние/Доставка», показывать их и сообщение «для этой категории площадка не предоставляет других фильтров».
11. Уведомления Telegram/GUI те же; тексты на EN/RU/UK/PL.
12. AI: payload `{source:"kaspi_classifieds", title, text, price, region, params, seller_is_business, category_path, listing_language:"русский или казахский"}`; по запросу извлекает недостающие характеристики из текста (помечаются как оценка); имя владельца не отправляется.
**Тесты**
13. Фикстуры (структура без персональных данных) в `fixtures/kaspi_classifieds.*`; тесты разбора дерева, фильтров 44 категорий (счётчики из §4), списка объявлений, страницы объявления, robots-разбора (запрещённые URL отклоняются), изоляции id; живой тест `--ignored` только на HTML-страницах.

## 10. Критерии проверки результата
* [ ] Дерево категорий загружается (10 / 101 / 347 узлов по уровням), id типов section/category не смешиваются.
* [ ] Для «Ноутбуки» предлагается «Производитель» (30 значений) и «Состояние», для «Строительные материалы» — только «Возможна доставка»; других фильтров не показывается.
* [ ] Для «Недвижимость» в этом источнике пользователю честно сообщается, что категории нет.
* [ ] Запрос к `/api/*` или URL с параметрами не отправляется (тест на robots).
* [ ] Новые объявления категории попадают в уведомления; повторный опрос не дублирует.
* [ ] Старые OLX-поиски не затронуты; БД мигрирует с резервной копией.
* [ ] `cargo test` зелёный; нет непереведённых строк.

## 11. Ограничения исследования
Живые ответы API не получались (robots.txt); формат параметров `p[paramId]`, `query[data][...]`, `sortBy[...]` взят из клиентского кода. Форма публикации объявления не изучалась (нужна авторизация, публикации выходят за рамки). Фильтры исследованы по выборке из 44 категорий из 398 (все категории, указанные в задании, кроме отсутствующих на площадке, включены). Детали ссылочных зависимостей «бренд ↔ категория» выводятся из определений параметров на 44 страницах.

## Приложение A. Параметры категорий (выборка из 44 категорий)
| Category | Path | Filter | Type | Values | Examples |
|---|---|---|---|---|---|
| Автокресла | `detyam/avtokresla` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Автокресла | `detyam/avtokresla` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Аксессуары для музыкальных инструментов | `hobby-otdyh/muzykalnye-instrumenty/aksessuary-dlya-muzykalnyh-instrumentov` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Аксессуары для музыкальных инструментов | `hobby-otdyh/muzykalnye-instrumenty/aksessuary-dlya-muzykalnyh-instrumentov` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Аксессуары для музыкальных инструментов | `hobby-otdyh/muzykalnye-instrumenty/aksessuary-dlya-muzykalnyh-instrumentov` | Тип (`tip-aksessuary-dlya-muzykalnyh-instrumentov`) | select | 7 | аксессуары для гитар, гитарная аппаратура, гитарные комплектующие, аксессуары для ударных инструментов |
| Аренда авто | `prokat-i-arenda/arenda-avto` | — |  |  |  |
| Бытовая техника | `uslugi/remont-obsluzhivanie-tehniki/remont-ustanovka-bytovoy-tehniki` | Возможен выезд (`vozmozhen-vyezd`) | check | 1 | Да |
| Горные велосипеды | `hobby-otdyh/velosipedy/gornye-velosipedy` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Горные велосипеды | `hobby-otdyh/velosipedy/gornye-velosipedy` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Горные велосипеды | `hobby-otdyh/velosipedy/gornye-velosipedy` | Тип (`tip-gornye`) | select | 2 | с женской рамой, с мужской рамой |
| Двери | `dom-dacha/remont-stroitelstvo/dveri` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Диваны и кресла | `dom-dacha/mebel-interer/divany-kresla` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Диваны и кресла | `dom-dacha/mebel-interer/divany-kresla` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Женская обувь | `lichnye-vezchi/obuv/zhenskaya-obuv` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Женская обувь | `lichnye-vezchi/obuv/zhenskaya-obuv` | Размер обуви (`razmer-obuvi-zhenskaya-obuv`) | range | range |  |
| Женская обувь | `lichnye-vezchi/obuv/zhenskaya-obuv` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Женская одежда | `lichnye-vezchi/odezhda/zhenskaya-odezhda` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Женская одежда | `lichnye-vezchi/odezhda/zhenskaya-odezhda` | Размер одежды (`razmer-odezhdy-zhenskaya-odezhda`) | range | range |  |
| Женская одежда | `lichnye-vezchi/odezhda/zhenskaya-odezhda` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Игрушки | `detyam/igrushki` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Игрушки | `detyam/igrushki` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Игрушки | `detyam/igrushki` | Тип (`tip-detskie-igrushki`) | select | 14 | Конструкторы, Интерактивные игрушки, Детское оружие, Мягкие игрушки |
| Инструменты | `dom-dacha/remont-stroitelstvo/instrumenty` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Инструменты | `dom-dacha/remont-stroitelstvo/instrumenty` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Коляски | `detyam/kolyaski` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Коляски | `detyam/kolyaski` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Компьютерная техника | `uslugi/remont-obsluzhivanie-tehniki/remont-obsluzhivanie-kompyuternoy-tehniki` | Возможен выезд (`vozmozhen-vyezd`) | check | 1 | Да |
| Кофеварки и кофемашины | `elektronika/tehnika-dlya-kuhni/kofevarki-kofemashiny` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Кофеварки и кофемашины | `elektronika/tehnika-dlya-kuhni/kofevarki-kofemashiny` | Используемый кофе (`ispolzuemyy-kofe-kofevarki-i-kofemashiny`) | select | 4 | для зернового кофе, для молотого кофе, для чалды, для капсульного кофе |
| Кофеварки и кофемашины | `elektronika/tehnika-dlya-kuhni/kofevarki-kofemashiny` | Производитель (`proizvoditel-kofevarki-i-kofemashiny`) | select | 183 | Adler, AEG, Akai, Animo |
| Кофеварки и кофемашины | `elektronika/tehnika-dlya-kuhni/kofevarki-kofemashiny` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Кофеварки и кофемашины | `elektronika/tehnika-dlya-kuhni/kofevarki-kofemashiny` | Тип (`tip-kofevarki-i-kofemashiny`) | select | 4 | капельные, эспрессо, комбинированные, электротурки |
| Кошки | `zhivotnye/koshki` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Кошки | `zhivotnye/koshki` | Порода (`poroda-koshki`) | select | 36 | Абиссинская, Американский керл, Бенгальская, Британская длинношерстная |
| Кровати и матрасы | `dom-dacha/mebel-interer/krovati-matrasy` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Кровати и матрасы | `dom-dacha/mebel-interer/krovati-matrasy` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Кухонные гарнитуры | `dom-dacha/mebel-interer/kuhonnye-garnitury` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Кухонные гарнитуры | `dom-dacha/mebel-interer/kuhonnye-garnitury` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Мобильные телефоны | `elektronika/telefony/mobilnye-telefony` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Мобильные телефоны | `elektronika/telefony/mobilnye-telefony` | Платформа (`platforma-mobilnye-telefony`) | select | 5 | Android, BlackBerry OS, Symbian, Windows |
| Мобильные телефоны | `elektronika/telefony/mobilnye-telefony` | Производитель (`proizvoditel-mobilnye-telefony`) | select | 152 | Acer, AGM, AIEK, AirOn |
| Мобильные телефоны | `elektronika/telefony/mobilnye-telefony` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Мониторы | `elektronika/computery/monitory` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Мониторы | `elektronika/computery/monitory` | Диагональ экрана (`razmer-ekrana-monitory`) | select | 10 | до 17'', 17'', 18'', 19'' |
| Мониторы | `elektronika/computery/monitory` | Производитель (`proizvoditel-monitory`) | select | 45 | Acer, Achieva, Alienware, AOC |
| Мониторы | `elektronika/computery/monitory` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Мужская обувь | `lichnye-vezchi/obuv/muzhskaya-obuv` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Мужская обувь | `lichnye-vezchi/obuv/muzhskaya-obuv` | Размер обуви (`razmer-obuvi-muzhskaya-obuv`) | range | range |  |
| Мужская обувь | `lichnye-vezchi/obuv/muzhskaya-obuv` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Мужская одежда | `lichnye-vezchi/odezhda/muzhskaya-odezhda` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Мужская одежда | `lichnye-vezchi/odezhda/muzhskaya-odezhda` | Размер одежды (`razmer-odezhdy-muzhskaya-odezhda`) | range | range |  |
| Мужская одежда | `lichnye-vezchi/odezhda/muzhskaya-odezhda` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Настольные компьютеры, моноблоки, серверы | `elektronika/computery/nastolnye-kompyutery-monobloki-servery` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Настольные компьютеры, моноблоки, серверы | `elektronika/computery/nastolnye-kompyutery-monobloki-servery` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Настольные компьютеры, моноблоки, серверы | `elektronika/computery/nastolnye-kompyutery-monobloki-servery` | Тип (`tip-nastolnye-kompyutery-monobloki-servery`) | select | 5 | в комплекте с монитором, миникомпьютеры, моноблоки, системные блоки |
| Ноутбуки | `elektronika/computery/noutbuki` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Ноутбуки | `elektronika/computery/noutbuki` | Производитель (`proizvoditel-noutbuki`) | select | 30 | 3Q, Другой, ASUS, Acer |
| Ноутбуки | `elektronika/computery/noutbuki` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Одежда для девочек | `detyam/detskaya-odezhda/odezhda-dlya-devochek` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Одежда для девочек | `detyam/detskaya-odezhda/odezhda-dlya-devochek` | Возраст (`vozrast-rebenka`) | select | 10 | 0-6 мес., 6-12 мес., 1-2 года, 3-4 года |
| Одежда для девочек | `detyam/detskaya-odezhda/odezhda-dlya-devochek` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Одежда для девочек | `detyam/detskaya-odezhda/odezhda-dlya-devochek` | Тип одежды (`tip-odezhda-dlya-devochek`) | select | 10 | Брюки, шорты, джинсы, Кофты и футболки, Верхняя одежда, Комбинезоны и боди |
| Окна и балконы | `dom-dacha/remont-stroitelstvo/okna-balkony` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Отделка, ремонт | `uslugi/stroitelstvo-remont/otdelka-remont` | Возможен выезд (`vozmozhen-vyezd`) | check | 1 | Да |
| Охота и рыбалка | `hobby-otdyh/sport-otdyh/ohota-rybalka` | Вид (`vid-ohota-i-rybalka`) | select | 13 | аксессуары для зимней рыбалки, катушки, лески (моно-, плетёные-), надувные лодки и подвесные двигатели |
| Охота и рыбалка | `hobby-otdyh/sport-otdyh/ohota-rybalka` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Охота и рыбалка | `hobby-otdyh/sport-otdyh/ohota-rybalka` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Плиты | `elektronika/tehnika-dlya-kuhni/plity` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Плиты | `elektronika/tehnika-dlya-kuhni/plity` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Плиты | `elektronika/tehnika-dlya-kuhni/plity` | Тип варочной поверхности (`tip-varochnoy-poverhnosti-plity`) | select | 3 | газовые, электрические, комбинированные |
| Плиты | `elektronika/tehnika-dlya-kuhni/plity` | Тип плиты (`tip-plity`) | select | 5 | кухонные плиты, компактные плиты без духовки, компактные плиты с духовкой, варочные поверхности |
| Сантехника | `dom-dacha/remont-stroitelstvo/santehnika-dlya-doma-i-dachi` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Смартфоны | `apple/iphones` | — |  |  |  |
| Собаки | `zhivotnye/sobaki` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Собаки | `zhivotnye/sobaki` | Порода (`poroda-sobaki`) | select | 77 | Акита, Аляскинский маламут, Американский бульдог, Английский бульдог |
| Спецтехника | `prokat-i-arenda/spetstekhnika` | — |  |  |  |
| Станки | `biznes/oborudovanie-tehnika/stanki` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Стиральные машины | `uslugi/remont-obsluzhivanie-tehniki/remont-stiralnyh-mashin` | Возможен выезд (`vozmozhen-vyezd`) | check | 1 | Да |
| Строительное оборудование | `biznes/oborudovanie-tehnika/stroitelnoe-oborudovanie` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Строительные инструменты | `prokat-i-arenda/prokat-tovarov/prokat-stroitelnyh-instrumentov` | Возможен выезд (`vozmozhen-vyezd`) | check | 1 | Да |
| Стройматериалы | `dom-dacha/remont-stroitelstvo/stroymaterialy` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Телевизоры | `elektronika/tv-i-video/televizory-plazmennye-paneli` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Телевизоры | `elektronika/tv-i-video/televizory-plazmennye-paneli` | Производитель (`proizvoditel-televizory-plazmennye-paneli`) | select | 128 | 3Q, Acer, AD NOTAM, AEG |
| Телевизоры | `elektronika/tv-i-video/televizory-plazmennye-paneli` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Телефоны и гаджеты | `uslugi/remont-obsluzhivanie-tehniki/remont-telefonov-gadzhetov` | Возможен выезд (`vozmozhen-vyezd`) | check | 1 | Да |
| Услуги сантехника | `uslugi/stroitelstvo-remont/santehnika` | Возможен выезд (`vozmozhen-vyezd`) | check | 1 | Да |
| Услуги электрика | `uslugi/stroitelstvo-remont/elektrika` | Возможен выезд (`vozmozhen-vyezd`) | check | 1 | Да |
| Фитнес и тренажеры | `hobby-otdyh/sport-otdyh/fitnes-trenazhery` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Фитнес и тренажеры | `hobby-otdyh/sport-otdyh/fitnes-trenazhery` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Фитнес и тренажеры | `hobby-otdyh/sport-otdyh/fitnes-trenazhery` | Тип (`tip-fitnes-i-trenazhery`) | select | 8 | беговые дорожки, велотренажеры, орбитреки и гребные тренажеры, силовые тренажеры |
| Шкафы и комоды | `dom-dacha/mebel-interer/shkafy-komody` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
| Шкафы и комоды | `dom-dacha/mebel-interer/shkafy-komody` | Состояние (`sostoyanie`) | radio | 2 | Б/у, Новый |
| Электрика | `dom-dacha/remont-stroitelstvo/elektrika-dlya-doma-i-dachi` | Возможна доставка (`vozmozhna-dostavka`) | check | 1 | Да |
