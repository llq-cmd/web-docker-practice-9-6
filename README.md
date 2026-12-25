# Практика 9.6 — Docker

Проект содержит приложение new_year_application с оптимизированным Dockerfile и workflow GitHub Actions для выполнения Задач 1, 2 и 4.

## Локальный запуск (если установлен Docker Desktop)
docker build -t new_year_app:latest ./new_year_application
docker run -d --name new_year_container -p 5050:5000 new_year_app:latest
curl http://127.0.0.1:5050/hello/user
curl http://127.0.0.1:5050/

## Задача 3 — Docker Hub и удалённый сервер
1. Собрать и запушить образ:
   docker login
   docker tag new_year_app:latest <DOCKERHUB_USER>/new_year_app:latest
   docker push <DOCKERHUB_USER>/new_year_app:latest
2. На удалённом сервере:
   docker pull <DOCKERHUB_USER>/new_year_app:latest
   docker run -d --restart=always -p 80:5000 --name new_year_app <DOCKERHUB_USER>/new_year_app:latest
3. Открыть в браузере http://<IP_сервера>/ и сделать скриншот с URL.
