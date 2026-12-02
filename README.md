# Estatein - сайт агентства недвижимости

Estatein - учебный сайт агентства недвижимости, разработанный в рамках курса по веб-программированию. В основе - дизайн-макет **Real Estate Business Website UI Template - Dark Theme** от Produce UI. На странице есть каталог объектов, отзывы клиентов и ответы на частые вопросы.

## Скриншоты

| Десктоп · 1440 px | Мобильная версия · 390 px |
| --- | --- |
| <img src="docs/screenshots/desktop.webp" width="640" alt="Первый экран Estatein на десктопе"> | <img src="docs/screenshots/mobile.webp" width="220" alt="Первый экран Estatein на мобильном"> |

## Что реализовано

Сетка адаптируется от 320 px: на телефоне видна одна карточка, на планшете - две, на широком экране - три. Стрелки переключают карточки, а ссылка **View All** раскрывает весь список. При выключенном JavaScript весь каталог остаётся видимым.

- Мобильное меню поддерживает клавиатуру и закрывается по `Escape`.
- **View Property Details** открывает нативный `<dialog>` с фотографией, характеристиками и ценой. Диалог закрывается кнопкой, по `Escape` или нажатием на затемнение.
- **Read More / Read Less** раскрывает ответ в FAQ.
- Email-форма демонстрационная. Браузер проверяет формат адреса и показывает результат локально. Адрес не отправляется и не сохраняется.

## Технологии

HTML5, CSS3 и JavaScript без фреймворков. Вёрстка использует БЭМ, Flexbox и CSS Grid. Фотографии хранятся в WebP, изображения карточек загружаются лениво.

## Как запустить

Откройте `index.html` в браузере. Для запуска через HTTP выполните из папки проекта `python3 -m http.server 8000` и откройте `http://localhost:8000`. Установка зависимостей и сборка не требуются. Изображения находятся в `assets/`. Для загрузки Urbanist нужен доступ к Google Fonts.

## Ссылки

- [Макет Estatein в Figma](https://www.figma.com/design/QrBEz83XapH99twD7dYLcr/Real-Estate-Business-Website-UI-Template---Dark-Theme-%257C-Produce-UI--Community---Copy-?node-id=139-6238)
- [Estatein на GitHub Pages](https://yaroslavsolovev.github.io/Estatein/)
