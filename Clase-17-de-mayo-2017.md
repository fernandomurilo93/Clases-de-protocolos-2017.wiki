
nano /etc/postfix/ldap-vmapx.txt
bind = si
bind_dn = cn=espia,dc=churrito,dc=com
bind_pw = espia

------------------------------------------------------------------------------
Protocolo que usan los clientes para obtener su correo

POP e IMAP

IMAP
Descarga el archivo cada vez que se ve, redundancia de almacenamiento, no se tiene acceso compartido
Puede multiplexar comunicacion

POP
Un correo compartido

------------------CONFIGURAR IMAP--------------------
dovecot

apt-get update
apt-get install dovecot-imapd dovecot-ldap

Hay algo escuchando en el puerto 143



nano /etc/dovecot/dovecot-ldap.conf.ext -- configuracion de las opciones para enseñar a conectarse

variable comentada 
hosts = 127.0.0.1

variable comentada - con que usuario va a conectarse
dn = cn=espia,dc=churrito,dc=com

variable comentada - pass del usuario va a conectarse
dnpass = espia

auth_bind = yes

ldap_version = 3

A partir de donde comenzara a buscar usuarios
base = ou=empleados,ou=empleados,dc=churrito,dc=come

Si se encuentra un enlace simbolico que lo siga
deref = always

Si dentro de empleados hubiera otra ou, que lo busque
scope = subtree

Cuales atributos se traera cuando se conecte
user_attrs = mailbox=mail=maildir:/home/inmortal/%&,homeDirectory=home

mail: variable interna de dovecot
maildir: especificando que es un maildir
Luego de cada coma va a traer otro atributo
home: variable de dovecot
cuota en ldap: Espacio de asignacion en disco

Descomentar - Espera algo en formato ldap
user_filter = (&(objectClass=CourierMailAccount)(mail=%u))

%u: username
%n: user part in user@domain
%d: domain part in user@domain


pass_attrs = mail=user,userPassword=password

mail con user en vez de ud
userPasswors equiparado con password 


pass_filter = (&(objectClass=CourierMailAccount)(mail=%u))
----------------------------------------------------------

nano /etc/dovecot/conf.d/auth-ldap.conf.ext


user_db {


driver = ldap
args = /etc/dovecot/conf.d/auth-ldap.conf.ext
Quien es el que podra tomar los correos
default_fields = uid=inmortal gid=inmortal

}

---------------------------------------------------------------------------

nano /etc/dovecot/conf.d/10-auth.conf

Caracteres peritidos para los nombres de usuario
auth_username_chars = dejar vacio

Mas abajo del archivo
Comentar el que esta descomentado -!include auth-system.conf.ext
Descomentar el de ldap - !include auth-ldap.conf.ext

--------------------------------------------------------------------------


Abrir varias consolas

Arrancar ldap en debug

Ver los logs de correo - postfix

-------------------------------------------------------------------------------
ls /etc/dovecot/ -l

/etc/dovecot/private/ - Se deben crear archivos para ssl

/var/log/mail.log

/etc/pam.cf

----------------------------------------------------------------------------------------

Nueva consola para probar imap

telnet localhost 143 - funciona porque estoy en texto plano en localhost

. login jorge.gonzalez@churrito.com magico

. logout

---------fallando la autenticacion-------

telnet localhost 143

. login jorge.gonzalez@churrito.com magic - contraseña incorrecta -.-

-------------------------------------------

telnet localhost 143

. login jorge.gonzalez@churrito.com magico





LOCAL DELIVERY AGENT DOVECOT