# Hallazgos verificables

- Host confirmado: 10.64.176.37, hostname national-treasure.
- Nmap: FTP/21, SSH/22 y HTTP/80 abiertos.
- FTP anónimo: dad_tasks, 396 bytes.
- HTTP: Apache 2.4.29; robots.txt devolvió 404; /scripts/ y /contracts/ mostraron listados.
- Weston: miembro del grupo cage.
- /opt/.dads_scripts/.files/.quotes: cage:cage, con escritura concedida al grupo.
- spread_the_quotes.py: construía una llamada a wall mediante os.system y concatenación de la cita.
- Se recibió una shell de Cage por la conexión inversa del laboratorio.
- La sesión final fue confirmada como root con id.

No se incluyen contraseñas, valores de banderas ni copias de los archivos del objetivo.
