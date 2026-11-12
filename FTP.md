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

##2 Despliegue y Configuración
1. Se instala el paquete del servidor FTP:
  - sudo dnf install -y vsftpd
2. Se habilita el inicio automático del servicio y se arranca el demonio:
 - sudo systemctl enable --now vsftpd
3. Se respalda el archivo original de configuración:
 - sudo cp /etc/vsftpd/vsftpd.conf /etc/vsftpd/vsftpd.conf.bak
4. Se modifica /etc/vsftpd/vsftpd.conf con nano para asegurar la transferencia pasiva, la restricción de usuarios y la prevención de demoras por DNS:
 ## Desactivar acceso anónimo y habilitar acceso local
anonymous_enable=NO
local_enable=YES
write_enable=YES

# Enjaulamiento (chroot) de usuarios en su directorio raíz
chroot_local_user=YES
allow_writeable_chroot=YES
#chroot_list_enable=YES

# Rango de puertos pasivos
pasv_min_port=30000
pasv_max_port=31000

# Desactivar búsqueda inversa de DNS (evita timeouts)
reverse_lookup_enable=NO