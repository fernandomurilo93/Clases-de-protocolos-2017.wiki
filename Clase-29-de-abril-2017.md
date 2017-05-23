SUP: Complementario a...
STRUCTURAL: Representa un punto dentro del arbol
MUST c: Debe llevar obligatoriamente una estructura de "c"
top: country hereda de top

apt-get install ldap-utils

-------------------------------------------------------------------------
nano /etc/ldap/slapd.d/cn\=config/olcDatabase\=\{1\}mdb.ldif

dn: "su llave primaria" su nombre
objectClass: 
olcDbDirectory: Sus directorios
olcSuffix: dc=tortrix,dc=com
olcAcces: ACL - investifar
olcRootDN: Quien tiene permisos de conectarse a la base de datos cn=admin,dc=tortrix,dc=com
olcRootPW: Contraseña cifrada
.
.
olcDbIndex: objectClass eq	--------\
olcDbIndex: cn,uid eq		         \ Todos son objectClass
olcDbIndex: uidNumber,gidnumber eq   / 
olcDbIndex: member,memberuid eq --- /


-------------------------------------------------------------------------


nano rama.ldif

dn: ou=usuarios,dc=tortrix,dc=com
objectclass: organizationalUnit
objectclass: top
 
ou=usuarios


//ejemplo para pais: c=argentina,dc=tortrix,dc=com 


ldapadd -D "cn=admin,dc=tortrix,dc=com" -W -h localhost -x -f rama.ldif
-D: usuario
-W: pregunte coontraseña
-h: a que servidor
-x: autentificacion simple
-f: instrucciones tomadas desde el archivo rama.ldif


apt-get install jxplorer

host
protocol
baseDN: dc=tortrix,dc=com
Security:
Level: User+Password

-------------------------------------------------------------------------

Agregar en usuarios la rama empleados
organizationalPerson
person
inetOrgPerson
top

-------------------------------------------------------------------------
ldapsearch -x -b "dc=tortrix,dc=com" -D "cn=admin,dc=tortrix,dc=com" -h localhost "(uid=jcpenya)"

-x autenticacion suave
-b Path relativo desde donde empezara a buscar


ejemplo de busquedas: investigar sintaxis de busqueda:

ldapsearch -x -b "dc=tortrix,dc=com" -D "cn=admin,dc=tortrix,dc=com" -h localhost "(&(objectClass=inetOrgPerson)(uid=jcpenya))"
		      "(&(objectClass=country)(uid=jcpenya))"


-------------------------------------------------------------------------

nano /etc/slapd.d/cn=config/olcdatabase={0}config.ldif

nano /usr/share/doc/slapd/README.Debian

-------------------------------------------------------------------------
cambiarPassCnAdmin.ldif

dn: cn=config
changetype: modify

dn: olcDatabase={0}config,cn=config
changetype: modify
add: olcRootPW
olcRootPW: //Contraseña obtenida en MD5

dn: olcDatabase={0}config,cn=config
changetype: modify
add: olcAcces: {1}to * by dn="cn=admin,cn=config" write


-------------------------------------------------------------------------

slappasswd -h {MD5}

-------------------------------------------------------------------------
esto esta en nano /usr/share/doc/slapd/README.Debian

ldapadd -Y EXTERNAL -H ldapi:/// -f cambiarPassCnAdmin.ldif


El resultado es:
nano /etc/slapd.d/cn=config/olcdatabase={0}config.ldif
en olcRootPW ya tiene una contraseña de root



Base DN: cn=config
host
protocol
baseDN: cn=admin,cn=config
Security:
Level: User+Password
 

