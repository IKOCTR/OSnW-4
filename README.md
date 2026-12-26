# OSnW-4# Лабораторная #3
Выполнил: Шмаль Константин Иванович ИЭ-25

<div align="center">
  
  # 1. Настройка файрвола:
  <p> o	Установил и настроил UFW (Uncomplicated Firewall). </p>
  <p> o	Разрешил только SSH и HTTP/HTTPS. </p>
  <p>o	Проверил настройки файрвола с помощью команд <strong>ufw status и iptables.</strong></p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_1.png" />

  
  # 2. Обеспечение безопасности системы:
  <p> o	Настройте автоматические обновления безопасности. </p>
  <p> o	Установил и настроил инструмент <strong>fail2ban</strong> для защиты от брутфорс-атак. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_5.png" />
  <!-- <div display="flex">
    <img width="45%" height="45%" alt="image" src="Лаба 2/lab2_4.png" />
    <img width="45%" height="45%" alt="image" src="Лаба 2/lab2_5.png" />
  </div> -->
  
  # 3. Управление файловыми системами:
  <p> o	Создал новый виртуальный диск и подключил его к системе. </p>
  <p> o	Отформатировал диск в файловую систему <strong>ext4</strong> и смонтировал его в каталог <strong>/mnt/storage.</strong> </p>
  <p> o	Настроил автоматическое монтирование диска при запуске системы.</p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_15.png" />
  
  # 4. Диагностика сетевых проблем:
  <p> o	Использовал команды <strong> traceroute, netstat, ss </strong> для диагностики сетевых проблем. </p>
  <p> [traceroute] - Показывает весь путь, который проходят пакеты данных от ВМ до конечного сервера и время задержки на каждом узле. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_10.png" />
  <p> [netstat] - Показывает активные сетевые подключения, открытые порты и программы, которые их слушают. </p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_11.png" />
  <p> [ss] - Делает то же самое, что и netstat </p>
  <img width="70%" height="70%" alt="image" src="Лаба 3/lab3_12.png" />
</div>
