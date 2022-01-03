# **** sfc (SofarControl)****

## ¿Que es sfc?
sfc es un script escrito en python3 para el control de los inversores Sofar usando el modo pasivo de estos. Por lo tanto es necesario establecer el Sofar en modo pasivo antes de usar el script.
Este script ha sido probado en una Raspberry Pi 4 con un adaptador USB-RS485 conectado al sofar ME3000

Cuando lo hayamos instalado podemos realizar cambios en sofar.ini sin necesidad de reiniciar, el script recargara la config ante cualquier cambio automáticamente

Podemos activar el sofar en los modos modos auto, charge y discharge en los modos que deseemos a la hora, dia de la semana, mes o fechas que deseemos.

También podremos manejarlo con mqtt mediante topics cambiando valores o modos de funcionamiento, lo que permite una fácil integración con cualquier sistema domótico y su manejo en remoto. Soporta el sistema mqtt de domoticz específicamente. Los valores del sofar son publicados en los topics mqtt que deseemos.

Disponemos de un sistema de configuración de carga dinámica que permite que ajustemos el valor de la carga a la máxima potencia disponible en la red.

Podremos controlar el máximo de carga y descarga de batería tanto por SOC como por tensión.



## ¿Como usar el script?
(Todo como root o con sudo)
Para instalar el script debemos descargar el sfc.py y copiarlo en /usr/bin
Lo siguiente es darle permisos para el usuario: chmod 755 /usr/bin/sfc.py

Crear el fichero sfc.service con un editor de texto (joe, vim o el que mas os guste) con el siguiente contenido:

`[Unit]`

`Description=sfc is a script controller for sofar me3000`

`After=network-online.target`

`[Service]`

`User=sfc`

`ExecStart=/usr/bin/sfc.py -c /etc/sfc.ini`

`ExecReload=/bin/kill -HUP /usr/bin/sfc.py`

`KillMode=process`

`Restart=always`

`RestartSec=5s`


`[Install]`

`WantedBy=multi-user.target`

`Alias=sfc.service`


Luego desde consola ejecutar los siguientes comandos para crear el user y darle permisos para acceder al USB:

useradd -rm sfc -G dialout

La siguiente línea solo si no tenemos creado /etc/sfc.ini

touch /etc/sfc.ini

chown sfc /etc/sfc.ini

cp sfc.service /etc/systemd/system/sfc.service

cp sfc.py /usr/bin/sfc.py

chmod 777 /usr/bin/sfc.py

systemctl enable sfc

systemctl start sfc


Con esto queda instalado y funcionando:
Para ver el estado: systemctl status sfc
Para pararlo:systemctl stop sfc
Para arrancarlo: systemctl start sfc
Para ver el log: journalctl  -f -u sfc

Ahora vamos a crear un cron para hacer que se reinicie diariamente (a veces se desconecta de mqtt)

Como root ejecutamos crontab -e y añadiremos la siguiente línea:
12 20 * * *  /usr/bin/systemctl restart sfc

Con esto se reiniciará a las 8:20 PM todos los días

La instalación se ha finalizado.



## Modulos

Si no tenéis instalados los módulos requeridos deberéis instalarlos:
pip3 install minimalmodbus paho-mqtt schedule systemd (ó apt install python3-systemd dependiendo del sistema)

## Configuración

Para poder configurarlo lo más sencillo es ejecutarlo (inicializarlo para que nos cree un fichero en /etc/sfc.ini con la config inicial)

Si editamos /ect/sfc.ini podremos configurar las siguientes opciones en /etc/sfc.ini


`[main]`

`feedpower = 6800 ;Máxima potencia de red disponible`

`port = /dev/ttyUSB0 ; Puerto del adaptador USB-RS485`

`modbus_slave = 1 ; Id del modbus esclavo`

`log_error = DEBUG ; Modo de debug`

`max_soc = 90 ; Soc máximo (no implementado)`

`dynamic_charge = yes ; Carga dinamica, en modo charge se configurará para no consumir de red mas de este valor (Valor global)`


`[battery]`

`minimal_voltage = 48 ; Min valor de tensión de batería, si baja pasa a standby`

`max_voltage = 58 ; Max valor de tensión de batería, si sube para la carga`

`[control1] ; Configuarción para un control temporal, podemos definir los que queramos control1 control2 control3 ...`

`enable = yes ; Activado yes - no`

`overconsumption = 1 ; Se pone en modo descarga si excedemos el valor de feedpower de consumo de red (no implementado)`

`start_date = 01-01 ; Fecha de incio del control`

`end_date = 12-31 ; Fecha fin del control (si está fuera de los valores no se ejecuta)`

`start_hour = 00:59 ; Hora de inicio`

`end_hour = 06:59 ; Hora de finalización`

`weekday = 1,2,3,4,5,6,7 ; Día de la semana de 1 a 7, si el día no está incluido no se ejecuta`

`mode = charge ; Modo de operación para este control (charge, discharge, auto)`

`discharge = 1000 ; valor max de descarga en w`

`charge = 1500 ; valos max de carga en w`

`dinamic_charge = yes ; Carga dinamica, se autoregulará para cargar la batería al max y no superar el valor max. de red. (Valo solo para 
este control)`


`[control2]`

`enable = no`

`....`


`[control3]`

`enable = no`

`....`


`[mqtt-broker] ; Datos del broker mqtt`

`name = SofarControl ; Nombre con el que nos identificamos en el broker mqtt`

`user = user ; Usuario del broker mqtt`

`password = pass ; Clave del broker mqtt`

`broker = 192.168.1.1 ; Dirección del broker mqtt`

`port = 1883 ; Puerto del broker mqtt`


`[mqtt-pub] ; Topics publicados en mqtt por el script`

`batcapacity = sofar/soc ; Capacidad de la bateria`

`batvoltage = sofar/batvoltage ; Tensión de la batería`

`batcurrent = sofar/batcurrent ; Intensidad`

`batpower = sofar/batpower ; Potencia instantánea de la batería`

`battemperature = sofar/battemp ; Temperatura batería`

`invertertemperature = sofar/invtemp ; Temperatura inversor`

`solarpower = sofar/solpower ; Potencia solar`

`feedpower = sofar/feedpower ;Potencia de red`

`inverterstate = sofar/invstate ; Estado del inversor`

`loadpower = sofar/loadpower ; Potencia de las cargas (Consumo)`

`epspower = sofar/epspower ; Potencia en modo EPS`

`epsvoltage = sofar/epsvoltage ; Tensión en modo EPS`

`dayfv = sofar/dayfv ; Producción diaria`

`dayload = sofar/dayload ; Consumo diario`

`daybuyfeed = sofar/daybuyfeed ; Energía diaria de red`

`daysellfeed = sofar/daysellfeed ; ENergía exportada a la red`

`iopower = sofar/iopower ; Potencia actual de consumo/vertido`

`info = sofar/info ; Estados informados por el inversor, como batería llena,...`


`[mqtt-get] ; Topic suscritos para cambiar las opciones del inversor desde mqtt`

`mode = sofar/mode ; Cambiamos el modo de funcionamiento (charge, discharge, standby) por defecto a 1500w`

`charge = sofar/charge ; Cambia a modo carga con el valor que le indiquemos`

`discharge = sofar/discharge ; Cambia a modo descarga con el valor que le indiquemos`

`dynamic_charge = /sofar/dymanic_charge ; Activa el modo de carga dinámica`

`truefeedpower = has/feedpower` ; Si este topic existe se usará este valor en vez de FeedPower del Sofar para la carga dinámica
(Esto nos sirve si por ejemplo tenemos cargas fuera del sensor del sofar para que la carga dinámica no supere el valor máximo de red, necesitamos que algún sistema publique el valor actual en vatios por mqtt)


`[mqtt-domoticz] ; Topics (Id para su uso con domoticz)`

`batcapacity = 26`

`batvoltage = 25`

`batcurrent = 60`

`battemperature = 60`

`invertertemperature = 63`

`solarpower = 64`

`feedpower = 33`

`inverterstate = 65`

`loadpower = 97`

`epspower = 34`

`epsvoltage = 67`

`iopower = 95`

`info = 91`
