**Почему Java?**
* Java -- один из самых популярных (TIOBE, на основе поиска в ~10 поисковиках)
* Много работы, востребованность
* Готовые библиотеки
* Литература

**Некоторые команды:**
* `echo $PATH` -- переменные среды на Ubuntu
* `javap -v filename` -- вывод байткода в удобном формате
* `java -classpath classes_dir HelloWorld` -- если классы программы находятся в директории, отличном от текущей, то надо сообщить об этом с помощью `-classpath`

**Jar-архивы**
* jar-архив -- это обычный zip-архив, с так называемым "манифестом", который хранит мета-информацию (имя, версия, имя главного класса)

Example:
```java
jar cfe hw.jar HelloWorld HelloWorld.class // заархивировать
jar tf hw.jar // посмотреть содержимое не распаковывая
```

Explanation:
* `c` -- creates a new archive
* `f` -- specifies name for archive
* `e` -- sets entrypoint (Main-class)
* `t` -- table of contents
* `x` -- extract

```java
java -jar hw.jar // запустить архив, если прописан главный класс
java -classpath hw.jar HelloWorld // запускаем архив явно указав главный класс
```

```java
javac -classpath lib.jar HelloWorld.java // указываем путь к сторонней библиотеке (зависимости) через classpath
java -classpath lib.jar:hw.jar HelloWorld // для запуска тоже надо указать все необходимые директории/архивы
```

**NOTE:** для Windows надо использовать `;` вместо `:`!!!


**IntelliJ IDEA Hotkeys:**
* Ctrl + P -- parameters
* Ctrl + Q -- documentation
