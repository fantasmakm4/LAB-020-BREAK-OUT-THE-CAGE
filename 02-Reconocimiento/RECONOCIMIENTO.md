# Reconocimiento — LAB-020

## Objetivo confirmado

- IP: 10.64.176.37
- Hostname tras SSH: national-treasure
- Plataforma: TryHackMe

## Nmap

Comando usado:

~~~bash
nmap --top-ports 100 -sV -sC -oN nmap-top100.txt 10.64.176.37
~~~

Resultados mostrados por Nmap:

| Puerto | Estado | Servicio y versión |
|---|---|---|
| 21/tcp | open | FTP, vsftpd 3.0.3; FTP anónimo permitido |
| 22/tcp | open | SSH, OpenSSH 7.6p1 Ubuntu 4ubuntu0.3 |
| 80/tcp | open | HTTP, Apache 2.4.29 (Ubuntu) |

Los otros 97 puertos del conjunto top-100 aparecieron cerrados. La salida informaba una latencia de 0,15 segundos. El archivo dad_tasks tenía 396 bytes y era visible en el listado FTP anónimo.

## Precisión de la dirección

Una prueba inicial se lanzó a 10.63.176.37 y Nmap indicó que el host parecía apagado. La dirección correcta de la máquina era 10.64.176.37; al usarla, el host respondió. Verifica la IP asignada en la VPN antes de repetir un escaneo.

## FTP

Se confirmó que la sesión anónima podía iniciar sesión. El servidor exponía dad_tasks. El archivo se descargó y se analizó localmente; no se publica porque contiene una pista que lleva a una credencial.

## HTTP

El título de la página era Nicholas Cage Stories. robots.txt devolvió 404. Gobuster encontró:

- /contracts/
- /html/
- /images/
- /scripts/
- index.html

También aparecieron respuestas 403 para archivos .ht* y server-status. El índice de /contracts/ listaba FolderNotInUse, un archivo vacío. El índice de /scripts/ listaba cinco guiones de texto: CowardlyGoblin, ForgetfulThug, MeanLion, SelfishGhost y TactlessTiger.

La inspección web se detuvo al encontrar que FTP ofrecía el archivo relevante. La web sirvió como contexto de la máquina; no fue necesaria para obtener acceso.
