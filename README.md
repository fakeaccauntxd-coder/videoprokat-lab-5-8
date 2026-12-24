# ИС «Видеопрокат»

Учебный прототип локальной системы учёта экземпляров фильмов, выдач и возвратов. Python 3.10+ и SQLite из стандартной библиотеки.

## Запуск

Из каталога проекта:

    python -m videorental --db rental.sqlite3 init
    python -m videorental --db rental.sqlite3 add V01 "Солярис"
    python -m videorental --db rental.sqlite3 rent V01 "Клиент" --date 2026-03-10
    python -m videorental --db rental.sqlite3 list
    python -m videorental --db rental.sqlite3 overdue --date 2026-03-14
    python -m videorental --db rental.sqlite3 return V01 --date 2026-03-14

Срок выдачи составляет три календарных дня. Просрочка наступает на следующий день после срока возврата. При отсутствии параметра даты используется текущая дата.

## Проверка

    python -m unittest discover -s tests -v

Интерфейс командной строки вызывает сервис правил, сервис обращается к репозиторию SQLite. Прототип рассчитан на одного оператора. Авторизация, платежи, сетевой доступ и резервное копирование в прототип не входят.
