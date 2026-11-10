# Servidor de página web http con Apache

## Activación de servicio

1. Se activa el inicio del servicio con el inicio de la máquina con el comando `sudo systemctl enable httpd`
2. Se inicia el servicio con el comando `sudo systemctl start httpd`
3. Se da permiso en el firewall de forma permanente con el comando `sudo firewall-cmd --add-service=http --permanent`

## Edición de la página predeterminada de Apache

1. Se crea una copia de seguridad de la página predeterminada de Apache que se encuentra en la dirección `/usr/share/httpd/noindex/index.html` con el comando `sudo cp /usr/share/httpd/noindex/index.html /usr/share/httpd/noindex/index.html.bak`
2. Se edita por bloques con el comando `sudo nano /usr/share/httpd/noindex/index.html` se recomienda agregar el nombre del editor y cambiar la imagen
    1. Para editar la imagen del logo se edita la línea donde se encuentra la imagen en formato Base64 y se coloca "/image", se agrega la imagen a la ruta `/var/www/html/image`
    2. Se otorgan permisos globales de lectura para el uso de la imagen con el comando `sudo chmod 644 /usr/share/httpd/noindex/image`