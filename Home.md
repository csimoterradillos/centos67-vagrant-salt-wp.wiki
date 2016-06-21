# Estado del desarrollo centos67-vagrant-salt-wp

## Modificaciones 19/06/2016

* **Desaparece add_epel_repo.sls.**  

La imagen Vagrant original ya tiene instalado el repositorio EPEL

* **Modificación en mysql-formula.** 

En la fase de validación de SLS, siempre da este error:
Rendering SLS 'base:mysql.server' failed: Conflicting ID 'mysql_delete_anonymous_user_localhost.localdomain'
En diferentes foros, errores de este estilo generalmente se suelen asociar a bugs en el diseño del fichero de estado.
Localizo esta entrada mysql_delete_anonymous en el fichero server.sls, concretamente asociado a un párrafo que parece
estar pensado para la configuración en servidores Debian de mysql (en fic. original lineas 16-61), por lo que opto por eliminarlas:

 `{% if mysql_root_password %}`
 `{% if os_family == 'Debian' %}`
 `mysql_debconf_utils:`
  `pkg.installed:`
    `- name: {{ mysql.debconf_utils }}`
 `mysql_debconf:`
  `debconf.set:`
    `- name: {{ mysql.server }}`
    `- data:`
        `'{{ mysql.server }}/root_password': {'type': 'password', 'value': '{{ mysql_root_password }}'}`
        `'{{ mysql.server }}/root_password_again': {'type': 'password', 'value': '{{ mysql_root_password }}'}`
        `'{{ mysql.server }}/start_on_boot': {'type': 'boolean', 'value': 'true'}`
    `- require_in:`
      `- pkg: {{ mysql.server }}`
    `- require:`
      `- pkg: mysql_debconf_utils`
 `{% elif os_family == 'RedHat' or 'Suse' %}`
 `mysql_root_password:`
  `cmd.run:`
    `- name: mysqladmin --user {{ mysql_root_user }} password '{{ mysql_root_password|replace("'", "'\"'\"'") }}'`
    `- unless: mysql --user {{ mysql_root_user }} --password='{{ mysql_root_password|replace("'", "'\"'\"'") }}' --execute="SELECT 1;"`
    `- require:`
      `- service: mysqld`
 `{% for host in ['localhost', 'localhost.localdomain', salt['grains.get']('fqdn')] %}`
 `mysql_delete_anonymous_user_{{ host }}:`
  `mysql_user:`
    `- absent`
    `- host: {{ host or "''" }}`
    `- name: ''`
    `- connection_host: '{{ mysql_host }}'`
    `- connection_user: '{{ mysql_salt_user }}'`
    `{% if mysql_salt_password %}`
    `- connection_pass: '{{ mysql_salt_password }}'`
    `{% endif %}`
    `- connection_charset: utf8`
    `- require:`
      `- service: mysqld`
      `- pkg: mysql_python`
      `{%- if (mysql_salt_user == mysql_root_user) and mysql_root_password %}`
      `- cmd: mysql_root_password`
      `{%- endif %}`
 `{% endfor %}`
 `{% endif %}`
 `{% endif %}`

* **Modificación en top.sls.**  

Decido, para las formulas apache y mysql utilizar sólo los modulos que presumiblemente vayamos a utilizar, para evitar en la medida de lo posible errores como el expuesto en el apartado anterior.

* **Modificaciones menores en ficheros sls.**  

Generalmente por introducción indebida de tabuladores o aplicar un mal formato al fichero de estado.

* **Modificación en la máquina Vagrant de origen.**  

No aparece reflejado en el repositorio git, ya que se descarga esta imagen al ejecutar el aprovisionamiento Vagrant. He tenido que instalar un paquete RPM a mano python-psutil, ya que sin él, Vagrant fallaba en la ejecución del aprovisionamiento salt. Se producen varios mensajes en consola alusivos a la falta del paquete aludido, parece que lo necesita la función salt-call.
En principio no afecta al desarrollo del entorno, ya que Vagrant no "machaca" todas las veces la imagen Vagrant de ejecución, una vez se ha instalado por primera vez. Pero, es evidente que este tipo de detalles hay que tenerlos en cuenta -a priori- del desarrollo del entorno de aprovisionamiento salt, teniendo una "biblioteca" de cajas Vagrant que ya estén especialmente pre-adaptadas: por ejemplo, con la instalación adecuada de ciertos paquetes RPM e incluso repositorios que se sepa a priori que siempre se van a utilizar -EPEL- o incluso -mysql-community-, dejando el aprovisionamiento, quizás para configuraciones que puedan variar entre instalaciones.

* **Corrección en repositorio en directorio saltstack/formulas.**  

Cada una de estas "fórmulas" se descargaba de un repositorio git remoto, con lo que era difícil ponerlos bajo el control de mi repositorio. De hecho, aparecían como directorios inaccesibles en el repositorio remoto. Cuando he tenido que modificar el fichero server.sls, no he podido subir las modificaciones al repositorio remoto.
En este punto, he reestructurado el repositorio local:
He borrado los ficheros de control git de cada directorio.
He forzado el borrado de la referencia a los directorios en mi repositorio local.
He vuelto a añadir los directorios bajo saltstack/formulas
He hecho un commit y un push, dejándose ver en el repositorio remoto las carpetas y los ficheros correspondientes.


* **Corrección en Vagrantfile.**

Se incluye una referencia explícita para crear una ruta por defecto desde la red NAT local (establecida en 10.0.2.0/24), que permita a la nueva máquina virtual tener salida hacia Internet y hacer posible la descarga de ficheros, como por ejemplo desde wordpress.org para la instalación de este framework, o los paquetes RPM de instalación de MySQL.

* **add_mysql_community.repo.sls**

Se modifica el nombre del repositorio, originariamente mysql.repo, modificado a mysql. Se comprueba que al instalar el repositorio, el fichero resultante en /etc/yum.repos.d es mysql.repo.repo.

* **Referencias a repositorio local config_files.**

Se modifican todas las referencias a repositorio local config_files, que previamente se indicaban como salt://config_files/<directorio>/<fichero>, para pasar a denominarse salt://<directorio>/<fichero>. 
Los ficheros implicados son: add_mysql_community.repo.sls, phpmyadmin.sls y wordpress.sls.


## Estado a 21/06/2016

* **Modificaciones en la formula mysql.**

Se tocan tres ficheros: config.sls, server.sls y el fichero pillar mysql.sls.
Cada vez resulta más evidente que esta fórmula no se adapta correctamente a la instalación de mysql-community, teniendo que eliminar líneas de código que no van a funcionar bajo CentOS, tampoco detecta adecuadamente la instalación de los paquetes principales, que sirve como condicionante para que no se ejecuten otros estados incluídos en dicha fórmula. 
El fichero pillar mysql.sls se debe editar para incluir la etiqueta lookup, que incluye el valor que de ciertas variables, utilizadas en la fórmula, tales como, como se llama el servicio que soporta MySQL, el nombre de los paquetes de instalación, etc. En teoría, se ejecutan todos los estados asociados correctamente, pero, por el momento no es capaz de configurar el usuario sqladmin en la BBDD.


* **Modificaciones para phpMyAdmin.conf**

La versión anterior de este fichero llevaba directivas Apache de la versión 2.4, cuando CentOS6 instala todavía por defecto Apache 2.2. He adaptado las directivas de acceso "Permit" por las tradicionales Allow, tanto para permitir que cualquier cliente pueda acceder al formulario de entrada, como para restringir el uso del formulario de Administración -setup- a los clientes que están dentro de la misma red que nuestro servidor virtual `10.0.2.0/24`, como para clientes locales `localhost`.


* **Modificaciones en pillar user.cfg**


* **Creación del nuevo fichero de estado users.sls**


* **Cración del nuevo fichero de estado sudoers. Modificaciones para sudoers.cfg**

Principalmente fijo los default a !requiretty para habilitar el uso de scripts remotos vía SSH, sin tener que establecer una nueva tty, y la configuración del grupo wheel, para posiblitar que cualquier usuario asociado a dicho grupo, pueda utilizar comandos privilegiados sin que le pida password -otra vez para facilitar sobre todo, el funcionamiento de scripts  con usuarios distintos de root-.

* **Paquetes RPM entorno python necesarios para que funcione el entorno Salt.**

He reiniciado el proceso de la creación de la máquina virtual desde cero -hasta ahora, todas las pruebas las he ido realizando con `vagrant provision --provision-with salt`, para comprobar que no se me ha pasado ninguna actualización por alto. Esta circunstancia me ha permitido comprobar de nuevo, cuantos paquetes RPM son necesarios para el funcionamiento del entorno salt en el minion (la máquina virtualizada y aprovisionada con Vagrant), y por tanto, de instalación previa a la ejecución del mismo.
En concreto, con relación a la caja escogida de partida, es necesaria la instalación adicional de:

1. python-psutil
2. python-argparse
3. python-lxml
4. python-libnacl
5. python-libvirt

Salen otros warnings, de módulos no instalados, relacionados con la conexión con entornos EC2, o instalación de entornos Windows, que como no vamos a utilizar de inmediato, y no influencian en la ejecución final de Vagrant o Salt, simplemente los ignoro.


