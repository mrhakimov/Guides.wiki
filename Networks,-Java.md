### Когда браузер показывает страницу, происходит следующее:
* Определение IP-адреса (DNS - Domain Name System - компьютерная распределённая система для получения информации о доменах)
* Загрузка страницы (HTTP[S])
* Отображение страницы (HTML)

### У кого узнаем IP-адрес?
* У локального DNS‑сервера

### Откуда локальный сервер знает IP‑адрес?
* Спрашивает у вышестоящего DNS‑сервера
* Кеширует ответ

### Откуда вышестоящий сервер знает IP‑адрес
* Спросить у отвественного (авторитативного) DNS‑сервера

### Как узнать IP‑адрес www.kgeorgiy.info?
* Взять адрес корневого DNS‑сервера из списка
* Спросить у корневого DNS‑сервера, кто отвечает за .info?
* Спросить у ответственного за .info, кто отвечает за kgeorgiy.info?
* Спросить у ответственного за kgeorgiy.info IP-адрес www.kgeorgiy.info?

### Как работает HTTP[S]

**Transmission Control Protocol** (TCP, протокол управления передачей) — один из основных протоколов передачи данных интернета, предназначенный для управления передачей данных.

По умолчанию HTTPS URL использует 443 TCP-порт (для незащищённого HTTP — 80).

* Устанавливает TCP-соединение
    * По IP-адресу и номеру порта
    * Двусторонний поток байтов
* Отсылает запрос
    * Заголовки
    * Тело запроса
* Принимает ответ
    * Заголовки
    * Тело ответа

### Как работает TCP?
* Посылает и принимает IP-пакеты
    * Установка соединения
    * Передача данных
    * Переупорядочивание и фрагментация пакетов
    * Закрытие и разрывы соединений
* Базируется на IP
    * Отдельные пакеты без гарантии доставки

### Как доставить пакет по IP-адресу?
* Прямого соединения нет
* Адресов много

Надо:
* Отправить шлюзу по-умолчанию -- шлюз по умолчанию -- сетевой шлюз, на который пакет отправляется в том случае, если маршрут к сети назначения пакета не известен. В сетях TCP/IP роль шлюза, как правило, выполняет маршрутизатор, соединяющий одну сеть с другой для их взаимодействия. A default gateway is the node in a computer network using the internet protocol suite that serves as the forwarding host (router) to other networks when no other route specification matches the destination IP address of a packet. A gateway is a network node that serves as an access point to another network, often involving not only a change of addressing, but also a different networking technology.
* Рекурсивно

### Настоящие шлюзы
* Таблица маршрутизации - по префиксам
* Отправит шлюзу из таблицы

### Базируется на канальном уровне
* Отдельные фреймы по MAC-адресам
* Ethernet, Wi-Fi, Bluetooth, …

### Как узнать MAC-адрес по IP-адресу?
* Address Resolution Protocol

### Как доставить фрейм по MAC-адресу?
* Передать всем (хаб) -- но это не оптимально, потому что мы фактически умножаем количество запросов на количество узлов в сети.
* Передать в нужный порт (свитч) -- будем помнить по какому порту привязан какой MAC-адрес и передавать в нужный порт.

### Базируется на физическом уровне
* Электромагнитые сигналы

### TCP
Это двусторонний канал с "гарантией" доставки.

### User Datagram Protocol (UDP)
Это односторонний канал без гарантии доставки.

## Получение IP-адресов средствами Java (java.net)
InetAddress -> Inet4Address (IPv4) и Inet6Address (IPv6)

The Internet Stream Protocol (ST) is a family of experimental protocols. The protocol uses the version number 5 in the version field of the Internet Protocol header, but was never known as IPv5. The successor to IPv4 was thus named IPv6 to eliminate any possible confusion about the actual protocol in use.

* `InetAddress getByName(string)` – любой по доменному имени
* `InetAddress[] getAllByName(string)` – все по доменному имени
* `InetAddress getByAddress(byte[])` – по IP‑адресу
* `InetAddress getByAddress(string, byte[])` – по доменному имени (host) и IP‑адресу
* `InetAddress getLocalHost()` – адрес текущего компьютера
* `String getHostName()` – доменное имя
* `String getCanonicalHostName()` – полное доменное имя
* `byte[] getAddress()` – получение IP‑адреса
* `String getHostAddress()` – получение IP‑адреса в текстовой форме
* `isReachable(timeout)` – проверка достижимости - замечательный метод, но в реальной жизни никогда не работает (вроде как работает, если JVM запущена под root-ом).

Example 1:
```java
InetAddress ia = InetAddress.getByName("46.21.29.40");  
System.out.println(ia.getHostName());
```

Output:
```
46.21.29.40
```

Example 2:
```java
InetAddress ia = InetAddress.getByName(null);  
System.out.println(ia);
```

Output:
```
localhost/127.0.0.1
```

Example 3:
```java
byte[] ipAddr = new byte[] { 127, 0, 0, 1 };  
InetAddress addr = InetAddress.getByAddress("Localhost",ipAddr);  
System.out.println(Arrays.toString(addr.getAddress()));
```

Output:
```
[127,0,0,1]
```


### Класс InetSocketAddress
* `InetSocketAddress(inetAddress, port)` – по адресу и порту
* `InetSocketAddress(string, port)` – по доменному имени и порту
* `getAddress()` – получение интернет‑адреса
* `getHostName()` – получение имени
* `getPort()` – получение порта

### TCP‑сокеты
* Образуют два независимых потока данных
* Socket – представляет TCP‑соединение, создает TCP‑соединение на стороне пользователя
* ServerSocket – создает TCP‑соединения на стороне сервера

#### Класс Socket

* `Socket(inetAddress, port)` – по интернет‑адресу
* `Socket(host, port)` – по доменному имени
* `Socket(inetAddress, port, inetAddress, port)` – по заданному локальному адресу и порту
* `Socket()` – без установления соединения, такой конструктор нужен для того, чтобы сначала настроить соединение, а потом установить его с помощью метода connect.

Методы:
* `connect(socketAddress, timeout?)` – установить соединение, timeout? - устанавливаем время, в течение которого мы готовы ждать, пока установится соединение, иначе сообщается, что соединение установить не удалось.

Потоки
* `getInputStream()` и `getOutputStream()`
* `shutdownInput()` и `shutdownOutput()` - для чего нужны эти методы, если есть inputStream.close() и outputStream.close()? Оказывается, при вызове close() закрывается целиком соединение (сокет). Это сделано для того, чтобы можно было передавать inputStream или outputStream какой-то сторонней библиотеке, которая ничего не знает о сети, но которая целиком считает/запишет данные, освободит ресурсы и закроет stream => соединение. Таким образом, вам не надо думать, что когда-то надо бы закрыть соединение, то есть мы передаем управление сокетом целиком, а не отдельно stream-ом.
* `isInputShutdown()` и `isOutputShutdown()` -- могут кидать исключения.

Получение информации
* `getInetAddress()` – интернет адрес
* `getPort()` – порт
* `getRemoteSocketAddress()` – адрес порта (пара из адреса и порта)
* `getLocalAddress()` – интернет адрес
* `getLocalPort()` – порт
* `getLocalSocketAddress()` – адрес порта (пара из адреса и порта)

Закрытие соединения
* `socket.close()`
или
* `inputStream.close()` и `outputStream.close()`
или
* закрытие с удаленной стороны

#### Класс ServerSocket
* `ServerSocket(port)` – по порту
* `ServerSocket(port, backlog)` – по порту, с указанием размера очереди
* `ServerSocket()` – без привязки
    * `bind(socketAddress)` – по адресу порта
    * `bind(socketAddress, backlog)` – по адресу порта, с указанием размера очереди

Методы класса ServerSocket
* `Socket accept()` – ждет следующего клиента и создает соединение
* `setSoTimeout(timeout)` – установка времени ожидания
* `getSoTimeout()` – получение времени ожидания
* `close()` – окончание ожидание клиентов

### UDP-сокеты
* DatagramPacket – UDP пакет
* DatagramSocket – UDP‑сокет для приема и отсылки пакетов

#### Создание UPD-пакетов
Для приема
* DatagramPacket(byte[], offset?, length) – по буферу
Для отправки
* DatagramPacket(byte[], offset?, length, inetAddr, port) – по интернет‑адресу и порту
* DatagramPacket(byte[], offset?, length, socketAddr) – по адресу порта

Данные
* `byte[] data` – буфер
* `int getOffset()` – смещение
* `int length` – длина

Работа с адресами
* `InetAddress address` – хост
* `int getPort()` – порта
* `SocketAddress getSocketAddress()` – адрес порта

DatagramSocket
* `DatagramSocket(port)` – по порту
* `DatagramSocket()` – случайный порт
* `DatagramSocket(port, inetAddress)` – по порту и адресу
* `DatagramSocket(socketAddress)` – по адресу порта
* `DatagramSocket(null)` – без привязки (костыль :) )
    * `bind(socketAddress)` – привязывает к адресу

Прием пакета
* `receive(datagramPacket)` – ожидает получения пакета
* **Блокируется до приема пакета**
* Возможно принимать пакеты параллельно

Отсылка пакета
* `send(datagramPacket)` – отсылает пакет
* Возможно отсылать пакеты параллельно

Example of sending DatagramPacket by DatagramSocket:
```java
import java.net.*;
public class DSender{
  public static void main(String[] args) throws Exception {
    DatagramSocket ds = new DatagramSocket();
    String str = "Welcome java";
    InetAddress ip = InetAddress.getByName("127.0.0.1");
    
    DatagramPacket dp = new DatagramPacket(str.getBytes(), str.length(), ip, 3000);
    ds.send(dp);
    ds.close();
  }
}
```

Example of receiving DatagramPacket by DatagramSocket:
```java
import java.net.*;
public class DReceiver{
  public static void main(String[] args) throws Exception {
    DatagramSocket ds = new DatagramSocket(3000);
    byte[] buf = new byte[1024];
    DatagramPacket dp = new DatagramPacket(buf, 1024);
    ds.receive(dp);
    String str = new String(dp.getData(), 0, dp.getLength());
    System.out.println(str);
    ds.close();
  }
}
```