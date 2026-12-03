# Callibri Brief — Firefox updates

Публичный хаб подписанных Firefox-сборок. Основной проект остаётся закрытым. Chrome распространяется отдельно и обновляется вручную.

Первая подписанная сборка появится после подключения Mozilla signing в закрытом GitHub Actions workflow. Если раздел Releases пуст, первая подписанная сборка ещё не опубликована.

После появления первой сборки скачайте XPI в разделе [Releases](https://github.com/wint3rcreep/callibri-brief-updates/releases), установите через about:addons → шестерёнка → «Установить дополнение из файла». Следующие подписанные версии Firefox сможет получать автоматически.

Манифест: https://raw.githubusercontent.com/wint3rcreep/callibri-brief-updates/main/updates.json

Хаб публикует только подписанные XPI и сведения об обновлении (версия, адрес, SHA-256). Пользовательские настройки, cookie, пароли и токены сюда не загружаются. Код внутри XPI доступен для скачивания.
