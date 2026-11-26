# Gamer Launcher — сборка подписанного APK через GitHub

1. Создай на github.com новый приватный репозиторий и загрузи в него ВСЕ файлы из этого архива
   (папка .github должна попасть в репозиторий).
2. Репозиторий → Settings → Secrets and variables → Actions → New repository secret:
   - KEYSTORE_BASE64   = содержимое файла keystore_base64.txt (лежит отдельно от проекта)
   - KEYSTORE_PASSWORD = пароль от GamerPRO_key.p12
3. Вкладка Actions → Build signed APK → Run workflow.
4. Через 3–5 минут внизу страницы запуска, в Artifacts, появится Gamer_Launcher_signed. Внутри подписанный APK.
Ключ в репозиторий не загружай.
