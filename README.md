# NASS Wear · квіз і посібники

Запустіть `npm start` у цій папці за допомогою Node.js 20 або новішої версії. Встановлювати пакети не потрібно. За замовчуванням сервер використовує порт 3000. Порт можна задати змінною `PORT`.

| Сторінка | Шлях |
| --- | --- |
| Prenatal Quiz | `/pages/prenatal-quiz` |
| Preconception Guide | `/pages/preconception-guide` |
| First Trimester Guide | `/pages/first-trimester-guide` |
| Second Trimester Guide | `/pages/second-trimester-guide` |
| Third Trimester Guide | `/pages/third-trimester-guide` |
| Postpartum Guide | `/pages/postpartum-guide` |

HTML, шрифти, зображення, файли для завантаження зі слайдів і скрипти квізу та посібників містяться в `public/`. Intercom вилучено з усіх сторінок.

Форми квізу використовують налаштування Klaviyo оригіналу. Продукти та оформлення замовлення відкриваються в магазині NASS Wear. Набір сторінок можна розмістити на статичному хостингу, налаштувавши відповідність шляхів із таблиці однойменним HTML-файлам у `public/` і зберігши шлях `/cdn/shop/` для ресурсів.
