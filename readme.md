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

Подключение к контейнеру через `docker attach` и его остановка после выхода.

<img width="1257" height="957" alt="image" src="https://github.com/user-attachments/assets/066a5981-e1c7-4806-a37c-31e4509c3ade" />


Повторный запуск контейнера, установка `Nano` и изменение порта nginx с 80 на 81. После `nginx -s reload` порт 80 недоступен, а порт 81 возвращает HTML-страницу.

<img width="1529" height="923" alt="image" src="https://github.com/user-attachments/assets/7f912324-dca4-4026-a3dd-c02141fa4359" />


Доступ через порт 8080 нарушился: Docker продолжал направлять запросы на порт 80 контейнера. Через `socat` настроено перенаправление 80 -> 81, после чего страница стала доступна. Затем работающий контейнер удалён командой `docker rm -f custom-nginx-t2`.

<img width="852" height="912" alt="image" src="https://github.com/user-attachments/assets/68ed3aa5-01f5-4ba0-89b9-19be99adf4de" />


## Задача 4

К контейнерам CentOS и Debian подключена одна папка хоста в `/data`. Из CentOS создан файл `from-centos.txt`, а на хосте — `from-host.txt`. В контейнере Debian выведены список и содержимое обоих файлов, что подтверждает доступ к общей папке.

<img width="792" height="619" alt="image" src="https://github.com/user-attachments/assets/0fbe4621-eb56-4fbe-920e-57b2761ddd72" />


## Задача 5

Созданы файлы `compose.yaml` и `docker-compose.yaml`. При первом запуске Compose выбрал приоритетный `compose.yaml`, поэтому запустился только Portainer. После добавления `include` запустился также Registry. Образ custom-nginx:latest загружен в локальный Registry.

<img width="1893" height="885" alt="image" src="https://github.com/user-attachments/assets/30c47e4a-2187-4d69-b440-a6c8d8502dec" />

В Portainer создан администратор и развёрнут стек nginx-lab.

<img width="1167" height="412" alt="image" src="https://github.com/user-attachments/assets/910b3937-3830-434c-bfc7-b206afaffe44" />

<img width="807" height="136" alt="image" src="https://github.com/user-attachments/assets/2fe69b9f-2de2-4818-ae03-05663b7b6afb" />

<img width="626" height="844" alt="image" src="https://github.com/user-attachments/assets/cbfda5db-aec2-40ea-8d33-e269e3f1ffab" />

После удаления compose.yaml появилось предупреждение о контейнере Portainer, отсутствующем в текущей конфигурации. Для его удаления используется `docker compose up -d --remove-orphans`, а для завершения работы проекта одной командой - `docker compose down`.

<img width="1456" height="284" alt="image" src="https://github.com/user-attachments/assets/ae20f0cc-75dc-456c-81b8-700b65eaa032" />

