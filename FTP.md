# FTP

## 1 Arqitectura y requerimentos de FTP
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

3. Crear cuenta de usuario: Usuario dedicado (kherftp / henry_ftp) configurado con la shell restringida /sbin/nologin

## Matriz de Puertos y Servicios (Firewalld / SELinux)
| Servicio | Puerto | Dirección | Estado Firewall | Acción |
|---|---|---|---|---|
| FTP Control | 21/TCP | Entrada | Permitido (service=ftp) | Permitido conexión al demonio vsftpd |
| FTP Pasivo | 30000-31000/TCP | Entrada | Permitido (port=30000-31000/tcp) | Conexiones pasivas de transferencia|
| Acceso a Archivos| N/A | Local | N/A |  ftpd_full_access activado (1)|

## 2 Despliegue y Configuración
1. Se instala el paquete del servidor FTP:
  - sudo dnf install -y vsftpd
2. Se habilita el inicio automático del servicio y se arranca el demonio:
 - sudo systemctl enable --now vsftpd
3. Se respalda el archivo original de configuración:
 - sudo cp /etc/vsftpd/vsftpd.conf /etc/vsftpd/vsftpd.conf.bak
4. Se modifica /etc/vsftpd/vsftpd.conf con nano para asegurar la transferencia pasiva, la restricción de usuarios y la prevención de demoras por DNS:
 # Desactivar acceso anónimo y habilitar acceso local
- anonymous_enable=NO
- local_enable=YES
- write_enable=YES
**Enjaulamiento (chroot) de usuarios en su directorio raíz**

