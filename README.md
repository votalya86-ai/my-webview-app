# Android APK — Опросник «Проявления буллинга у студентов»

Готовый Android WebView-проект с вшитым `index.html` и нативным сохранением результатов в PDF через Android PrintManager.

## Способ 1 — Собрать APK бесплатно через GitHub (без установки Android Studio)
1. Создайте новый репозиторий на GitHub и загрузите туда все файлы из этого архива (включая скрытую папку `.github`).
2. Перейдите во вкладку **Actions** → выберите **Build Android APK** → нажмите **Run workflow** (или сборка запустится автоматически после push).
3. Через ~2 минуты в разделе **Artifacts** скачайте готовый `Oprosnik-APK` (`app-debug.apk`) и отправьте на телефон.

## Способ 2 — Через Android Studio
1. Откройте эту папку в Android Studio.
2. В меню выберите **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. Готовый файл появится в `app/build/outputs/apk/debug/app-debug.apk`.
