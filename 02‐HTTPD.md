## Documentación técnica del servidor web

**Servicio:** Servidor web HTTP.  
**Software:** Apache HTTP Server.  
**Nombre del servicio:** `httpd`.  
**Sistema operativo:** CentOS Stream 10.  
**Hostname:** `srv-calle`.  
**Usuario:** `jcalle`.  
**Dirección IP:** `192.168.101.38`.  
**Dominio de acceso:** `web.calle.lab`.  
**Puerto:** TCP 80.  
**Modalidad:** Individual.  
**Estudiante:** Jordy Rolando Calle Calderón.

---

# 01. Arquitectura y Requisitos

## 1.1. Descripción del servicio HTTPD

Apache HTTP Server es un servidor web que permite publicar y ofrecer contenido mediante el protocolo HTTP.

En esta infraestructura se instaló y configuró Apache HTTP Server en CentOS Stream 10, utilizando el servicio `httpd` para atender las solicitudes de los clientes de la red local.

El servidor web se encuentra alojado en el equipo `srv-calle`, con dirección IP `192.168.101.38`. Su acceso desde el cliente Windows se realiza mediante el nombre de dominio `web.calle.lab`, previamente configurado en el servidor DNS BIND.

De acuerdo con la modalidad individual del examen, se conservó la página original de prueba de Apache, incorporando únicamente la identificación del estudiante y el logotipo institucional de la Universidad de Cuenca.

## 1.2. Parámetros de funcionamiento

| Parámetro | Configuración |
|---|---|
| Servidor | srv-calle |
| Sistema operativo | CentOS Stream 10 |
| Dirección IP | 192.168.101.38 |
| Servicio | httpd |
| Software | Apache HTTP Server |
| Protocolo | HTTP |
| Puerto | TCP 80 |
| Dominio | web.calle.lab |
| Directorio web | `/var/www/html/` |
| Página principal | `index.html` |

## 1.3. Archivos y directorios utilizados

Los principales archivos y directorios relacionados con el servicio son:

| Archivo o directorio | Función |
|---|---|
| `/etc/httpd/conf/httpd.conf` | Configuración principal de Apache |
| `/var/www/html/index.html` | Página principal publicada |
| `/var/www/html/logo-ucuenca.jpg` | Logotipo institucional |
| `/root/backups_interciclo/` | Directorio de respaldos |
| `/usr/share/testpage/index.html` | Página original de prueba proporcionada por CentOS |

---

# 02. Despliegue y Configuración

## 2.1. Instalación y habilitación del servicio

Se instaló Apache HTTP Server desde los repositorios oficiales de CentOS Stream 10 y se configuró mediante `systemd` para iniciar automáticamente con el sistema.

**Comandos de instalación y administración:**

```bash
sudo dnf install httpd -y
sudo systemctl enable --now httpd
sudo systemctl status httpd
```

## 2.2. Gestión de respaldos

Antes de modificar los archivos correspondientes al servidor web, se generaron copias de seguridad dentro del directorio `/root/backups_interciclo/`.

Entre los respaldos relacionados con Apache se encuentran:

- `httpd.conf.bak`
- `index.html.eNova.bak`
- `index.html.apache-original.bak.<fecha>`

Estas copias permiten conservar versiones anteriores de la configuración y de la página principal, facilitando su recuperación cuando sea necesario.

## 2.3. Configuración de la página principal

Para cumplir con los requerimientos de la modalidad individual, se recuperó la página de prueba original de CentOS, proporcionada por el paquete `centos-logos-httpd`.

La página original se encuentra en:

```text
/usr/share/testpage/index.html
```

Se copió al directorio web de Apache:

```bash
sudo cp -f /usr/share/testpage/index.html /var/www/html/index.html
```

Posteriormente, se incorporaron los datos de identificación del estudiante y el logotipo institucional, manteniendo el diseño, la estructura y el contenido original de la página de prueba.

Los datos incorporados fueron:

- **Estudiante:** Jordy Rolando Calle Calderón.
- **Institución:** Universidad de Cuenca.
- **Servidor:** srv-calle.
- **Sistema operativo:** CentOS Stream 10.

El logotipo institucional se almacenó en:

```text
/var/www/html/logo-ucuenca.jpg
```

También se restauraron los contextos de seguridad de los archivos publicados:

```bash
sudo restorecon -v /var/www/html/index.html
sudo restorecon -v /var/www/html/logo-ucuenca.jpg
```

## 2.4. Configuración del nombre del servidor

Se estableció el nombre del servidor web mediante la directiva `ServerName` en la configuración de Apache.

La directiva configurada fue:

```apache
ServerName www.calle.lab
```

El acceso al servidor desde el cliente se realiza mediante el nombre DNS `web.calle.lab`, que apunta a la dirección IP `192.168.101.38`.

---

# 03. Aseguramiento de Seguridad SELinux/Firewall

## 3.1. Configuración de Firewalld

Se verificó que Firewalld permitiera el tráfico HTTP necesario para acceder al servidor web desde la red local.

Apache utiliza el puerto TCP 80 para atender las solicitudes HTTP.

**Comandos de comprobación:**

```bash
sudo firewall-cmd --query-service=http
sudo firewall-cmd --list-all
```

La regla del servicio HTTP permite que los clientes puedan establecer conexiones con el servidor web.

## 3.2. Seguridad mediante SELinux

Se mantuvo SELinux habilitado en modo `Enforcing`, sin desactivar los mecanismos de protección del sistema.

Los archivos publicados por Apache deben contar con un contexto de seguridad apropiado para que el servicio pueda acceder a ellos. Se utilizó `restorecon` para restaurar las etiquetas de seguridad y `ls -lZ` para verificar su asignación:

```bash
getenforce
sudo restorecon -v /var/www/html/index.html
sudo restorecon -v /var/www/html/logo-ucuenca.jpg
ls -lZ /var/www/html/
```

El tipo de contexto utilizado para el contenido web es:

```text
httpd_sys_content_t
```

La revisión de los contextos permite comprobar que Apache tenga acceso al contenido publicado respetando las políticas de seguridad de SELinux.

---

# 04. Pruebas de Aceptación y Troubleshooting

## 4.1. Verificación del servicio desde CentOS

Se comprobó que Apache estuviera activo y que su configuración no presentara errores de sintaxis.

Se utilizaron los siguientes comandos:

**Comprobación del estado del servicio:**

```bash
systemctl is-active httpd
```

Resultado obtenido:

```text
active
```

**Validación de la configuración:**

```bash
sudo apachectl configtest
```

Resultado obtenido:

```text
Syntax OK
```

**Comprobación de la respuesta HTTP local:**

```bash
curl -I http://localhost
```

La respuesta HTTP permitió verificar que el servidor atendía correctamente las solicitudes locales.

<img width="716" height="359" alt="02_Apache_Completo02" src="https://github.com/user-attachments/assets/139cd787-652d-4e0c-8eb2-a298fa50d528" />


*Figura 1. Comprobación del estado de Apache, validación de la configuración y respuesta HTTP desde el servidor CentOS Stream 10.*

## 4.2. Acceso al servidor web desde Windows

Se realizó una prueba desde el navegador del equipo cliente Windows utilizando el nombre de dominio:

```text
[http://web.calle.lab/](http://web.calle.lab/)
```

Mediante esta prueba se comprobó el funcionamiento conjunto de los servicios DNS y HTTPD.

El navegador mostró correctamente la página original de prueba de Apache, junto con la identificación del estudiante y el logotipo de la Universidad de Cuenca.


<img width="1366" height="768" alt="08_Apache_HTTPD" src="https://github.com/user-attachments/assets/bb899419-6a9f-4ba0-9f02-b699ee8a6307" />


*Figura 2. Acceso desde Windows a la página de prueba de Apache mediante el dominio web.calle.lab.*

## 4.3. Incidente encontrado y solución aplicada

### Incidente: ubicación incorrecta del archivo original de Apache

Durante la recuperación de la página de prueba se intentó consultar inicialmente una ruta que no existía:

```text
/usr/share/httpd/testpage/index.html
```

Esto produjo un mensaje indicando que el archivo no podía encontrarse.

Para identificar la ubicación real del archivo se utilizó:

```bash
sudo readlink -f /usr/share/httpd/noindex/index.html
```

El resultado permitió identificar la ubicación correcta:

```text
/usr/share/testpage/index.html
```

Se comprobó que el archivo pertenecía al paquete:

```text
centos-logos-httpd
```

**Solución aplicada:**

Se utilizó el archivo original de CentOS para restaurar la página principal de Apache:

```bash
sudo cp -f /usr/share/testpage/index.html /var/www/html/index.html
```

Después se incorporó únicamente la identificación institucional y se restauraron los contextos SELinux.

Con este procedimiento se conservó el diseño original de la página de prueba, cumpliendo el requerimiento de la modalidad individual.

## 4.4. Resultados del servicio HTTPD

La implementación del servicio Apache permitió publicar la página de prueba original de CentOS Stream 10 y proporcionar acceso mediante el dominio `web.calle.lab`.

Las verificaciones realizadas demostraron que el servicio se encontraba activo, que la configuración era válida y que el servidor respondía correctamente a las solicitudes HTTP.

Finalmente, desde el cliente Windows se comprobó el acceso mediante el navegador, verificando la integración entre el servicio DNS y el servidor web.