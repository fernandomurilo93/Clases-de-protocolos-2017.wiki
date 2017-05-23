 
COMO UTILIZAR DOVECOT COMO LOCALDELIVERYAGENT 
 
-------------------------------------------------------------------
nano /etc/dovecot/conf.d/10-master.conf

service auth{

//Conecta procesos para conectar tuberias. - Abir una tuberia y cerrandola del lado de postfix
#Postfix smtp-auth
#unix_listener /var/spool/postfix/private/auth - //Tuberia generada en esta ruta
#mode = 0666
user = inmortal
group = inmortal
}

---------------------------------------------------------------------
nano /etc/dovecot/conf.d/15-lda.conf

//Creacion del maildir a traves de un correo (primer correo)

#lda_mailbox_autocreate = no
lda_mailbox_autocreate = yes

#lda_mailbox_autosuscribe= no
lda_mailbox_autosuscribe = yes

-------------------------------------------------------------------------
/etc/init.d/dovecot/ restart

En la ruta /var/spool/postfix/private/auth ya aparece el pipe, cuyo dueño es el usuario inmortal

-------

Hay que cerrar el pipe diciendole a postfix que debe 
El maildeliveryagent de postfix se llama maildrop (por defecto)

nano /etc/postfix/master.cf

//Copiar estas dos lineas y pegarlas abajo

maildrop unix	-	n	n	- //Editada 
dovecot		-	n	n	-

flags=DRhu user=vmail argv=/usr/bin/maildrop -d${rec} -d${recipient} //editada por el
flags=DRhu user=inmortal:inmortal argv=/usr/lib/dovecot/deliver -f${sender} -d${recipient}

/usr/lib/dovecot/deliver


Aun esta maildrop pero hay que enseñarle que debe usar dovecot
---------------------------------------------------------------------------------------

nano /etc/postfix/main.cf

Agregar una linea al final para entregar mediante dovecot
virtual_transport = dovecot

----------------------------------------------------------------------------------------------------------

Ver logs de correo
Ldap
conexion de smtp
Separar los logs de dovecot y postfix

-------------------------------------------------------------------------------------------------------------
Realizar la prueba de enviar un correo

Agregar un usuario en ldap en empleados

En /home/inmortal/tortrix aparecera el directorio del nuevo usuario, dentro de el apareceran los directorios new, tmp, cur y otros archivos de 
dovecot que se utilizan para indexar y hacer mas facil la busqueda en la casilla de correo del usuario
------------------------------------------------------------------------------------------------------------------


PROTOCOLOS DE AAA - auntenticacion, autorizacion y accounting

auntenticacion: Ser quien se dice ser, estar donde se dice estar

autorizacion: Acceso a ciertos elementos dependiendo de quien soy

accounting: 


TACAX - RADIUS
tcp   -  udp

apt-get install freeradius freeradius-ldap

puertos 1812 autenticar, 18120 consola para gestionar, 1813 accounting

/etc/freeradius/3.0/radiusd.conf

radius en modo debug radiusd -X

----------------------------------------------------------------------------------------

nano /etc/freeradius/3.0/sites-enabled
default		inner-tunnel //Cuando se utiliza ssl expone un 

nano .../default

authorize {

// raddb
files

}

-----------------------------------------------------------------------------------------
nano /etc/freeradius/3.0/users
jorge.gonzalez Cleartext-Password := "magico"

-----------------------------------------------------------------------------------------
nano /etc/freeradius/3.0/clients.conf //Quienes pueden preguntar a radius
secret = testing123
-----------------------------------------------------------------------------------------

radtest -x jorge.gonzalez magico localhost 123 testing123




