# migisweetlab.com

Сайт студии Migisweetlab и игры SortIt. Хостинг — GitHub Pages, домен — Porkbun.

| Страница | URL |
|---|---|
| Игра (лендинг) | https://migisweetlab.com/ |
| Privacy Policy (en) | https://migisweetlab.com/sortit/privacy/ |
| Support | https://migisweetlab.com/sortit/support/ |
| Lemo Dots (визитка, en / ru) | https://migisweetlab.com/lemodots/ · https://migisweetlab.com/lemodots/ru/ |
| Lemo Dots Privacy Policy (en / ru) | https://migisweetlab.com/lemodots/privacy/ · https://migisweetlab.com/lemodots/privacy/ru/ |
| TwistShelf (лендинг, поддержка) | https://migisweetlab.com/twistshelf/ · https://migisweetlab.com/twistshelf/support/ |
| TwistShelf Privacy Policy (en / ru) | https://migisweetlab.com/twistshelf/privacy/ · https://migisweetlab.com/twistshelf/privacy/ru/ |
| TwistShelf, короткая ссылка для шеринга (Android → Google Play, остальные → лендинг) | https://migisweetlab.com/ts |
| Продавцы рекламы AdMob | https://migisweetlab.com/app-ads.txt |

## Как править
- Политика и скриншоты берутся из игры: `build.py` копирует `privacy_{en,ru}.md` из `SortIt/shared/.../files/legal/` в `src/` и делает `assets/shot-*.webp` из эталонов скриншот-тестов (таблица `SHOTS` в `build.py`). Руками их не править — править в игре.
- Числа уровней (линейка, Дзен, Испытание, размер наборов) `build.py` считает по файлам уровней игры — руками не писать.
- Проверить, что сайт не отстал от игры: `python3 build.py --check` (код 1 — отстал). Путь к игре — `SORTIT_REPO`, по умолчанию `../SortIt`.
- После merge тикета SortIt, который меняет политику, спрайты товаров или эти эталоны, раннер agent-team сам запускает `build.py`, коммитит и пушит сайт (`after_merge` в `projects/sortit/project.yaml`).
- Ссылки на сторы — `APP_STORE_URL` / `GOOGLE_PLAY_URL` в начале `build.py`.
- Lemo Dots: тексты визитки — `LD_TEXT` в `build.py`, политика — `src/lemodots-privacy.*.md` (правится здесь), картинки — из `../LemoDot/store/` (`LD_SHOTS`, путь — `LEMODOT_REPO`), ссылка на Google Play — `LD_GOOGLE_PLAY_URL` (пока пусто — кнопка «Скоро»).
- TwistShelf: тексты — `ts_landing` / `ts_support` в `build.py`, политика — `src/twistshelf-privacy.*.md` (правится здесь), картинки `assets/twistshelf/` — кадры из `SortIt/twistApp/src/test/snapshots/`, обновляются вручную, ссылка на Google Play — `TS_GOOGLE_PLAY_URL` (пока пусто — кнопка «Soon on»). Адрес политики зашит в игру, не менять.
- `app-ads.txt` — код издателя AdMob, лежит в корне, `build.py` его не трогает.
- После правок: `pip install markdown pillow && python3 build.py`, затем commit + push.
