### Установка Bind9 на DNS-server

```bash
apt install bind9
namev -v #версия bind9
systemctl start named
systemctl enable named
systemctl status named
```

Конфигурационный файл расположен, в нем будет настраиваться кеширующий и рекурсивный DNS-server:
```bash
vim /etc/bind/named.conf.options
```

```bash
options {
    directory "/var/cache/bind";

    listen-on port 53 {
        127.0.0.1;
        192.168.0.88;
    };

    listen-on-v6 port 53 {
        none;
    };

    allow-query {
        localhost;
        192.168.0.0/24;
    };

    recursion yes;

    allow-recursion {
        localhost;
        192.168.0.0/24;
    };

    dnssec-validation auto;
};
```
Принимать запросы - значит получать от других программ или компьютеров сообщения с просьбой выполнить определённое действие.

`listen-on port 53` - входящие DNS сообщения принимаются и обрабатываются заданными сетевыми интерфейсами.

`allow-quert` - какие адреса и подсети имеют право пользоваться DNS.

`recursion yes;` - включаем рекурсию. Рекурсивный DNS-server. Когда RPi отправляет запрос на наш DNS-server, он начинает опрашивать корневой DNS, DNS зон .com, .ru, затем авторитетные DNS. Находит IP нужного домена, возвращает готовый ответ RPi. При повторном запросе DNS уже сможет сразу вернуть ответ из кеша.  Если значение будет `no`, то bind не сможет самостоятельное обращаться к другим DNS-серверам в поисках ответа. 

*Кратко: рекурсивный DNS ищет ответ для клиента, авторитетный DNS предоставляет информацию из обслуживаемой им DNS-зоны.*

![[Pasted image 20261229130203.png]]

`allow-requsion` - определяет каким клиентам разрешено пользоваться этой возможностью рекурсивного поиска.

Проверка конфигурации и применение настроек:
```bash
named-checkconf
systemctl reload named
systemctl status named
```

Тестирование на DNS-server:
```bash
dig @127.0.0.1 google.com
```

Тестирование на RPi, отправляем два раза и смотрим на Querry time:
```bash
dig @192.168.0.88 google.com
dig @192.168.0.88 google.com
```

Очистка DNS-кеша:
```bash
rndc flush (name)
```



### Мониторинг DNS-трафика
Используем утилиту dnstop:
```bash
apt install dnstop
```

Найдем название сетевого интерфейса, который мы использовали в `listen-on`:
```bash
ip -br a
```

Запуск:
```bash
dnstop enp0s3
```

Возможные параметры:
Параметр `-l` (level) в `dnstop` определяет, **до какого уровня доменных имён собирать статистику DNS-запросов**.

С Rpi отправляем:
```bash
dig www.youtube.com
```

На DNS-server получаем:
```bash
				Count      %   cum%
------------- --------- ------ ------
192.168.0.88          2   66.7   66.7
192.168.0.133         1   33.3  100.0
```

- **Count** - количество зарегистрированных событий для адреса.
- **%** - доля от общего количества.
- **cum%** - накопительный процент.

Чтобы временно прописать DNS-server на Rpi достаточно изменить:
```bash
/etc/resolv.cond
nameserver ip_dns_server
```

Но после перезагрузки, скорее всего, он слетит из-за особенности работы NetworkManager при старте ОС.
