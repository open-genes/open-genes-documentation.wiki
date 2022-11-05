# Легаси API и новый API, редирект

Есть два проекта API — старый и новый. Разработка API начиналась с [этого проекта](https://github.com/open-genes/open-genes-api). Часть эндпоинтов перенесены в [текущий API](https://github.com/open-genes/open-genes-backend), но не все.

Редирект для PHP API сделан на уровне конфига nginx, в /etc/nginx/sites-available/*.

Если Python API возвращает 404, тогда тогда запрос передается в PHP API.
