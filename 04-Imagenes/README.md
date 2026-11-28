# Portada técnica — LAB-020 Break Out The Cage

`LAB-020-BREAK-OUT-THE-CAGE.png` es la infografía panorámica que abre el informe del laboratorio. Presenta la identidad visual FANTASMA y reúne en una sola imagen el objetivo, el recorrido técnico, los hallazgos y las medidas defensivas.

## Información que muestra

- **Identificación:** TryHackMe, preparación eJPT, nivel Fácil, objetivo `10.64.176.37` y hostname observado `national-treasure`.
- **Seis etapas numeradas:** reconocimiento de FTP/SSH/HTTP; descarga anónima de `dad_tasks`; transformación Base64 y descifrado Vigenère; acceso SSH como Weston; abuso de la escritura grupal y de la llamada insegura `os.system` para llegar a Cage; pista de los correos, `su -` y comprobación de root.
- **Herramientas representativas:** Nmap, FTP, wget, Base64, Python, SSH, Bash y Netcat.
- **Hallazgos:** versiones de los servicios expuestos y causa técnica de la ejecución de comandos.
- **Mitigaciones:** usar argumentos separados con `subprocess`, restringir los permisos de archivos y proteger credenciales almacenadas.
- **Resultado:** acceso root confirmado durante la práctica autorizada.

La paleta ámbar y violeta, el avatar FANTASMA y la jaula abierta enlazan visualmente con la temática de la máquina. El diagrama sirve como resumen rápido; el [README principal](../README.md) y el [informe técnico](../01-Informes/INFORME-TECNICO.md) explican el procedimiento con más detalle.

La imagen no muestra contraseñas, claves recuperadas ni valores de banderas.
