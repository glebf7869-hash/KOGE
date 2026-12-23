# КОГЭ — веб-тренажёр (устная часть, английский язык)

Готовый репозиторий для публикации на **GitHub Pages** через GitHub Actions.

## Быстрый старт
1. Распакуйте архив в корень репозитория.
2. Запушьте в ветку `main`.
3. В репозитории откройте **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Состав
- `.github/workflows/pages.yml` — автодеплой на GitHub Pages.
- `index.html` — станционный флоу, таймеры, запись голоса, ASR и проверка через бесплатные API.
- `tasks.json` — банк заданий для автоподгрузки по `./tasks.json`.
