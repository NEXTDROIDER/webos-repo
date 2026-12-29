# NEXTDROIDER webOS Repository

Каталог приложений для телевизоров LG webOS.

## Приложения

| Приложение | Версия | Тип | Описание |
|---|---:|---|---|
| [ATL WebOS](https://github.com/sarahahzub/WebOS-ATL) | 0.2.261 | native | Запуск Android-приложений на webOS. |
| NextDroid Root Checker | 1.0.2 | web | Проверка UID/GID, root-доступа, su, SELinux, архитектуры и ядра через Homebrew Channel. |

## NextDroid Root Checker 1.0.2

- **IPK:** [com.nextdroider.rootchecker_latest_all.ipk](com.nextdroider.rootchecker_latest_all.ipk)
- **SHA-256:** `97b62f54b19ac6b558a790cf31bf50426a1ad5ed5057b1d89d24193dce65bd19`
- **Размер:** 4828 байт
- **Package ID:** `com.nextdroider.rootchecker`
- **Архитектура:** `all`

Приложение вызывает службу Homebrew Channel: `luna://org.webosbrew.hbchannel.service/exec`.

Запускается фиксированная диагностическая команда чтения системной информации. Пользовательский ввод не передаётся в shell. Для работы необходим установленный и доступный Homebrew Channel.

## Установка

Скачайте IPK по ссылке выше и установите его доступным для вашей конфигурации инструментом установки homebrew-приложений webOS.

## Репозиторий

- Каталог пакетов: [manifest.json](manifest.json)
- Исходники приложения: [rootchecker/](rootchecker/)
- Issues: https://github.com/NEXTDROIDER/webos-repo/issues

При публикации новой сборки обновляйте IPK, SHA-256 и размер в `manifest.json` одновременно.
