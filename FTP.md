# FTP

## Arqitectura y requerimentos de FTP
1. Servidor: Instancia Linux CentOS Stream 10 ejecutando el demonio vsftpd configurado en modo pasivo
2. Cliente: Estación de trabajo ejecutando cliente FTP (FileZilla/MobaXterm)
3. Interacción de Red: Conexión de control sobre el puerto TCP 21 y canal de datos delimitado en el rango pasivo TCP 30000-31000.
4. Almacenamiento: Directorio personal del usuario aislado mediante enjaulamiento (chroot).
## Requisitos de Infraestructura
1. CentOS Stream 10
2. Paquetes requeridos
   - vsftpd
   - firewalld
   - policycoreutils-python-utils

