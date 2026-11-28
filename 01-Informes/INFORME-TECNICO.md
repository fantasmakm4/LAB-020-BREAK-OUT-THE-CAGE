# Informe técnico — LAB-020 Break Out The Cage

## Ficha

- Plataforma: TryHackMe
- Dificultad: Fácil
- Objetivo: 10.64.176.37
- Hostname: national-treasure
- Fecha de práctica: 28-11-2026
- Resultado: acceso verificado como Cage y root
- Alcance: máquina de laboratorio asignada en TryHackMe

## Resumen ejecutivo

La entrada inicial fue FTP anónimo. El archivo dad_tasks estaba codificado en Base64 y su texto resultante tenía un cifrado Vigenère. La pista permitió recuperar la contraseña del usuario Weston, que se usó para entrar por SSH.

Weston pertenecía al grupo cage. El archivo .quotes, propiedad de Cage, era modificable por ese grupo. Un script de citas ejecutado periódicamente leía sus líneas y las concatenaba directamente a una llamada os.system de Python. Una línea preparada para el laboratorio provocó ejecución de comandos como Cage y permitió recibir una shell inversa.

La escalada final no dependió de sudo. Los correos accesibles a Cage contenían un texto cifrado y pistas sobre FACE. Al descifrar la pista, se pudo cambiar a root con su -. La identidad se verificó con id.

## Reconocimiento

El escaneo correcto fue contra 10.64.176.37. La primera prueba se hizo por error contra 10.63.176.37 y Nmap informó que el host parecía apagado. Al corregir el tercer octeto, el objetivo respondió.

Puertos observados:

- 21/tcp: FTP, vsftpd 3.0.3; acceso anónimo permitido y archivo dad_tasks visible.
- 22/tcp: SSH, OpenSSH 7.6p1 Ubuntu 4ubuntu0.3.
- 80/tcp: HTTP, Apache 2.4.29 en Ubuntu; título Nicholas Cage Stories.

La enumeración web encontró directorios como /contracts/, /images/ y /scripts/. robots.txt respondió 404. El índice de /scripts/ mostró cinco guiones de texto. Esta inspección aportó contexto, pero no fue el vector utilizado para entrar al sistema. Consulta [Reconocimiento](../02-Reconocimiento/RECONOCIMIENTO.md).

## Cadena de acceso y escalada

### 1. FTP anónimo y descifrado de la pista

Se descargó dad_tasks mediante FTP anónimo. Primero se aplicó Base64. El resultado seguía siendo texto cifrado, por lo que se usó Vigenère con la clave indicada por la pista del laboratorio: namelesstwo. El texto reveló una contraseña para Weston; el valor se mantiene fuera de este repositorio público.

Base64 solo transforma una representación; no cifra los datos. Vigenère sí mezcla cada letra con una clave repetida. Por eso fue necesario identificar y aplicar ambas capas en el orden correcto.

### 2. SSH como Weston

Con la contraseña recuperada se accedió por SSH como Weston. id mostró que el usuario también pertenecía al grupo cage. sudo -l autorizaba ejecutar /usr/bin/bees como root, pero al inspeccionar el archivo se comprobó que solo enviaba un mensaje mediante wall. Esa regla no fue la vía de escalada utilizada.

### 3. De Weston a Cage

El script /opt/.dads_scripts/spread_the_quotes.py leía /opt/.dads_scripts/.files/.quotes y escogía una línea. Después construía la orden con os.system("wall " + quote). Como el texto de la cita se agregaba sin escapar ni separar argumentos, los metacaracteres de shell de una línea podían cambiar qué orden ejecutaba el intérprete.

El archivo .quotes era cage:cage y tenía permiso de escritura para el grupo cage. Como Weston pertenecía a ese grupo, podía modificar el contenido. La práctica mostró que el script se ejecutaba periódicamente, aproximadamente cada tres minutos. Al preparar la línea de prueba y escuchar desde Parrot, se recibió una shell como Cage.

El listener necesitó permitir la entrada TCP por tun0 en UFW. La primera shell no tenía una terminal interactiva completa; python3 con pty.spawn proporcionó un pseudo-terminal para poder usar su -.

### 4. De Cage a root

En /home/cage/email_backup se encontraron correos con la pista haiinspsyanileph y referencias repetidas a FACE y a una máscara. La clave FACE permitió descifrar la contraseña de root. El valor no se publica aquí. Tras obtener un PTY, su - abrió una sesión root y id confirmó uid 0.

## Hallazgos principales

1. FTP anónimo exponía un archivo útil para recuperar credenciales.
2. La pertenencia de Weston al grupo cage daba escritura sobre un archivo usado por procesos de Cage.
3. El script concatenaba entrada controlable en una llamada a os.system.
4. Los correos accesibles a Cage revelaban una contraseña de root mediante una pista criptográfica.
5. La autorización sudo para /usr/bin/bees se verificó, pero no fue necesaria para completar la máquina.

## Recomendaciones

- Sustituir os.system por subprocess con una lista de argumentos y shell desactivado.
- No incorporar citas u otros datos controlables a una orden de shell.
- Quitar permisos de escritura de grupo sobre archivos leídos por procesos de otra cuenta.
- Ejecutar tareas periódicas con archivos y directorios propiedad de la cuenta de servicio y no modificables por usuarios no confiables.
- Deshabilitar FTP anónimo cuando no sea estrictamente necesario y retirar archivos con credenciales.
- No guardar contraseñas en correos o copias accesibles; rotar las credenciales expuestas.
- Revisar las reglas de sudo para conceder solo las operaciones imprescindibles.

## Evidencias

El registro detallado de servicios está en [nmap-inicial.txt](../02-Reconocimiento/nmap-inicial.txt). La ubicación de las banderas se conserva en las notas locales privadas; sus valores no se publican.
