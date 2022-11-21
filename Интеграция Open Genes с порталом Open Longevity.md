## Описание

> [Актуальная документация API в Swagger](https://open-genes.com/api/docs)

Интеграция: доработка Open Genes API со стороны Open Genes и API 80 level со стороны команда 80 level, разрабатывавшей [портал Open Longevity](https://openlongevity.com/).

## Техническая документация

**open-genes-api-endpoints.http** — файл для http клиента с документацией API

![](images/http-plugin-screenshot.png)

[Плагин для VSCode](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)

[Плагин для IDEA](https://plugins.jetbrains.com/plugin/13121-http-client)

**http-client.env.json** — мок environment variables, отсюда данные подставляются в **open-genes-api-endpoints.http**

Остальные файлы — это примеры ответов.

## API Open Genes 

- [open-genes-api-disease-mock.json](docs/open-genes-api-disease-mock.json)
- [open-genes-api-endpoints.http](docs/open-genes-api-endpoints.http)
- [open-genes-api-gene-mock.json](docs/open-genes-api-gene-mock.json)
- [open-genes-api-gene-stat3-mock.json](docs/open-genes-api-gene-stat3-mock.json)

## API 80 level

- [80level-all-articles.mock.json](docs/80level-all-articles.mock.json) 
- [80level-api.http](docs/80level-api.http)
- [http-client.env.json](docs/http-client.env.json)
