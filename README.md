![Portada LAB-020 Break Out The Cage](04-Imagenes/LAB-020-BREAK-OUT-THE-CAGE.png)

# LAB-020 — Break Out The Cage

**Plataforma:** TryHackMe · **Dificultad:** Fácil · **Objetivo:** 10.64.176.37  
**Hostname observado:** national-treasure · **Estado:** laboratorio completado

## Objetivo

Enumerar los servicios del objetivo, recuperar una pista por FTP anónimo, obtener acceso como Weston y seguir la cadena de escalada hasta verificar una sesión root.

## Resumen del recorrido

- Nmap identificó FTP (21/tcp), SSH (22/tcp) y HTTP (80/tcp).
- FTP anónimo permitió descargar dad_tasks. El contenido estaba codificado en Base64 y después cifrado con Vigenère.
- La pista permitió iniciar sesión por SSH como Weston.
- Weston pertenecía al grupo cage y podía modificar el archivo .quotes usado por un script periódico.
- El script unía una cita con el comando wall mediante os.system; la concatenación permitía ejecutar un comando y abrir una shell como Cage.
- Una pista de los correos de Cage indicó la clave Vigenère FACE. Después de mejorar la terminal con PTY, se inició sesión como root con su -.
- El acceso root se confirmó con id.

## Estructura

- 01-Informes/: informe técnico completo.
- 02-Reconocimiento/: resultados Nmap y enumeración web/FTP.
- 03-Explotacion/: cadena de acceso y escalada.
- 04-Imagenes/: portada del laboratorio.
- 05-Evidencias/publico/: hallazgos resumidos y no sensibles.
- 05-Evidencias/privado/: reservado para evidencias locales; su contenido está excluido de Git.
- 06-Comandos/: comandos de referencia, con valores sensibles omitidos.

## Publicación segura

Este repositorio es público. Se omiten las contraseñas, los valores de las banderas, la copia de dad_tasks y el contenido de .quotes. Las rutas y los pasos descritos sirven para documentar el laboratorio sin publicar secretos reutilizables. El objetivo era una máquina autorizada de TryHackMe.
