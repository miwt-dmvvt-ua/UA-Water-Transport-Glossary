# Глосарій термінів у сфері водного транспорту України (Static JSON Edition)

Автономний веб-сайт глосарію, який працює **без баз даних, без Supabase та без складних налаштувань**.

## Як розгорнути проєкт у 2 кроки:

1. Скопіюйте `index.html` та `glossary_clean.json` (або вихідний розпарсений JSON) в одну папку вашого веб-сервера чи репозиторію GitHub Pages.
2. Відкрийте `index.html` у браузері. Сайт автоматично підхопить JSON-файл із термінами і забезпечить миттєвий пошук, фільтрацію та аналітику!

## Парсинг вашого PDF:
```bash
python3 parse_glossary.py --pdf glossary.pdf -o glossary_raw.json --eps 2 --tol 5
python3 autofix_terms.py glossary_raw.json -o glossary_clean.json
```
Отриманий файл `glossary_clean.json` покладіть поряд із `index.html`.
