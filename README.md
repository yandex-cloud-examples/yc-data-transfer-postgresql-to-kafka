# Поставка данных из Yandex Managed Service for PostgreSQL в Yandex Managed Service for Apache Kafka® с помощью Yandex Data Transfer

Вы можете отслеживать изменения данных в кластере-источнике Managed Service for PostgreSQL и отправлять их в кластер-приемник Managed Service for Apache Kafka® с помощью технологии Change Data Capture (CDC).

Подготовка инфраструктуры для Managed Service for PostgreSQL, Managed Service for Apache Kafka® и Data Transfer описана в [практическом руководстве](https://yandex.cloud/ru/docs/data-transfer/tutorials/cdc-mpg). Необходимый для настройки конфигурационный файл Terraform [cdc-mpg-mkf.tf](https://github.com/yandex-cloud-examples/yc-data-transfer-postgresql-to-kafka/blob/main/cdc-mpg-mkf.tf) находится в этом репозитории.