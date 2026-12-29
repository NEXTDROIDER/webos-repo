# NEXTDROIDER webOS Repository

Каталог приложений и пакетов для телевизоров **LG webOS** от NEXTDROIDER.

## Приложения

| Приложение | Версия | Описание |
|---|---:|---|
| [ATL WebOS](https://github.com/sarahahzub/WebOS-ATL) | 0.2.261 | Запуск Android-приложений на webOS. |
| **NextDroid Root Checker** | 1.0.1 | Локальная диагностика root-доступа: UID/GID, наличие `su`, SELinux, архитектура и версия ядра. |

## Установка Root Checker

Скачайте [IPK-пакет](https://github.com/NEXTDROIDER/webos-repo/blob/main/com.nextdroider.rootchecker_latest_all.ipk) и установите его на совместимый телевизор LG webOS с помощью доступного для вашей конфигурации инструмента установки homebrew-приложений.

Иконка приложения: [rootchecker/icon.png](rootchecker/icon.png).

### Важно

Root Checker использует локальный сервис Homebrew Channel:

`luna://org.webosbrew.hbchannel.service/exec`

Для выполнения диагностики этот сервис должен быть установлен и доступен на телевизоре. Если сервис отсутствует или вызов запрещён, приложение сообщит, что проверка недоступна. Само наличие приложения **не означает**, что телевизор имеет root-доступ.

## Каталог

Основной индекс пакетов: [manifest.json](manifest.json).

В манифесте перечислены приложения и ссылки на их IPK-пакеты и иконки.

## Структура репозитория

```text
.
├── manifest.json
├── atl.manifest.json
├── com.nextdroider.rootchecker_1.0.0_all.ipk
└── rootchecker/
    └── icon.png
```

## Разработка и обновление каталога

При добавлении или обновлении приложения:

1. Добавьте IPK и иконку в репозиторий.
2. Подготовьте запись приложения с уникальным идентификатором и версией.
3. Обновите `manifest.json`, сохранив записи остальных приложений.
4. Проверьте, что ссылки на файлы доступны и соответствуют фактическим именам.
5. Для IPK указывайте актуальные SHA-256 и размер файла в байтах.

## Поддержка

Сообщайте об ошибках и предлагайте улучшения через [Issues](https://github.com/NEXTDROIDER/webos-repo/issues).

© NEXTDROIDER
