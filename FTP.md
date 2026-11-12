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

3. Crear cuenta de usuario: Usuario dedicado (kherftp / henry_ftp) configurado con la shell restringida /sbin/nologin

## Matriz de Puertos y Servicios (Firewalld / SELinux)
| Servicio | Puerto | Dirección | Estado Firewall | Regla SELinux |
|---|---|---|---|---|
| FTP Control | 21/TCP | Entrada | Permitido | Permitido (service=ftp) |
| FTP Pasivo | 30000-31000/TCP | Entrada | Permitido | Permitido (port=30000-31000/tcp) |
| Acceso a Archivos| N/A | Local | Permitido | N/A |

