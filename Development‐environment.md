# Окружение разработки

## Инструменты

- Операционная система: Windows.
- Система контроля версий: Git.
- Платформа совместной разработки: GitHub.
- Редактор: Visual Studio Code.
- Браузер для работы с GitHub и проверки приложения.

## Сервисы проекта

- GitHub Issues — учёт задач.
- GitHub Projects — планирование работы.
- GitHub Wiki — документация.
- GitHub Actions — автоматизация сборки и тестирования.

## Сборка и локальное развёртывание

- Для сборки нужен Python 3.12 с доступной командой py -3.12. Зависимости приложения перечислены в requirements.txt. Тесты запускаются через unittest, build.py создаёт dist/shop.zip.
- На локальном компьютере предварительно настраиваются каталог shop-deploy, виртуальная среда .venv, папки data, logs и releases, ключ сессий в data и задача Windows ShopLocalServer. У пользователя, от имени которого запускается задача, должен быть доступ к этим файлам.
- Задача запускает локальный run-server.py через Python. Скрипт читает из process.json путь appFile и SHA version, передаёт приложению порт 8001, путь к постоянной базе SQLite, ключ сессии и SHA выпуска. Вывод сервера пишет в logs/server.log.
- CI передаёт shop.zip из задания Build and test в Deploy locally. deploy.ps1 распаковывает выпуск, записывает process.json, перезапускает ShopLocalServer и ждёт, пока /health вернёт status=ok и ожидаемый SHA.
- База data/shop.db хранится отдельно от releases. После запуска магазина проверьте каталог и корзину на http://127.0.0.1:8001.

## Навигация

- [Начало работы](https://github.com/Isaev-mirea/01-test/wiki/Getting%E2%80%90started)
- [Главная страница](https://github.com/Isaev-mirea/01-test/wiki/Home)