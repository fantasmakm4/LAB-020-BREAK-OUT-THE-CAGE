![Infografía LAB-020 Break Out The Cage: identidad FANTASMA, TryHackMe/eJPT, seis fases desde el reconocimiento hasta root, herramientas, hallazgos y mitigaciones](04-Imagenes/LAB-020-BREAK-OUT-THE-CAGE.png)

# LAB-020 — TryHackMe: Break Out The Cage

**Notas técnicas FANTASMA para eJPT**  
**Dificultad:** Fácil · **Objetivo:** `10.64.176.37` · **Hostname:** `national-treasure` · **Estado:** completado

Laboratorio de reconocimiento y escalada local. La ruta empieza con FTP anónimo, pasa por el análisis de un archivo codificado y cifrado, obtiene acceso SSH como Weston y aprovecha permisos de grupo junto a una llamada insegura a `os.system` para llegar a Cage. Una pista encontrada en los correos permite completar el cambio a root.

> Máquina de práctica autorizada en TryHackMe. Este repositorio documenta el método y los hallazgos, sin publicar contraseñas ni valores de banderas.

## Objetivo del laboratorio

Practicar una secuencia completa de pentest de nivel inicial: identificar servicios, priorizar el acceso anónimo a FTP, interpretar capas de codificación/cifrado, revisar permisos de Linux, reconocer inyección de comandos en un script y validar el acceso final.

## Recorrido técnico

| Fase | Hallazgo y aprendizaje |
|---|---|
| Reconocimiento | Nmap encontró FTP/21 (`vsftpd 3.0.3`), SSH/22 (`OpenSSH 7.6p1`) y HTTP/80 (`Apache 2.4.29`). La IP correcta era `10.64.176.37`; el primer escaneo a `10.63.176.37` fue un error de transcripción y el host parecía apagado. |
| Enumeración web | Se revisaron la página Nicholas Cage Stories, `robots.txt` y las rutas `/contracts/`, `/images/` y `/scripts/`. Los directorios aportaron contexto, pero no fueron la vía de acceso. |
| FTP y pista | El inicio de sesión anónimo permitió descargar `dad_tasks`. Primero se decodificó Base64; después se aplicó Vigenère con la clave sugerida por el archivo. Base64 es una codificación, no un cifrado: reconocer las dos capas y su orden fue clave para recuperar el acceso de Weston. |
| Acceso SSH | La credencial recuperada permitió entrar como Weston. La revisión de `id`, `sudo -l` y los archivos del sistema mostró que Weston pertenecía al grupo `cage`. También se inspeccionó `/usr/bin/bees`: ejecutaba `wall`, pero no fue el método usado para escalar. |
| Weston → Cage | Weston podía escribir en `/opt/.dads_scripts/.files/.quotes`. Un script periódico leía ese archivo y concatenaba la cita a una llamada `os.system("wall " + quote)`. La entrada controlable se interpretaba como parte de una orden de shell, lo que permitió obtener una shell de Cage mediante la conexión inversa del laboratorio. |
| Cage → root | Los correos de Cage contenían una pista sobre una clave Vigenère. Tras descifrarla, se usó `su -` para abrir la sesión root. `id` confirmó `uid=0(root)`. |

### Cadena resumida

**FTP anónimo → Base64 → Vigenère → SSH Weston → permisos de grupo + inyección en el script → Cage → pista en correos → `su -` → root**

## Qué revisar y por qué

- **Servicios y versiones:** el escaneo priorizó los puertos comunes. FTP fue el punto de entrada porque aceptaba conexiones anónimas y exponía un archivo.
- **Contenido antes de explotar:** analizar `dad_tasks` localmente permitió entender el formato y las capas criptográficas, en vez de asumir que Base64 ocultaba la información.
- **Permisos efectivos:** `id` reveló la pertenencia de Weston al grupo Cage; `ls -l` confirmó que el grupo podía modificar `.quotes`.
- **Flujo inseguro del programa:** `os.system` entrega la cadena a un shell. Concatenar datos controlables a esa cadena hace posible alterar la orden ejecutada.
- **Prueba de privilegios:** la shell recibida confirmó Cage; después, un pseudo-terminal permitió usar `su -` y verificar root.

## Resultado y alcance

Se verificó acceso como Weston, Cage y root. La bandera de usuario estaba asociada a `/home/cage/Super_Duper_Checklist`; la evidencia final de root se encontró en `/root/email_backup/email_2`. Los valores de ambas banderas y las contraseñas se mantienen fuera de esta publicación.

La enumeración web se dejó hasta el punto necesario para documentar los directorios encontrados. FTP proporcionó la pista útil y fue la ruta que se siguió.

## Mitigaciones que se desprenden del laboratorio

1. Deshabilitar el acceso FTP anónimo cuando no sea necesario y retirar archivos que conduzcan a credenciales.
2. Eliminar permisos de escritura para grupos no confiables en archivos usados por procesos de otra cuenta.
3. Evitar `os.system` con entrada controlable; preferir `subprocess.run` con argumentos separados y sin shell.
4. Separar datos y órdenes, validar la entrada y ejecutar tareas periódicas con permisos mínimos.
5. No almacenar contraseñas en correos o archivos accesibles; rotar credenciales expuestas y limitar las reglas de `sudo`.

## Documentación del repositorio

- [Informe técnico completo](01-Informes/INFORME-TECNICO.md)
- [Reconocimiento y enumeración](02-Reconocimiento/RECONOCIMIENTO.md)
- [Cadena de explotación y escalada](03-Explotacion/EXPLOTACION-Y-ESCALADA.md)
- [Comandos explicados](06-Comandos/COMANDOS.md)
- [Hallazgos públicos](05-Evidencias/publico/hallazgos.md)
- [Portada del laboratorio](04-Imagenes/LAB-020-BREAK-OUT-THE-CAGE.png)

## Publicación responsable

Las notas describen una máquina de TryHackMe asignada para práctica. No se publican contraseñas, banderas, el archivo original `dad_tasks` ni el contenido modificado de `.quotes`. Las evidencias privadas permanecen fuera del control de versiones.
