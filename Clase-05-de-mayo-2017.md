 
/etc/ldap/slap.d/cn\=config/olcDatabase={1}mdb.ldif
Las reglas de acceso permiten a cualquier usurio conectado leer

/etc/ldap/slap.d/cn\=config/olcDatabase={0}config.ldif
La contraseña cambia y aunque haya sido cifrada no aparece igual, debido a que ldap aplica un hash

PROTOCOLO DE CORREO ELECTRONICO

Protocolo federado: es capaz de "descubrir"

Gmail es una interfaz web, detras de el se mueven los protocolos de correo

MTA: mail transfer agent, se necesita un mta local que se comunica con uno remoto

Averiguar quien es el dominio a traves de dns, y Averiguar cuales son los servidores de correo

El servidor de correo puede recibir correos desde diferentes dominios

SMTP es el protocolo que mas se mueve en negocios

MX: mail xchange, dns nombra o etiqueta asi a los servidores de correo

Proxys para SMTP

ANALOGIA DEL SOBRE ------

Standard RFC822 que define el standar del sobre de correo

El protocolo SMTP solo puede mover texto: Se serializa cualquier elemento a modo texto cuando llega el mensaje se realiza el proceso inverso

MIME: Siglas de las cabeceras de  multiextension, indica como debe tratar el elemento que llega (hint)

Una vez que el servidor recibe el correo deja de ser un MTA y se convierte en un Delivery Agent
Puede ser un Local Delivery Agent, puede ser tan facil como crear un archivo de texto y se lo deja en un directorio al usuario

Otra opcion es que el correo vaya a una base de datos, pero para el usuario 

El Delivery Agent puede ser un pipe, es decir, puede pasarselo a otro Delivery Agent, y luego a otro, etc
(Antivirus, Antispam)... El ultimo Delivery agent entrega el correo en una casilla de correo para que el usuario pueda obtener 
dicho corrreo.

SMTP se encarga del envio de correos (puede recibir correos cuando es MTA)



POSTFIX

//Lotus

Configuracion de postfix 

Sin Configuracion: Crea un directorio vacio 
Sitio de internet: Es el que utilizaremos
Smarthost: Sistema satelite
Solo correo local:

Debian tiene un servidor de correo electronico por defecto "exim-daemon-light"

Al instalar postfix se abre un puerto por defecto 25 con el nombre de master

------------------------------------------------------------------------------------------

nano /etc/postfix/ main.cf y master.cf

master.cf define los pipes
main.cf es el que veremos en clase


nano /etc/mailname


smtpd_relay_restrictions = permit_mynetworks permit_sasl
relayhost se utiliza en el caso de seleccionar satelite


-------------------------------------------------------------------------------------------
nano /etc/groups

Crear un usuario del S.O que funcione como cartero, que se encargue de enviar los correos 
groupadd -g 2017 inmortal
mkdir /home/inmortal: Todos los correos almacenados en el SO
useradd -d /home/inmortal/ -g 2017 -u 2017 inmortal
		  |		\
	directorio para	  grupo para el usuario 
	el usuario

nano /etc/postfix/main.cf

myhostname = cambiar el nombre : localhost


agregar lineas al final

virtual_mailbox_domains = /etc/postfix/vhosts.txt - Indica en el archivo de texto los dominios de los cuales permitira recibir corrreos - hay que crearlo
virtual_mailbox_base = /home/inmortal - Para almacenar los corrreos sera a partir de este directorio - ya esta creado
virtual_mailbox_maps = hash:/etc/postfix/vmaps.txt
virtual_uid_maps = static:2017  Que le coloque los permisos de este grupo y usuario
virtual_gid_maps = static:2017  Que le coloque los permisos de este grupo y usuario

------
Creacion del archivo /etc/postfix/vhosts.txt
tortrix.com
------

Crear otro archivo con el nombre de vmaps.txt con la caracteristica de ser un hash, es decir hay que convertirlo

nano /etc/postfix/vmap.txt
dentro de vmaps.txt
jorge.gonzalez@tortrix.com tortrix/jorge.gonzalez/
El usuario jorge.gonzalez en @ tortrix.com tiene su directorio en tortrix/jorge.gonzalez/

Para convertirlo en un hash utilizamos la herramienta de postfix
ls /etc/postfix/vmaps* 1 archivo
postmap /etc/postfix/vmaps.txt
ls /etc/postfix/vmaps* 2 archivos


Por utilizar maildir se necesita crear el arbol del directorio para correo
mkdir /home/inmortal/tortrix/jorge.gonzalez
cd /home/inmortal/tortrix/jorge.gonzalez
mkdir new cur tmp

Haciendo dueño al usuario inmortal
chown -R inmortal:inmortal /home/inmortal/


postfix reload

postmap -q jorge.gonzalez@tortrix.com hash:/etc/postfix/vmaps.txt -  Debe devolver la ruta que se le indico que se guargarian los correos

tail -f /var/log/mail.log

----------------------------------------------

telnet localhost 25

helo mail.ues.edu.sv
250 localhost

mail from:<ma12010@ues.edu.sv>
250 2.1.0 ok

rcpt to:<jorge.gonzalez@tortrix.com>

quit para salir









**exim /vr/pools/mail



*enbox un solo archivo para todos los correos
*maildir un archivo por cada correo

