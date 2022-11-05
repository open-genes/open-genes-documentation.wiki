# Задачи в Cron

Crontab есть и под рутом, и под www-data. Под рутом запускаются команды питоновского приложения, так как там под рутом стоит Docker.

root@droplet:

```bash
crontab -l
```

root@droplet:

```bash
su www-data
```

`crontab -l` — просмотреть задачи

`crontab -e` — редактировать задачи

Скрипты на Python, которые запускаются в кроне, прописаны не в конфиге крона напрямую, а включены в этот файл **/root/open-genes-ops/bin/run_python_in_cron.sh. Сам этот файл уже указан в задаче Cron.**
