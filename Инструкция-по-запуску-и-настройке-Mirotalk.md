
# **Инструкция по запуску и настройке Mirotalk.**
<br>

***


##  Установка через Докер.

<br>

### Установка Докера.

* Перейдите по ссылке (_https://docs.docker.com/compose/install/_).
* Следуя инструкциям на сайте установить Докер.

<br>

### Установка Mirotalk.

     Откройте терминал и последовательно ведите следующие команды:
 Копирование данных:
* `$ sudo cp app/src/config.template.js app/src/config.js` - Копирование app/src/config.template.js в app/src/config.js и при необходимости 
 его редактирование.
* `$ sudo cp docker-compose.template.yml docker-compose.yml` - Копирование файл docker-compose.template.yml в файл docker-compose.yml и при необходимости 
 его редактирование.

   
    Создание или перестройка служб:
* `$ sudo docker-compose build` - Создание контейнеров.
* `$ sudo docker-compose up` - Запуск контерйнеров.
* `$ sudo docker-compose down` - Остановка и удаление ресурсов.



<br>

### Запуск Mirotalk.

* Открыть (_https://localhost:3010_) в браузере

***

<br>
