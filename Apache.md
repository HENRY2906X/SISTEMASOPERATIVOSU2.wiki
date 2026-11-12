# Servidor de página web http con Apache

## Arquitectura y requisitos

### Arquitectura

* Servidor Linux CentOS ejecutando el demonio httpd
* Cliente navegador web con http
* Direccionamiento IP, IP estática configurada en la interfaz del servidor


### Requisitos

* Sistema Operativo base, para este servicio usaremos CentOS Stream 10
* Paquetes necesarios
    * Http y http-tools
    * firewall-cmd
* Directorio de Raíz Web: `/var/www/html`
* Ruta correspondiente a páginas predeterminadas como `/usr/share/httpd/noindex/`
* Usuario con permisos de administración delegados.

### Requisitos de red

* Puertos de red en enlistados en las reglas del firewall: 80/tcp y 443/tcp

## Despliegue y configuración del servicio

### Activación de servicio

1. Se activa el inicio del servicio con el inicio de la máquina con el comando `sudo systemctl enable httpd`
2. Se inicia el servicio con el comando `sudo systemctl start httpd`

### Personalización de la página predeterminada de Apache

1. Se crea una copia de seguridad de la página predeterminada de Apache que se encuentra en la dirección `/usr/share/httpd/noindex/index.html` con el comando `sudo cp /usr/share/httpd/noindex/index.html /usr/share/httpd/noindex/index.html.bak`
2. Se edita por bloques con el comando `sudo nano /usr/share/httpd/noindex/index.html` se recomienda agregar el nombre del editor y cambiar la imagen
    1. Para editar la imagen del logo se edita la línea donde se encuentra la imagen en formato Base64 y se coloca "/image", se agrega la imagen a la ruta `/var/www/html/image`
    2. Se otorgan permisos globales de lectura para el uso de la imagen con el comando `sudo chmod 644 /usr/share/httpd/noindex/image`

## Aseguramiento Seguridad SELinux/Firewall

### Configuración del Firewall y SELinux

1. Se da permiso en el firewall de forma permanente con el comando `sudo firewall-cmd --add-service=http --permanent`
2. Se recarga el servicio del firewall para activar la regla con el comando `sudo firewall-cmd --reload`
3. Se asigna el contexto de seguridad HTTP adecuado a los recursos ubicados en la raíz web con el comando `sudo chcon -R -t httpd_sys_content_t /var/www/html/`
 
## Pruebas de Aceptación y Troubleshooting

### Casos de Prueba y Validación

* Se observa la pagina funcionando con la IP del servidor y con la personalización realizada
<img width="1845" height="1035" alt="image" src="https://github.com/user-attachments/assets/a5eb0c04-ee55-484d-8f55-51095607f922" />

### Contingencia a posibles errores

* Error 403:
    * Causa: El contexto de seguridad de SELinux en los archivos copiados es incorrecto o faltan permisos de lectura a nivel de sistema de archivos.
    * Posible solución: Asignar el tipo de contexto correcto con ``sudo chcon -t httpd_sys_content_t /ruta/al/archivo`` y corregir permisos con ``sudo chmod 644 /ruta/al/archivo``.
* Incapacidad de conexión remota desde clientes (Tiempo de espera agotado):
    * Causa: El servicio http no está permitido dentro de la zona activa de ``firewalld``.
    * Solución: Ejecutar ``sudo firewall-cmd --add-service=http --permanent && sudo firewall-cmd --reload`` y comprobar las reglas con ``sudo firewall-cmd --list-all``.