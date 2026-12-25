# Публикация двойной визитки (RU + EN) на GitHub Pages за 3 минуты

В этой папке лежат готовые статические файлы для вашего аккаунта GitHub **[CASTRO91](https://github.com/CASTRO91)**:
- `index.html` — карточка для **РБ и СНГ (RU)**
- `en.html` — карточка для **зарубежных клиентов (EN)**
- `demo-sto.html` — живое демо лендинга с квизом (пример СТО)

После публикации у вас будут бесплатные HTTPS-ссылки:
- RU: `https://castro91.github.io/`
- EN: `https://castro91.github.io/en.html`
- Demo: `https://castro91.github.io/demo-sto.html`

---

## Вариант 1 — через браузер (самый быстрый, без консоли)
1. Откройте [github.com/new](https://github.com/new).
2. Введите **Repository name**: `CASTRO91.github.io` (строго так — для главного домена Pages).
3. Выберите **Public** → нажмите **Create repository**.
4. Нажмите **uploading an existing file** → перетащите из `c:\money\site\` три файла: `index.html`, `en.html`, `demo-sto.html`.
5. Нажмите **Commit changes**.
6. Зайдите в **Settings → Pages** → проверьте, что Source = **Deploy from a branch**, Branch = **main / (root)**. Через 1–2 минуты сайт откроется на `https://castro91.github.io/`.

## Вариант 2 — через Git в PowerShell
```powershell
cd c:\money\site
git init
git add index.html en.html demo-sto.html README.md
git commit -m "Launch RU/EN portfolio cards and demo"
git branch -M main
git remote add origin https://github.com/CASTRO91/CASTRO91.github.io.git
git push -u origin main
```

---

## Важное юридическое напоминание (РБ, декабрь 2026)
- На `en.html` **специально нет** адресов личных криптокошельков: прямой приём крипты за услуги на личный кошелёк нарушает Указ № 367 / Указ № 19 (ст. 13.3 КоАП РБ).
- Когда в официальном реестре Нацбанка РБ (`nbrb.by`) появится первый действующий криптобанк и вы откроете там счёт, блок **«Regulated Crypto-Bank Rails»** можно обновить на `Available Now` (только для нерезидентов!).
