# IskraJoDesign портфолио

Статичен веб-сајт од 21 страница (7 страници x 3 јазици). Нема зависности и нема надворешни скрипти или CSS. Страниците се генерирани од еден шаблон со скрипта build.py (чуваат се во /mnt/project-files/portfolio-export/seo-build/), а HTML датотеките во овој репозиториум се готовиот резултат.

## Структура

    index.html          почетна (македонски): HTML, CSS и JavaScript
    proekti/ za-mene/ prasanja/ kontakt/ privatnost/ uslovi/    останатите страници (македонски), секоја со свој index.html
    en/  sr/            истите седум страници на англиски и српски
    404.html            страница за грешка 404 (GitHub Pages ја прикажува сама; користи патека /portfolio/, па ако сајтот се префрли на свој домен, смени ја)
    img/                148 датотеки, сите се користат на страницата (.webp, плус og.jpg и apple-touch-icon.png)
    fonts/              8 фонтови (woff2): Old Standard TT, Spectral и Unbounded, кирилица и латиница
    robots.txt          правила за пребарувачи
    sitemap.xml         мапа на сајтот
    README.md           овој опис

Секоја страница има своја адреса, наслов, опис, canonical и hreflang врски. Сите 21 адреси се во sitemap.xml. Старите врски од типот `#/prasanja` и `#contact` се пренасочуваат на новите адреси.

## Јазици

Македонски (стандарден), англиски и српски (кирилица). Јазикот се менува без освежување на страницата, преку МК / EN / SR во врвот.

## Објавување на GitHub Pages

Репозиториум: `iskrajodesign/portfolio`, гранка `main`, папка `/ (root)`.
Адреса: https://iskrajodesign.github.io/portfolio/

Објавувањето е преку Git push во гранката `main`. Нема build и нема дополнителни чекори.

Подесување (еднаш): Settings, Pages, Source: "Deploy from a branch", Branch: `main`, папка `/ (root)`.
По секој push, сајтот се освежува за 1 до 2 минути. Ако промената не се гледа, направи тврдо освежување (Ctrl+Shift+R).

## Адреса во `<head>`, sitemap и robots

`canonical`, `og:url`, `og:image`, JSON-LD и `sitemap.xml` моментално се поврзани со https://iskrajodesign.github.io/portfolio/. Ако адресата на сајтот се смени (на пример свој домен), таа се менува на сите тие места.

## Формулар

Формуларот праќа преку FormSubmit на iskrajodesign@gmail.com. Првиот пат FormSubmit праќа е-маил за потврда, а пораките стигнуваат дури откако ќе се потврди. Ако праќањето не успее, се нуди врска за испраќање преку е-пошта.

## Фонтови

Old Standard TT, Spectral и Unbounded (латиница и кирилица) се чуваат во папката `fonts/` како woff2. Нема повици кон Google. Лиценца OFL (Fontsource).

## Надворешни врски

Проектите се отвораат на `iskrajodesign.github.io/...` страници. Закажувањето води до Calendly (https://calendly.com/iskrajodesign/30min).
