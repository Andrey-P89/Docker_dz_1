# Docker образ с nginx (кастомная стартовая страница)

## Сборка
```bash
docker image build . --tag=nginx_http:0.1   
```

## Запуск
```bash
docker run -d -p 8080:80 --name nginx_dz_1 nginx_http:0.1
```

## Проверка
Открыть в браузере http://localhost:8080

## Остановка и удаление
```bash
docker stop nginx_dz_1

docker rm nginx_dz_1
```