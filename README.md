# Big Data Lab 7: Spark Data Mart on Scala

Лабораторная работа 7 строит контур `модель -> витрина -> источник данных`.
Источник данных остается в MySQL, витрина реализована на Scala + Spark, модель
KMeans использует только подготовленную витрину и больше не содержит этап
предобработки.

## Состав проекта

- `src/main/scala/DataMartApp.scala` - витрина данных на Scala/Spark.
- `src/main/scala/SparkConfig.scala` - конфигурация Spark для витрины данных.
- `config/spark-defaults.conf` - единый внешний конфиг Spark для Scala и Python.
- `config/openfoodfacts-schema.conf` - единый внешний конфиг колонок, маппинга и диапазонов данных.
- `app/load_openfoodfacts_to_mysql.py` - загрузка исходного OpenFoodFacts в MySQL.
- `app/kmeans_datamart.py` - модель KMeans, читающая только витринную таблицу.
- `scripts/` - короткие entrypoint-скрипты для контейнерных сервисов.
- `data/mysql_init/001_schema.sql` - схема MySQL для источника, витрины и итогов модели.
- `docker-compose.yml` - полный контур `mysql -> loader -> datamart -> model`.
- `build_distribution.sh` - сборка fat-jar и zip-дистрибутива.
- `report.md` - отчет по лабораторной.

## Архитектура

1. `mysql-loader` загружает исходный датасет в `product_nutrition`.
2. Scala-витрина читает `product_nutrition`, очищает и валидирует данные, затем
   материализует `dm_product_nutrition`.
3. Python-модель читает только `dm_product_nutrition`, обучает KMeans и пишет
   результат в `dm_kmeans_clusters`.

Таким образом, исходная таблица скрыта за витриной, а сервис модели больше не
содержит логику очистки данных.

Spark-настройки вынесены в общий файл `config/spark-defaults.conf`, который
используют и Scala-витрина, и Python-джобы.
Описание признаков и правил предобработки вынесено в `config/openfoodfacts-schema.conf`.

## Таблицы MySQL

- `product_nutrition` - исходные данные из CSV.
- `dm_product_nutrition` - очищенная витрина единого формата.
- `dm_refresh_log` - журнал обновления витрины.
- `dm_kmeans_clusters` - результаты модели.

Формат витрины:

```text
product_code, product_name, brands,
energy_kcal_100g, fat_100g, carbohydrates_100g,
sugars_100g, proteins_100g, salt_100g,
source_table, refreshed_at
```

## Запуск через Docker

```bash
docker compose build
docker compose run --rm model
```

Команда последовательно поднимет MySQL, загрузит исходник, пересоберет витрину
и выполнит обучение модели.

Проверить наполнение витрины:

```bash
docker compose exec mysql mysql -ulab7 -plab7 big_data_lab7 \
  -e "SELECT COUNT(*) AS mart_rows FROM dm_product_nutrition;"
```

Проверить журнал обновления витрины:

```bash
docker compose exec mysql mysql -ulab7 -plab7 big_data_lab7 \
  -e "SELECT run_id, rows_in_source, rows_in_mart, dropped_rows FROM dm_refresh_log ORDER BY created_at DESC LIMIT 5;"
```

Проверить результаты модели:

```bash
docker compose exec mysql mysql -ulab7 -plab7 big_data_lab7 \
  -e "SELECT run_id, cluster_id, cluster_count, silhouette FROM dm_kmeans_clusters ORDER BY created_at DESC, cluster_id LIMIT 10;"
```

## Локальная сборка Scala-витрины

На macOS с Homebrew стоит запускать `sbt` на Java 17:

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export PATH="$JAVA_HOME/bin:$PATH"
```

```bash
./build_distribution.sh
```

Для локальной сборки нужен установленный `sbt`. Скрипт соберет fat-jar и создаст архив:

```text
dist/big_data_lab7_datamart.zip
```

## Локальный запуск без Docker

Нужны Java 17+, MySQL 8+, Spark 3.4+ и доступ к JDBC-драйверу MySQL.

1. Загрузить исходную таблицу:

```bash
/opt/spark/bin/spark-submit \
  --jars /path/to/mysql-connector-j.jar \
  app/load_openfoodfacts_to_mysql.py \
  --mysql-url "jdbc:mysql://localhost:3306/big_data_lab7?allowPublicKeyRetrieval=true&useSSL=false" \
  --mysql-user lab7 \
  --mysql-password lab7
```

2. Построить витрину:

```bash
/opt/spark/bin/spark-submit \
  --jars /path/to/mysql-connector-j.jar \
  --class DataMartApp \
  target/scala-2.12/big-data-lab7-datamart.jar \
  --mysql-url "jdbc:mysql://localhost:3306/big_data_lab7?allowPublicKeyRetrieval=true&useSSL=false" \
  --mysql-user lab7 \
  --mysql-password lab7
```

3. Обучить модель:

```bash
/opt/spark/bin/spark-submit \
  --jars /path/to/mysql-connector-j.jar \
  app/kmeans_datamart.py \
  --mysql-url "jdbc:mysql://localhost:3306/big_data_lab7?allowPublicKeyRetrieval=true&useSSL=false" \
  --mysql-user lab7 \
  --mysql-password lab7
```
