# Explotación y escalada — LAB-020

## Ruta confirmada

FTP anónimo → descifrado de dad_tasks → SSH como Weston → inyección en el script de citas → shell como Cage → pista Vigenère FACE en los correos → su - → root.

## Weston

La cuenta SSH recuperada mediante la pista FTP fue Weston. Su grupo adicional era cage. La consulta sudo -l permitía ejecutar /usr/bin/bees como root, pero el script solo llamaba a wall para mostrar un mensaje. Se documenta como hallazgo revisado, no como método de explotación.

## Weston → Cage

El script spread_the_quotes.py:

1. Abría /opt/.dads_scripts/.files/.quotes y separaba sus líneas.
2. Elegía una cita al azar.
3. Ejecutaba os.system("wall " + quote).

La línea de cita se convertía así en parte de una orden interpretada por el shell. Weston podía escribir en .quotes gracias a su pertenencia al grupo cage y a los permisos del archivo. El proceso periódico ejecutaba después el script con la identidad de Cage. Una línea de prueba preparada para el laboratorio aprovechó esa concatenación y conectó la shell inversa con el listener de Parrot.

El listener se levantó en el puerto 4444. UFW de Parrot estaba bloqueando conexiones entrantes; se permitió TCP/4444 por tun0 desde la IP de la máquina. Una vez recibida la shell como Cage, se verificó la cuenta con whoami. El proceso llegó sin control de terminal, así que se usó pty.spawn antes de cambiar de usuario.

## Cage → root

Los correos de /home/cage/email_backup proporcionaron un texto cifrado y la pista FACE. Vigenère con esa clave reveló la contraseña de root. La contraseña se excluye de los archivos públicos. Tras crear una terminal interactiva, su - abrió la sesión root. id devolvió uid 0(root).

## Por qué funcionó

La vulnerabilidad no dependía de un CVE: fue una combinación de permisos de grupo y construcción insegura de órdenes. os.system inicia un shell; al concatenar texto controlado directamente después de wall, los separadores de órdenes podían ejecutar más comandos. El permiso de escritura sobre .quotes convirtió ese fallo de código en una vía de ejecución como Cage.

## Qué no fue parte de la ruta

- La enumeración de /scripts/ y /contracts/ no dio el acceso utilizado.
- /usr/bin/bees estaba permitido por sudo, pero su contenido no proporcionó la escalada.
