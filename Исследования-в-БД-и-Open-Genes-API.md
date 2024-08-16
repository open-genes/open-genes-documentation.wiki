# Исследования

| Название (RU)                                                                                            | Название (EN)                                                                                    | Цветовая маркировка в UI | Поле в ответе api/gene/search            | эндпоинт API                                    | Таблица(ы) в БД                                  |
|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|--------------------------|------------------------------------------|-------------------------------------------------|--------------------------------------------------|
| Влияние изменения активности гена на продолжительность жизни                                      | Effect of gene activity change on a lifespan                                              | purple                   | increaseLifespan                         | api/research/lifespan-change                    | general_lifespan_experiment, lifespan_experiment |
| Возрастные изменения экспрессии гена или активности белка                                         | Age-related changes in the gene expression or protein activity                            | blue                     | ageRelatedChangesOfGene                  | api/research/age-related-changes                | age_related_change                               |
| Влияние изменения активности гена на возрастной процесс                                           | Effect of gene activity change on age-related process                                     | green                    | interventionToGeneImprovesVitalProcesses | api/research/gene-activity-change-impact        | gene_intervention_to_vital_process               |
| Участие продукта гена в регуляции генов, связанных со старением                                   | Gene product participation in the regulation of genes associated with aging               | yellow                   | proteinRegulatesOtherGenes               | api/research/gene-regulation                    | protein_to_gene                                  |
| Ассоциация гена с ускоренным старением у человека                                                 | Gene product participation in the regulation of genes associated with aging               | orange                   | geneAssociatedWithProgeriaSyndromes      | api/research/association-with-accelerated-aging | gene_to_progeria                                 |
| Геномные, транскриптомные и протеомные ассоциации с продолжительностью жизни/возрастным фенотипом | Genomic, transcriptomic, and proteomic associations with lifespan / age-related phenotype | pink                     | geneAssociatedWithLongevityEffects       | api/research/associations-with-lifespan         | gene_to_longevity_effect                         |
| Другие подтверждения ассоциации гена со старением                                                 | Other evidence for the gene's association with aging                                      | gray                     | additionalEvidences                      | api/research/other-evidence                     | gene_to_additional_evidence                      |

# Исследования влияния изменения активности гена на продолжительность жизни

> ℹ️ Другие названия, которыми пользуется команда: фиолетовая форма, исследования ПЖ, эксперименты ПЖ, lifespan experiment.

## В API

В API данные экспериментов этого типа отдаются в эндпоинте api/gene/search, в объекте `increaseLifespan`

Также существует отдельный эндпоинт api/research/lifespan-change.

## На фронтенде

Класс `AdditionalInterventionResolver` имеет метод `resolveAdditionalIntervention`, который проверяет ответ от API с
экспериментами этого типа и возвращает true или false в зависимости от того, есть ли дополнительное воздействие в
эксперименте.

## В базе данных

Эксперименты этого типа представлены двумя таблицами: `general_lifespan_experiment` и `lifespan_experiment`.

### Копирование экспериментов генов в гены-ортологи

> Копирование экспериментов генов в гены-ортологи еще не реализовано

# Алгоритм

1. Берём ген
2. Берём все связанные `lifespan_experiment`
3. Берём для них `general_lifespan_experiment`
4. Проверяем организм в `general_lifespan_experiment`, нужный ли
5. Если нужный - копируем `general_lifespan_experiment`
6. Для скопированного `general_lifespan_experiment` копируем все `lifespan_experiment`, если это `lifespan_experiment`
   для искомого гена — меняем в копии `gene_id` на нужный, как по задаче

## Особенности

### Структура в БД

Это единственное исследование, которое состоит из двух таблиц — `general_lifespan_experiment` и `lifespan_experiment`.

### Заполнение исследований в CMS для биологов

Фиолетовая форма особенная, ее можно сохранить и пустую, она образуется в БД сразу, чтобы можно было прикреплять к
записям в `general_lifespan_experiment` обычные lifespan experiments.
