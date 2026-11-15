# NTP
## Arquitectura y requisitos
### Arquitectura
* Servidor Linux CentOS ejecutando el servicio 
* Clientes equipos en la red local 
* Direccionamiento IP: IP estática configurada en la interfaz del servidor
* Protocolos NTP sobre la capa de transporte UDP

### Requisitos
* Sistema Operativo base, para este caso CentOS Stream 10
* Paquetes necesarios:
    * Chrony 
    * Firewalld
* Archivo de configuración `/etc/chrony.conf`
* Usuario con permisos de administrador

### Requisitos de red
* Matriz de puertos y Firewall

| Servicio | Protocolo | Puerto / Servicio | Dirección | Comando de Apertura |
| :--- | :--- | :--- | :--- | :--- |
| NTP (Chrony) | UDP | 123 / `ntp` | Entrada (Ingress) | `sudo firewall-cmd --add-service=ntp --permanent && sudo firewall-cmd --reload` |

## Despliegue y configuración del servicio NTP
* Se crea una copia de seguridad del archivo de configuración en su ruta `/etc/chrony.conf`, con el comando `sudo cp /etc/chrony.conf /etc/chrony.conf.bak`
* Se configura el servicio modificando el archivo de configuración `/etc/chrony.conf`, con el comando `sudo nano /etc/chrony.conf`
    * Se añade la subred local para permitir la conexión mediante IP con la línea `allow 10.21.165.0/23`, en este caso esa es la subred local pero depende de la red del usuario.
    * Se guarda la configuración con la combinación de teclas `Ctrl + O`, `Enter` y se sale del editor con la combinación `Ctrl + X`
* Se reinicia el servicio con el comando `sudo systemctl restart chronyd`
* Se activa el inicio del servicio con el inicio del servidor con el comando `sudo systemctl enble chronyd`

## Aseguramiento y Seguridad en SELinux y Firewall

### Firewall
* Se agrega de forma permanente el servicio a las reglas del firewall `sudo firewall-cmd --add-service=ntp --permanent`, esta regla habilita el puerto 123 que usa este servicio

### SELinux
* El demonio `chronyd` se ejecuta por defecto bajo el dominio restringido `chronyd_t.` Al utilizar las rutas del sistema y el puerto predeterminado (UDP 123), no se requiere alterar políticas ni booleanos de SELinux.

## Pruebas de Aceptación y Troubleshooting
### Conexión en Windows 
* Presionar `Win + R` y escribir `timedate.cpl`
* Ir a la pestaña `Hora de Internet` y hacer clic en `Cambiar Configuración`
* Marcar la casilla "Sicronizar con un servidor de horario de Internet"
* En el cuadro "Servidor" borrar lo que haya y escribir la **IP del servidor CentOS**
* Hacer clic en `Actualizar ahora` y luego en `Aceptar` 
* Debe salir como respuesta que la conexión fue exitosa como se ve en el ejemplo
<img width="510" height="617" alt="image" src="https://github.com/user-attachments/assets/bd277988-4d29-414d-978c-3c5f2bdce0f6" />

### Comprobación de la conexión 
* En el servidor CentOS se ejecuta el comando `chronyc clients`, se debería visualizar un listado de los clientes conectados, como se ve en el ejemplo
<img width="813" height="143" alt="image" src="https://github.com/user-attachments/assets/0f18b525-ff0b-4fc6-bd4b-d6f2c8095c7e" />

## Contingencia a posibles errores
* El cliente Windows muestra el error "The computer did not resync because no time data was available".
    * Causa: El servidor CentOS no tiene acceso a Internet y le falta la directiva de estrato local.
    * Solución: Añadir `local stratum 10` en `/etc/chrony.conf` en CentOS y reiniciar el servicio con `sudo systemctl restart chronyd`
* Tiempo de espera agotado
    * Causa: El puerto UDP 123 está bloqueado por `firewalld` en el servidor CentOS.
    * Solución: Ejecutar `sudo firewall-cmd --add-service=ntp --permanent` seguido de `sudo firewall-cmd --reload`.
* El reloj del servidor presenta un desfase (drift) superior a 1000 segundos y no se ajusta automáticamente.
    * Causa: Chrony evita realizar saltos de tiempo drásticos por defecto si el margen de error es excesivo.
    * Solución: Forzar la corrección inmediata en CentOS ejecutando `chronyc makestep`.

