# Сайт Даниала Нарымбаева

## Что в папке

```
danial-site/
├── index.html              ← весь сайт: разметка, стили и скрипт в одном файле
├── README.md               ← эта инструкция (на сайт не влияет)
└── img/
    ├── logo-*.png          ← логотипы кейсов
    ├── shot-*.jpg          ← скриншоты аккаунтов
    ├── favicon.svg         ← иконка во вкладке браузера
    ├── apple-touch-icon.png← иконка, если сайт добавят на экран iPhone
    └── og.png              ← картинка-превью, когда кидаешь ссылку в WhatsApp/Telegram
```

Отдельный CSS-файл не нужен: стили уже внутри index.html.
Главное правило: index.html и папка img должны лежать рядом, в корне.

## GitHub Pages: пошагово

1. Зарегистрируйся на github.com.
   Логин станет частью адреса: `логин.github.io`.
2. Нажми «+» → New repository.
   - Назови репозиторий **ровно** `логин.github.io`, например `danial.github.io`.
     Тогда сайт будет по адресу без хвоста. Если назвать иначе, например `cv`, адрес будет `логин.github.io/cv`.
   - Поставь Public.
   - Нажми Create repository.
3. На странице репозитория нажми «uploading an existing file».
4. Перетащи **содержимое** папки danial-site: файл index.html и папку img целиком.
   Саму папку danial-site перетаскивать не надо, иначе сайт окажется по адресу …/danial-site/.
5. Внизу нажми Commit changes.
6. Открой Settings → Pages.
   - В Source выбери Deploy from a branch.
   - Branch: main, папка / (root).
   - Нажми Save.
7. Подожди 1–3 минуты и обнови страницу Settings → Pages.
   Сверху появится ссылка «Your site is live at …».
8. Проверь сайт с телефона.

### Как потом что-то поменять

Открой файл в репозитории, нажми карандаш (Edit), исправь и нажми Commit.
Чтобы заменить картинку, загрузи файл с тем же именем через Add file → Upload files.
Сайт обновится через 1–2 минуты. Если не видно изменений, обнови страницу с Ctrl+Shift+R.

## Превью ссылки в мессенджерах

Когда узнаешь адрес сайта, открой index.html и найди строку:

```
<meta property="og:image" content="img/og.png">
```

Замени в ней путь на полный адрес, например:

```
<meta property="og:image" content="https://danial.github.io/img/og.png">
```

Без полного адреса WhatsApp и Telegram могут не показать картинку.

## Свой домен (по желанию)

Например, danial.kz. Купить можно на ps.kz или hoster.kz, .com — на Namecheap или Cloudflare.

1. В GitHub открой Settings → Pages → Custom domain, впиши домен и нажми Save.
2. У регистратора домена добавь DNS-записи:
   - 4 записи **A** для `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - запись **CNAME** для `www` → `логин.github.io`
3. Через 15 минут — сутки, когда домен заработает, поставь галочку Enforce HTTPS.

## Другие варианты хостинга

| Способ | Как | Плюсы |
|---|---|---|
| **Netlify Drop** | app.netlify.com/drop → перетащить папку danial-site | Самый быстрый: 30 секунд, без GitHub |
| **Vercel** | vercel.com → Add New → Project → импорт репозитория с GitHub | Сам обновляет сайт после каждого изменения в GitHub |
| **Cloudflare Pages** | dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets | Быстро открывается в СНГ, удобно, если домен тоже там |
| **Tilda / Taplink** | — | Не подходят: туда нельзя загрузить свой HTML целиком (в Tilda только кусками через блок T123) |

Все варианты бесплатные.

## Шрифты

Заголовки набраны SF Pro. На iPhone и Mac он встроенный.
На Windows и Android вместо него автоматически подставляется похожий Inter Tight из Google Fonts.
Ничего загружать не нужно.
