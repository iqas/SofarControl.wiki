# **** Manual de sfc (SofarControl)****

## ¿Que es sfc?
sfc es un scrip escrito en python3 para el control de los inversores Sofar usando el modo pasivo de estos. Por lo tanto es necesario establecer el Sofar en modo pasivo antes de usar el script.
Este script ha sido probado en una Raspberry Pi 4 con un adaptador USB-RS485 conectado al sofar ME3000

## ¿Como usar el script?
(Todo como root o con sudo)
Para instalar el script debemos descargar el sfc.py y copiarlo en /usr/bin
Lo siguiente es darle permisos para el usuario: chmod 755 /usr/bin/sfc.py

Crear el fichero sfc.service con un editor de texto (joe, vim o el que mas os guste) con el siguiente contenido:

Unit]
Description=sfc is a script controller for sofar me3000
After=network-online.target

[Service]
User=sfc
ExecStart=/usr/bin/sfc.py -c /etc/sfc.ini
ExecReload=/bin/kill -HUP /usr/bin/sfc.py
KillMode=process
Restart=always
RestartSec=5s

[Install]
WantedBy=multi-user.target
Alias=sfc.service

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

## Configuración

Para poder configurarlo lo más sencillo es ejecutarlo (inicializarlo para que nos cree un fichero en /etc/sfc.ini con la config inicial)

Si editamos /ect/sfc.ini podremos configurar las siguientes opciones:











