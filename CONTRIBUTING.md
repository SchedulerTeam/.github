<p align="center"><strong>Русский</strong> · <a lang="en" href="CONTRIBUTING.en.md">English</a></p>

# Участие в разработке

Прежде чем начать, прочитайте [лицензию Scheduler](https://github.com/SchedulerTeam/Scheduler/blob/master/LICENSE) и [правила общения](https://github.com/SchedulerTeam/.github/blob/main/CODE_OF_CONDUCT.md). Сборка и запуск копии Scheduler разрешены для исследования ошибок и подготовки изменений в официальный проект. Самостоятельная эксплуатация запрещена.

## С чего начать

1. Проверьте [открытые задачи](https://github.com/SchedulerTeam/Scheduler/issues). Для новой функции, вуза или несовместимого изменения API сначала [создайте задачу](https://github.com/SchedulerTeam/Scheduler/issues/new/choose). Небольшое исправление можно сразу предложить в pull request.
2. Создайте ветку от актуальной основной ветки. У [Scheduler](https://github.com/SchedulerTeam/Scheduler) это `master`, у [профиля организации](https://github.com/SchedulerTeam/.github) — `main`.
3. Используйте синтетические данные. Не добавляйте в Git файлы окружения, секреты, архивы, веса модели, журналы и пользовательские сообщения.
4. Ограничьте pull request одной задачей. Опишите наблюдаемое изменение и проверки. Для интерфейса приложите скриншоты на телефоне и компьютере, для миграции опишите обновление существующей базы и откат приложения.

## Что проверить в Scheduler

- **Бот и API.** Добавьте тест, который воспроизводит исходную ошибку. Проверьте затронутые роли и сценарии. [Команды сборки и проверок](https://github.com/SchedulerTeam/Scheduler/blob/master/docs/guide.md#проверка).
- **Веб-интерфейсы.** Стили компонента держите в соседнем `.module.css`. Проверьте обе темы, узкий экран, клавиатуру и режим уменьшенного движения в локальном демо.
- **База данных.** Добавляйте следующую миграцию. Сохраните контрольные суммы применённых файлов, проверьте чистую установку, обновление и права процессов.
- **Интеграции.** [Управляемый парсер](https://github.com/SchedulerTeam/Scheduler/blob/master/docs/managed-parsers.md) реализует `parser/v1` без зависимости от `internal`. Добавьте тесты с локальными примерами ответов. Для изменения [внешнего API](https://github.com/SchedulerTeam/Scheduler/blob/master/docs/connector-api.md) синхронизируйте SDK Go и Python, JSON Schema, OpenAPI и сведения о совместимости.
- **Профиль организации.** Проверьте ссылки, обе обложки и форму создания задачи в основном проекте.

Для ошибок в расписании используйте [поддержку](https://github.com/SchedulerTeam/.github/blob/main/SUPPORT.md). Об уязвимостях сообщайте [приватно](https://github.com/SchedulerTeam/.github/blob/main/SECURITY.md).
