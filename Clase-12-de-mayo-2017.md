 
en la linea mydestination en /etc/postfix/main.cf quitar churrito.com (como primera opcion)

TENER LOS LOGS EN CALIENTE EN OTRA TERMINAL PARA VER LO QUE PASA AL ENVIAR EL CORREO

telnet localhost 25

helo empleados.ues.edu.sv

mail from:<juan.pena@ues.edu.sv>

rcpt to:<jorge.gonzalez@churrrito.com>
SI muestra OK el usuario existe

DATA

Enviado desde 12/5/17 14:59 //Se puede seguir escribiendo sino para terminar debe ser un enter . enter

quit

---------------------------------------------------------------------------------------------------------


ls /home/inmortal/churrito/jorge.gonzalez/

Cuando esta en cola el correo se encuentra en tmp/, luego pasa a cur/ (current) y finalmente cuando es entregado a new/
Al ver los permisos de los correos se observa que se puede hacer y que usuario es el dueño

-----------------------------------------------------------------------------------------------------------------------
CORREO CON LDAP

Descargar el paquete courier-authlib-ldap

ls /usr/share/doc/courier-authlib-ldap/authldap.schema

cp /usr/share/doc/courier-authlib-ldap/authldap.schema /etc/ldap/schema

agregarCourierAuthlibLdap.ldif

1	include /etc/ldap/schema/corba.schema
2	include /etc/ldap/schema/core.schema
3	include /etc/ldap/schema/cosine.schema
4	include /etc/ldap/schema/duaconf.schema
5	include /etc/ldap/schema/dyngroup.schema
6	include /etc/ldap/schema/inetorgperson.schema
7	include /etc/ldap/schema/java.schema
8	include /etc/ldap/schema/nis.schema
9	include /etc/ldap/schema/openldap.schema
10	include /etc/ldap/schema/ppolicy.schema
11	Include /etc/ldap/schema/collective.schema
12	include /etc/ldap/schema/pmi.schema
13	include /etc/ldap/schema/authldap.schema
-------------------------------------------------------------------------------------------------------------------------

Crear un directorio donde cae lo que haremos

mkdir /tmp/ldif

slaptest -f agregarCourierAuthlibLdap.ldif -F /tmp/ldif/

-f Leer las instrucciones desde el archivo
-F donde guarda el resultado

grep -d recurse -i "mailhost" /etc/ldap/schema

/etc/ldap/schema/authldap.schema
Descomentar el attributeType de mailhost (4 lineas)

Volver a correr el comando de slaptest

ls /tmp/ldif

Aparece la misma estructura de ldap

nano /tmp/ldif/cn\=config/cn\=schema/cn\={12\}authldap.ldif

Este archivo es el que se necesita importar pero debe ser editado - para hacer llegar el esquema a la base de datos
no existe un dn: cn={12}authldap...etc etc... se quedara con las instrucciones para poder cargar el esquema

---------------------------------------------------------------------------------------------------------------------------
Conectarse a jxplorer en cn=config y verificar la rama de "schema"

Asi debe quedar:

Eliminar las primeras dos lineas comentadas
dn: cn=authldap,cn=schema=cn=config

3ra linea - cn: authldap

Hasta abajo del archivo desde donde aparece structuralObjectClass, eliminar hacia abajo todas las lineas, lo ultimo que aparece es un
olcObjectClasses: {2}(1.2.6.).........

-------------------------------------------------------------------------------------------------------
ldapadd -x -D "cn=admin,cn=config" -W -f /tmp/ldif/cn\=config/cn\=schema/cn\={12\}authldap.ldif

Pregunta la contraseña del admin

-------------

Conectarse como admin
"new" en empleados y agregar 
inetOrgPerson
organizationalPerson
inetOrgPerson
top
CourierMailAccount


cn: Jorge Alberto 
homeDirectory: /home/inmortal/churrito/jorge.gonzalez
mail: jorge.gonzalez@churrito.com
sn: Gonzalez Barillas

mailbox: churrrito/jorge.gonzalez/
el equivalente de nano /etc/postfix/vmaps.
userPassword: magico
userCertificate: magico

------------------------------------------------------------------------------------------------------------------------------
nano /etc/postfix/main.cf
Queremos que postfix deje de buscar en vmaps.txt y los busque en ldap

virtual_mailbox_maps = ldap:/etc/postfix/ldap-vmaps.txt


Crear el archivo:

server_host = 127.0.0.1
search_base = ou=empleados,ou=usuarios,dc=churrito,dc=com
bind = no
timeout = 2
query_filter = mail=%u@churrito.com
result_attribute = mailbox


---------------------------------------------------------------------------------------------------------------------
3 terminales

-Ver logs

-Apagar ldap y arrancar en debug
slapd -d -1

-

Instalar apt-get install postfix-ldap


postmap -q jorge.gonzalez@churrito.com ldap:/etc/postfix/ldap-vmaps.txt

---------------------------------------------------------------------------------------------
PROBANDO DESDE POSTFIX SI ENVIA CORREO CON LDAP

Enviar otro correo electronico

-----------------------------------------------------------------------------------------------------------------------------



