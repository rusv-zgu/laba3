# Лабораторная работа №3 - Контейнеризация

## Задача 1
Работа выполнена в Ubuntu WSL с использованием Docker Desktop.

На основе образа `nginx:1.21.1` создан собственный образ.
Стандартная страница `/usr/share/nginx/html/index.html` заменена
на страницу с текстом из задания.

Образ опубликован с тегом 1.0.0: [`rusvur/custom-nginx`](https://hub.docker.com/repository/docker/rusvur/custom-nginx/general)

## Задача 2
Контейнер запущен из образа `rusvur/custom-nginx:1.0.0` в фоновом режиме. Порт 80 контейнера опубликован на адресе `127.0.0.1:8080`.

Контейнер переименован в `custom-nginx-t2` без удаления. Идентификатор до и после переименования остался прежним: `71370fdc7d4e`.

Выполнена составная команда проверки из задания. Команда `ss` подтвердила прослушивание порта `127.0.0.1:8080`. Запрос `curl http://127.0.0.1:8080` вернул созданную в первой задаче HTML-страницу.

<img width="1919" height="588" alt="image" src="https://github.com/user-attachments/assets/bf6fe78e-7a0e-4ee5-8e82-68e8a0c54fcd" />

## Задача 3

Подключение к контейнеру через `docker attach` и остановка сочетанием `Ctrl+C`.

<img width="1257" height="957" alt="image" src="https://github.com/user-attachments/assets/066a5981-e1c7-4806-a37c-31e4509c3ade" />

Повторный запуск контейнера, установка `Nano` и изменение порта nginx с 80 на 81. После `nginx -s reload` порт 80 недоступен, а порт 81 возвращает HTML-страницу.

<img width="1529" height="923" alt="image" src="https://github.com/user-attachments/assets/7f912324-dca4-4026-a3dd-c02141fa4359" />

Доступ через порт 8080 нарушился: Docker продолжал направлять запросы на порт 80 контейнера. Через `socat` настроено перенаправление 80 -> 81, после чего страница стала доступна. Затем работающий контейнер удалён командой `docker rm -f custom-nginx-t2`.

<img width="852" height="912" alt="image" src="https://github.com/user-attachments/assets/68ed3aa5-01f5-4ba0-89b9-19be99adf4de" />



## Задача 4

## Задача 5
