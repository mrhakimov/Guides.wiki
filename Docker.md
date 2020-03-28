### 1. Docker run command

```
docker run nginx
```

Если нет image-а на локальном сервере, он скачается из dockerhub-а. Но скачивается это все только один раз и при последующих вызовах будет переиспользован тот же image.

```
docker run --name webapp nginx:1.14-alpine
```

Выше пример того, как можно задать имя контейнеру.

### 2. Docker ps command

```
docker ps
```

Показывает все запущенные контейнеры и некоторую информацию по ним (имя, команду запуска, время создания, статус).

Docker присваивает каждому запущенному контейнеру имя и id.

```
docker ps -a
```

Список всех контейнеров - остановленных ранее или запущенных.

### 3. Docker stop command

Чтобы остановить запущенный контейнер, надо использовать команду ps, чтобы узнать имя контейнера и остановить следующей командой:
```
docker stop container_name_generated_by_docker
```

Теперь можно по команде docker ps -a увидеть, что поменялся статус для этого контейнера.

### 4. Docker rm command

Чтобы удалить permanently какой-нибудь контейнер, используйте команду:
```
docker rm container_name_generated_by_docker
```

Теперь если посмотреть на результат команды docker ps -a, то такого контейнера там не будет.

### 5. Docker images command

Но что, если мы хотим удалить скачанный image?
Для начала давайте посмотрим какие вообще image-ы у нас скачаны. Для этого используем команду:
```
docker images
```

Чтобы удалить image, надо остановить и удалить все контейнеры этого image и воспользоваться командой:
```
docker rmi image_name - for example, nginx
```

### 6. Docker pull command

Если мы не хотим запустить image, но просто скачать, то надо использовать команду:
```
docker pull image_name
```

Если запустить, например, контейнер на image ubuntu, то он запустится, но сразу же остановится, потому каждый контейнер остается запущенным до того времени, пока в нем есть запущенные процессы.
Когда мы запускаем контейнер ubuntu, в нем по умолчанию нет запущенных процессов, поэтому он сразу останавливается.

С командой docker run мы можем передать процесс, например:
```
docker run ubuntu sleep 5
```

Когда контейнер запустится, он запустит процесс sleep 5, и когда этот процесс завершится, контейнер остановится.

Тут мы передаем какой-то процесс еще не запущенному контейнеру, а что, если мы хотим запустить какой-то процесс в уже запущенном контейнере? Для этого надо использовать команду:
```
docker exec container_name_generated_by_docker process - for example, cat /etc/hosts
```

Когда мы запускаем контейнер командой docker run image_name, он как бы захватывает консоль и выводит там логи, и мы не можем выполнять другие команды - это так называемый attached mode.
Можно запускать контейнеры в detached mode, то есть in the background. Для этого пропишем аргумент -d:
```
docker run -d image_name
```

Чтобы вернуться обратно к attached mode, надо прописать команду `docker attach container_name_generated_by_docker` or `docker attach few_first_characters_of_container_id`

Что делать, если мы хотим скачать не последнюю версию того или иного image-а, что делается по умолчанию, а какую-то другую?

Для этого в Docker есть tag-и, которые позволяют управлять версией image-а. По умолчанию этот tag равен latest. Все tag-и для image-ов можно увидеть на dockerhub.

Предположим, у нас есть следующее приложение:

```
./app.sh
Welcome! Please enter your name: Muhammadjon

Hello and welcome Muhammadjon!
```

Если мы запустим контейнер с нашим приложением, то оно выведет:

```
Hello and welcome !
```

Почему так происходит? Потому что терминал захвачен docker-ом. Чтобы дать нашему контейнеру возможность ввода, надо добавить флаг -i:

```
docker run -i myapp

Muhammadjon

Hello and welcome Muhammadjon!
```

Но есть еще одна проблема - не отображается prompt (Welcome! Please enter your name: ). Для того, чтобы и это работало, надо добавить флаг -t. Таким образом следующая команда решит наши проблемы:

```
docker run -it myapp
```

Есть docker host, в котором условно хранятся все контейнеры. У него есть IP-адрес. Так же IP-адрес задается каждому контейнеру. Как сделать так, чтобы пользователи извне могли получить доступ к моему приложению? Для этого надо связать какой-нибудь порт docker host-а с портом контейнера.

Например,

```
docker run -p 80:5000 myapp
```

Теперь по порту 80 docker host-а мы будем стучаться на самом деле к порту 5000 нашего контейнера. Ну и понятно, что можно связать один порт docker host-а не более, чем с одним портом контейнера.

### RUN - Volume mapping

Все данные, которые будут созданы во время жизни контейнера (они хранятся в /var/lib/myapp) будут удалены permanently после остановки и удаления контейнера. Но а что, если мы хотим сохранить эти данные (permanent data хранится в /opt/datadir)? Можно записать эти данные непосредственно в docker host. Для этого надо использовать следующую команду:

```
docker run -v /opt/datadir:/var/lib/myapp myapp
```

Чтобы получить более подробную информацию о контейнере можно использовать команду

```
docker inspect container_name_generated_by_docker
```

Команда inspect вернет данные в формате JSON.

Чтобы посмотреть на логи контейнера можно использовать команду

```
docker logs container_name_generated_by_docker
```

Есть приложение, в котором мы хотим сделать поддержку различных цветов фона => мы можем каждый раз менять код и пересобирать все, а можем в качестве цвета фона указать environmental variable, например, в Python:

```
color = os.environ.get('APP_COLOR')
```

Теперь мы можем создать несколько контейнеров с нашим приложением, но с различными фонами:

```
docker run -e APP_COLOR=blue myapp
docker run -e APP_COLOR=pink myapp
docker run -e APP_COLOR=green myapp
```

Чтобы понять, какие вообще environmental variables у нас есть, можно посмотреть на секцию Config->Env следующей команды:

```
docker inspect myapp
```

An example of Dockerfile:

```
FROM Ubuntu

RUN apt-get update
RUN apt-get install python

RUN pip install flask
RUN pip install flask-mysql

COPY . /opt/source-code

ENTRYPOINT FLASK_APP=/opt/source-code/app.py flask run
```


Dockerfile состоит из команд вида INSTRUCTION ARGUMENTS. Конкретно в нашем примере FROM, RUN, COPY, ENTRYPOINT - это инструкции, а все, что идет после них - аргументы.

**Еще одно важное замечание:** каждый image должен быть based на другом image.

```
docker build Dockerfile -t username_at_dockerhub/myapp

docker push username_at_dockerhub/myapp
```

Чтобы посмотреть информацию о размере скачанных данных можно воспользоваться командой:

```
docker history username_at_dockerhub/myapp
```

Docker устроен так, что он строит контейнеры layer by layer, и если на каком-то из layer-ов произошла ошибка или появились новые layer-ы, то Docker начнет build с того layer-а, так как все предыдущие будут сохранены на кэше.

Команду build можно запустить непосредственно из самой директории проекта. Для этого достаточно перейти в директорию проект (myapp) и использовать следующую команду:

```
docker build .
```

### CMD and ENTRYPOINT

Как мы уже знаем, когда мы запускаем контейнер ubuntu, например, он запускается и сразу же останавливается, потому что нет исполняющихся процессов, а каждый контейнер alive пока есть исполняющиеся процессы. Но кто определяет какой процесс запускать при запуске контейнера?

Если посмотреть на Dockerfile популярных docker-контейнеров, то можно заметить команду CMD. Например, для контейнера nginx - это команда CMD ["nginx"], а для контейнера mysql - это команда CMD ["mysqld"].

Если посмотреть на Dockerfile ubuntu, то можно заметить, что для него - это команда CMD ["bash"]. Но проблема в том, что bash пытается найти/достучаться до консоли и если он ее не находит, завершается. Так и происходило каждый раз, когда мы запускали контейнер ubuntu.

Один способов избавиться от этой проблемы - это override процесс по умолчанию. Так, собственно, мы и делали когда запускали команду:

```
docker run ubuntu sleep 5
```

Таким образом, контейнер запускается, запускает sleep 5, то есть ждет 5 секунд и завершается.

Но что если мы хотим, чтобы sleep 5 запускался каждый раз, когда мы запускаем контейнер? Понятно, что каждый раз писать sleep 5 в конце не очень удобно. Можно создать свой image! Давайте создадим image ubuntu-sleeper и определим его Dockerfile:

```
FROM ubuntu

CMD sleep 5
```

Теперь давайте сбилдим image:

```
docker build -t ubuntu-sleeper .
```

И запустим контейнер:

```
docker run ubuntu-sleeper
```

Теперь каждый раз, когда мы запускаем контейнер на нашем image будет запускаться процесс sleep 5.
Но что, если мы захотим поменять количество секунд. Нам придется воспользоваться следующей командой:

```
docker run ubuntu-sleeper sleep 10
```

Но, согласитесь, это не очень красиво выглядит. Нам бы хотелось чего-нибудь такого:

```
docker run ubuntu-sleeper 10
```

Именно это мы сейчас и сделаем. Для этого нам понадобится инструкция ENTRYPOINT:

```
FROM ubuntu

ENTRYPOINT ["sleep"]
```

Такой Dockerfile будет подставлять команду sleep до введеных аргументов. Таким образом, если мы запустим следующую команду:

```
docker run ubuntu-sleeper 10
```

То на самом деле это будет означать, что выполнится команда:

```
docker run ubuntu-sleeper sleep 10
```

так как ENTRYPOINT подставит команду sleep.

Но что будет, если мы запустим команду без аргумента?

```
docker run ubuntu-sleeper
> sleep: missing operand
Try 'sleep --help' for more information.
```

Да, произошла ошибка. Но ее можно легко исправить. Как мы уже говорили ранее, аргументы, введенные после основной команды запуска override команду CMD. Давайте используем это!

```
FROM ubuntu

ENTRYPOINT ["sleep"]

CMD ["5"]
```

Теперь если запустить команду

```
docker run ubuntu-sleeper
```

то на самом деле выполнится следующая команда:

```
docker run ubuntu-sleeper sleep 5
```

Сначала подставится ENTRYPOINT, потом CMD. **Но важно запомнить**, что в таком случае надо записывать команды только в JSON-ary формате.

Если мы запустим команду с параметром 10,

```
docker run ubuntu-sleeper 10
```

То сначала сгенерируется команда

```
docker run ubuntu-sleeper 5
```

в которую вместо 5 подставится 10 (override of CMD):

```
docker run ubuntu-sleeper 10
```

Это то, что нам нужно!

**Еще одно важное замечание**: если нам нужно override ENTRYPOINT, то можно сделать примерно вот так:

```
docker run --entrypoint sleep2.0 ubuntu-sleeper 10
```

### Docker networking

Когда мы устанавливаем docker, он создает 3 network-а автоматически: Bridge, none, host. Bridge - это network по умолчанию, к которому прикрепляется контейнер.

Чтобы явно указать к какому network-у прикрепляться, надо явно указать:

```
docker run ubuntu --network=none
docker run ubuntu --network=host
```

Каждый контейнер, созданный в Bridge, получает свой IP-адрес (обычно начинающийся с 172.17). Чтобы получить доступ к контейнеру, надо замапить его с каким-то из портов dockerhost-а.

Каждый контейнер, созданный в host, получает непосредственно порт dockerhost-а и нет необходимости в маппинге. Но теперь, мы не сможем запускать несколько контейнеров на одном и том же порте.

Контейнеры, созданные в none не привязаны ни к чему, они не имеют доступа к внешним контейнерам и т.п.. Они изолированы.

Если мы хотим создать свой network, надо воспользоваться следующей командой:

```
docker network create --driver bridge --subnet 182.18.0.0/16 custom-isolated-network
```

Тут можно так же указать --gateway.

Чтобы вывести список всех network-ов, воспользуйтесь командой:

```
docker network ls
```

Чтобы понять, к какому network-у прикреплен тот или иной контейнер, надо воспользоваться следующей командой:

```
docker inspect container_name_generated_by_docker
```

перейти в "Networks". Там будет информация о типе network-а, а так же IP и Mac-адреса.

Что делать, если мы хотим сконнектиться с другим контейнером?

1. Сконнектиться по IP-адресу. Но это не самый лучший вариант, так как он не переносим на различные сервера (допустим, в нашем локальном сервере docker дал какой-то конкретный IP-адрес, но это не значит, что на другом сервере у него будет такой же IP-адрес).

2. Сконнектиться по имени контейнера. У докера есть свой DNS-сервер, который мапит имена контейнеров с их IP-адресами.

### Docker storage

Когда мы устанавливаем docker он создает директорию docker в /var/lib -> /var/lib/docker

Давайте еще раз вспомним про layered architecture (о том, что docker строит все layer by layer).

Когда мы билдим image, docker создает read-only оболочку, так называемую image layer и переиспользует ее при запуске контейнеров на этом image-е.

Когда запускается новый контейнер для какого-то image-а, то создается новый read-write layer, так называемый contaier layer, в котором хранятся логи, какие-то сгенерированные docker-ом данные или файлы, измененные пользователем на этом контейнере. Этот layer уничтожается, как только останавливается соответствующий контейнер.

Когда мы создаем новый файл, он сохраняется в container layer, поэтому удаляется как только останавливается контейнер. Как мы сказали, image layer является read-only. Значит ли это то, что мы не можем редактировать файлы в нем? Нет, мы все так же можем редактировать наши файлы, но в таком случае создается копия редактируемого файла, которая помещается в container layer - этот способ называется copy-on-write. Таким образом, при изменении кода будут использованы данные из container layer-а. Почему так сделано? Потому что может быть сотни контейнеров, которые запущены на одном и том же image layer, что означает, что модификация кода для одного контейнера привела бы к модификации кода во всех, что не является тем, чего мы хотим. Но, как и раньше, container layer удалится после остановки контейнера. А что, если мы хотим сохранить эти данные?

Для этого можно создать новый volume в /var/lib/docker/volumes и сделать bind, чтобы все данные записывались в него.

```
docker run -v data_volume:/var/lib/mysql mysql
```

Таким образом, все данные будут записаны в /var/lib/data_volume и не потеряются при завершении контейнера. Но а что, если мы не создавали новый volume, но все же вызвали команду выше? Docker сам создаст необходимую директорию. Весь этот процесс называется volume mounting.

Так же данные можно записывать не только в volumes. Можно записать их в любую другую директорию, но для этого нужно прописать полный путь к директории. Например:

```
docker run -v /data/mysql:/var/lib/mysql mysql
```

В этом случае все данные сохранятся в /data/mysql. Этот процесс называется bind mounting.

Но -v немного устарел, поэтому желательно использовать --mount:

```
docker run --mount type=bind,source=/data/mysql,target=/var/lib/mysql mysql
```

За все эти операции ответсвенен Storage driver, который выбирается исходя из операционной системы.

### Docker compose command

```
docker run myapp
docker run mongodb
docker run redis:alpine
docker run ansible
```

Пример того же, только в виде docker-compose.yml:

```yml
services:
    web:
        image: "myapp"
    database:
        image: "mongodb"
    messaging:
        image: "redis:alpine"
    orchestration:
        image: "ansible"

docker-compose up
```

Предположим, что у нас есть приложение, которое состоит из 5 компонент:
voting_app, in-memory DB, worker, db, result-app

А также предположим, что image-ы для этих компонент у нас есть и скачаны. Рассмотрим последовательность команд, которые мы сделали бы:

```
docker run -d --name=redis redis
docker run -d --name=db postgres:9.4
docker run -d --name=vote -p 5000:80 voting-app
docker run -d --name=result -p 5001:80
docker run -d --name=worker worker
```

Это все хорошо, но есть одно "но". Это не работает. Почему? Потому что мы никак не указали какой именно redis-контейнер должен использовать vote, например.

Для того, чтобы разрешить эту проблему используем links:

```
docker run -d --name=redis redis
docker run -d --name=db --link db:db postgres:9.4
docker run -d --name=vote -p 5000:80 --link redis:redis voting-app
                                            ^     ^-- host name
                                            |-- container name
docker run -d --name=result -p 5001:80
docker run -d --name=worker --link db:db --link redis:redis worker
```

Так же стоит учитывать, что использование --link в последней команде deprecated, и может быть вырублено в последующих версиях docker-а.

По таким командам очень удобно построить docker-compose.yml:

```yml
redis:
    image: redis
db:
    image: postgres:9.4
vote:
    image: voting-app
    ports:
        - 5000:80
    links:
        - redis
result:
    image: result-app
    ports:
        - 5001:80
    links:
        - db
worker:
    image: worker
    links:
        - redis
        - db
```

Так как не все контейнеры будут сбилжены, то можно вместо image: name указать build: source_code_path.

На данный момент есть 3 версии docker-compose-а.

**Первая версия:**

```yml
redis:
    image: redis
db:
    image: postgres:9.4
vote:
    image: voting-app
    ports:
        - 5000:80
    links:
        - redis
```

В первой версии есть ряд ограничений, например, нельзя явно указать network для контейнера (по умолчанию будет выбран bridge). Так же нельзя указать порядок запуска контейнеров.

**Вторая версия:**

```yml
version: '2'
services:
    redis:
        image: redis
    db:
        image: postgres:9.4
    vote:
        image: voting-app
        ports:
            - 5000:80
        depends_on:
            - redis
```

Во второй версии создается один новый network типа bridge и все контейнеры прикрепляются к нему и способны communicate друг с другом через их service name-ы. Поэтому links не нужны во второй версии. Так же появилась инструкция depends_on, которая позволяет установить startup order, то есть порядок запуска контейнеров.

Так же во второй версии есть поддержка нескольких network-ов.

```yml
version: '2'
services:
    redis:
        image: redis

        networks:
            - back-end
    db:
        image: postgres:9.4

        networks:
            - back-end
    vote:
        image: voting-app
        ports:
            - 5000:80
        depends_on:
            - redis

        networks:
            - front-end
            - back-end

networks:
    front-end
    back-end
```

**Третья версия:**

```yml
version: '3'
services:
    redis:
        image: redis
    db:
        image: postgres:9.4
    vote:
        image: voting-app
        ports:
            - 5000:80
```
