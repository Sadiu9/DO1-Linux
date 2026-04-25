# DO1 Linux

## Part 1
Установленная ОС и вывод cat /etc/issue
![ubuntu](screenshots/1.png)

## Part 2
Создание нового пользователя user1 с помощью sudo adduser user1
![create user](screenshots/2.png)

Вывод команды cat /etc/passwd
![alt text](screenshots/cat-etc.png)

## Part 3
Сменил дату и время с помощью команды datetimectl set-timezone
![alt text](screenshots/image.png)

Изменение в файле /etc/netplan/00-installer-config.yaml:
![change ip](screenshots/3.png)

Вывод комманы ip addr
![ip addr](screenshots/3.1.png)

Loopback(lo) — это виртуальный сетевой интерфейс, позволяющий компьютеру отправлять данные самому себе (на 127.0.0.1 или localhost), не задействуя физическую сеть.

DHCP - Dynamic Host Configuration Protocol.

![ping ya.ru](screenshots/3.2.png)



## Part 4
Обновил с помощью sudo apt upgrade
![apt upgrade](screenshots/4.png)

## Part 5
Поменял hostname с помощью команды hostnamectl set-hostname
![hostname](screenshots/5.png)

## Part 6
Использование команды timedatectl show
![timedatectl](screenshots/6.png)

## Part 7
### Написал никнейм и закрыл файл с сохранением
![vim](screenshots/7vim-1.png)
Для сохранения :wq

![nano](screenshots/7nano-1.png)
Для сохранения ctrl+o -> ctrl+x

![mcedit](screenshots/7mcedit-1.png)
Для сохранения F2 -> Save

### Изменил файл и вышел без сохранения
![vim](screenshots/7vim-2.png)
Для выхода :!q

![nano](screenshots/7nano-2.png)
Для выхода без сохранения ctrl+x

![mcedit](screenshots/7mcedit-2.png)
Для выхода F10

### Поиск и замена слов
![nano](screenshots/7nano3.png)
Для поиска слов ctrl + W
![nano](screenshots/7nano4.png)
Для замены слов ctrl + \

![mcedit](screenshots/7mcedit3.png)
Для поиска F2
![mcedit](screenshots/7mcedit4.png)
Для замены F4

![vim](screenshots/7vim3.png)
Для поиска :/word
![vim](screenshots/7vim4.png)
Для замены :s/findWord/newWord

## Part 8
Для установки sshd - sudo apt install openssh-server

Для автостарта systemctl start sshd

Открыл порт 2022 для ssh
![ssh 2022](screenshots/screenshots/image.png)

Вывод команды netstat -tan
![etstat](screenshots/8.png)

Обозначение флагов:
- -t - Отображение текущего подключения в состоянии переноса нагрузки с процессора на сетевой адаптер при передаче данных.
- -a - Отображение всех подключений и ожидающих портов.
- -n - Отображение адресов и номеров портов в числовом формате.

## Part 9

По выводу команды top:
- uptime 20:00:06
- количество авторизованных пользователей - 1
- средняя загрузка системы 0.00
- общее количество процессов - 105
- загрузка cpu - 0.0%
- загрузка памяти - 165 MiB
- pid процесса занимающего больше всего памяти - 674
- pid процесса, занимающего больше всего процессорного времени - 674

htop отсортирован по:
- PID 
![PID](screenshots/9htopbyPID.png)
- CPU
![CPU](screenshots/9htopbyCPU.png)
- MEM
![mem](screenshots/9htopbyMEM.png)
- TIME
![time](screenshots/9htopbyTIME.png)


- отфильтрован для процесса sshd
![sshd](screenshots/9htopbySSHD.png)

- с процессом syslog, найденным, используя поиск
![syslog](screenshots/9htopSyslog.png)

- с добавленным выводом hostname, clock и uptime
![alt text](screenshots/9htopHostClockUp.png)

## Part 10
Использование комманды fdisk -l

- Название диска /dev/sda
- Размер диска 25Gib
- Колличество секторов 52428800
- Размер swap - 2Gb

![fdisk](screenshots/10.png)

## Part 11
Использование df
- Размер 11758760
- Размер занятого пространства 5261456
- Размер свободного пространства 5878196
- Процент использования 48%
- Единица измерения - килобайт

Использование df -Th

- Размер 12 Gb
- Размер занятого пространства 5.1 Gb
- Размер свободного пространства 5.7 Gb
- Процент использования 48%
- Файловая система ext4

![df](screenshots/df.png)

## Part 12

- Исполльзование du /home
![du](screenshots/12.1.png)
- Использование du /home -h
![du -h](screenshots/12.2.png)
- Использование du /var
![du](screenshots/12.3(var).png)
- Использование du /var -h
![du -h](screenshots/12.4(var).png)
- Использование du /var/log/* -h
![du -h](screenshots/12.5.png)

## Part 13
- ncdu /home
![alt text](screenshots/13.1.png)
- ncdu /var
![alt text](screenshots/13.2.png)
- ncdu /var/log
![alt text](screenshots/13.3.png)

## Part 14
Последня авторизация - 18:15:30 londalon systemd-logind
![alt text](screenshots/image-1.png)

Перезапустил службу sshd командой systemctl restart sshd в 20:22

![alt text](screenshots/image-2.png)

## Part 15
- crontab -l - список планировщика задач
- crontab -e - редактировать файл планировщика задач

![alt text](screenshots/image-4.png)
список задач cron

![alt text](screenshots/image-3.png)
лог выполнения CRON