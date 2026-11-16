# FTP

## 1 Arqitectura y requerimentos de FTP
1. Servidor: Instancia Linux CentOS Stream 10 ejecutando el demonio vsftpd configurado en modo pasivo
2. Cliente: Estación de trabajo ejecutando cliente FTP (FileZilla/MobaXterm)
3. Interacción de Red: Conexión de control sobre el puerto TCP 21 y canal de datos delimitado en el rango pasivo TCP 30000-31000.
4. Almacenamiento: Directorio personal del usuario aislado mediante enjaulamiento (chroot).

## Requisitos de Infraestructura
**1. CentOS Stream 10**
**2. Paquetes requeridos**
    - vsftpd
    - firewalld
    - policycoreutils-python-utils

**3. Crear cuenta de usuario:** Usuario dedicado (kherftp / henry_ftp) configurado con la shell restringida /sbin/nologin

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
4. Se modifica /etc/vsftpd/vsftpd.conf con nano para asegurar la transferencia pasiva, la restricción de usuarios y la prevención de demoras por DNS

 **Desactivar acceso anónimo y habilitar acceso local**

- anonymous_enable=NO
- local_enable=YES
- write_enable=YES

-**Enjaulamiento (chroot) de usuarios en su directorio raíz**

- chroot_local_user=YES
- allow_writeable_chroot=YES
- **choroot_list_enable=YES**

-**Rango de puertos pasivos**
- pasv_min_port=30000
- pasv_max_port=31000

-**#Desactivar búsqueda inversa de DNS **
- reverse_lookup_enable=NO

**5. Se crea el usuario del servicio sin acceso directo a la consola del servidor:**
- sudo useradd -s /sbin/nologin kherftp
- sudo passwd kherftp

**6. Se registran las shells restringidas en el archivo de autenticación del sistema:**
- echo "/sbin/nologin" | sudo tee -a /etc/shells
- echo "/usr/sbin/nologin" | sudo tee -a /etc/shells

# 03. Aseguramiento Seguridad SELinux/Firewall
**1. Se autoriza el servicio FTP y el rango de puertos pasivos en el cortafuegos del sistema:**
- sudo firewall-cmd --permanent --add-service=ftp
- sudo firewall-cmd --permanent --add-port=30000-31000/tcp
- sudo firewall-cmd --reload
**2. Se habilita la política de SELinux para permitir operaciones de lectura/escritura en los directorios asignados:**
- sudo setsebool -P ftpd_full_access 1
**3. Se reanuda el servicio para aplicar la totalidad de los cambios:**
- sudo systemctl restart vsftpd

# 04. Pruebas de Aceptación y Troubleshooting

**1. Conexión y Autenticación:**
- Desde FileZilla o MobaXterm se ingresa la IP del servidor (10.21.165.23 / 10.94.38.119), el usuario (kherftp / henry_ftp) y el puerto 21.

    - El siguiente ejemplo es solo una representación de como debería mostrar el resultado de validación y el resultado esperado:
<img width="962" height="676" alt="image" src="https://github.com/user-attachments/assets/e9c6c180-b896-410a-a26b-6feb1eebacff" />
   
 - **Resultado esperado:** Respuesta 220 (vsFTPd 3.0.5) seguida de 230 Login successful.

**2. Aislamiento enjaulado (chroot):**

- Intentar la navegación a directorios superiores (cd /etc o cd /var).

- **Resultado Esperado:** El usuario permanece bloqueado en su directorio raíz /home/<usuario>.

**3. Prueba de Transferencia (Modo Pasivo):**

- Subida y descarga de archivos de prueba mediante el cliente gráfico.

- **Resultado Esperado:** Apertura exitosa del canal de datos pasivo entre los puertos 30000 y 31000 sin demoras ni interrupciones.

# Troubleshooting

1. **Error**: 500 OOPS: could not read chroot() list file:/etc/vsftpd/chroot_list

 - **Causa:** vsftpd requiere el archivo de lista de excepciones al estar la opción chroot_list_enable=YES activa sin que exista el archivo en el sistema.

 - **Solución:** Desactivar la directiva en /etc/vsftpd/vsftpd.conf comentando la línea (#chroot_list_enable=YES) o crear el archivo vacío mediante sudo touch /etc/vsftpd/chroot_list, seguido de sudo systemctl restart vsftpd.

2. **Fallo de Autenticación PAM** (pam_shells: User has an invalid shell '/sbin/nologin')

- **Causa:** El módulo de seguridad PAM valida la shell del usuario contra /etc/shells. Si no está incluida o difiere del enlace simbólico (/usr/sbin/nologin), la contraseña es rechazada.

-  **Solución:** Registrar ambas rutas en el sistema (echo "/sbin/nologin" | sudo tee -a /etc/shells y echo "/usr/sbin/nologin" | sudo tee -a /etc/shells) y actualizar la cuenta con sudo usermod -s /usr/sbin/nologin <usuario>.

**3.**Tiempo de espera agotado (Timeout de 20 segundos) tras la contraseña o bloqueo de escritura****

- **Causa:** Consultas inversas de DNS (rDNS) fallidas hacia el cliente en redes locales o restricciones en las políticas de SELinux para la transferencia de archivos.

- **Solución:** reverse_lookup_enable=NO 

en /etc/vsftpd/vsftpd.conf, **ejecutar** sudo setsebool -P ftpd_full_access 1 para SELinux y **reiniciar el demonio** con sudo systemctl restart vsftpd.