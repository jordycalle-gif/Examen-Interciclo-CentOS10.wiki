# 00 - Entorno Base

## Documentación técnica de la infraestructura

**Examen práctico de interciclo:** Infraestructura de Servicios de Red en Linux (DNS, HTTPD y Acceso Remoto Seguro).

**Asignatura:** S01  
**Modalidad:** Individual  
**Estudiante:** Jordy Rolando Calle Calderón  
**Sistema operativo:** CentOS Stream 10  
**Entorno de virtualización:** Oracle VirtualBox  
**Hostname:** `srv-calle`  
**Usuario del servidor:** `jcalle`  
**Dirección IP del servidor:** `192.168.101.38`  
**Dirección IP del cliente:** `192.168.101.40`  
**Dominio del laboratorio:** `calle.lab`

---

# 01. Arquitectura y Requisitos

## 1.1. Descripción general de la infraestructura

Para el desarrollo del examen práctico se implementó un entorno de infraestructura de servicios de red utilizando una máquina virtual con CentOS Stream 10, ejecutada mediante Oracle VirtualBox.

El servidor, identificado mediante el hostname `srv-calle`, proporciona los servicios necesarios para el funcionamiento de la infraestructura: resolución de nombres mediante DNS (BIND), publicación de páginas mediante HTTPD (Apache) y administración remota segura mediante SSH.

Se utilizó un equipo con Windows como cliente para comprobar la conectividad con el servidor, la resolución de nombres del dominio `calle.lab`, el acceso al sitio web y la conexión remota SSH.

La infraestructura se organizó de manera que los servicios puedan identificarse y utilizarse mediante nombres de dominio, en lugar de depender únicamente de direcciones IP.

## 1.2. Identificación del sistema operativo

El servidor utiliza CentOS Stream 10 como sistema operativo. Esta distribución proporciona el entorno Linux necesario para instalar, configurar, administrar y asegurar los servicios de red solicitados en el examen.

**Comando de identificación:**

```bash
cat /etc/centos-release
```

<img width="1366" height="768" alt="01_CentOS_Stream_10" src="https://github.com/user-attachments/assets/6ef8f79e-453d-42eb-ab4c-6db73e2c3e78" />


*Figura 1. Identificación de la distribución CentOS Stream 10 utilizada como servidor.*

## 1.3. Identificación del servidor

Se estableció el nombre de equipo `srv-calle`, con el propósito de identificar claramente el nodo dentro de la infraestructura. El usuario administrativo utilizado para las actividades de configuración es `jcalle`.

**Comandos de comprobación:**

```bash
whoami
hostname
hostnamectl --static
```
<img width="1366" height="768" alt="02_Hostname" src="https://github.com/user-attachments/assets/905f7230-fc09-4964-ae8e-4cec2f5200d2" />



*Figura 2. Verificación del usuario y del hostname asignado al servidor.*

## 1.4. Direccionamiento y arquitectura de red

El servidor utiliza la dirección IPv4 `192.168.101.38/24`, asignada a la interfaz de red `enp0s3`. El equipo Windows funciona como cliente de la infraestructura y utiliza la dirección `192.168.101.40`.

La comunicación entre ambos equipos permite realizar las pruebas de conectividad y acceder a los servicios de red implementados.

| Elemento | Configuración |
|---|---|
| Nombre del servidor | srv-calle |
| Sistema operativo | CentOS Stream 10 |
| Estudiante | Jordy Rolando Calle Calderón |
| Usuario | jcalle |
| Interfaz de red | enp0s3 |
| Dirección IP del servidor | 192.168.101.38 |
| Máscara de red | 255.255.255.0 (/24) |
| Puerta de enlace | 192.168.101.1 |
| Equipo cliente | Windows |
| Dirección IP del cliente | 192.168.101.40 |
| Dominio del laboratorio | calle.lab |

**Comando de comprobación:**

```bash
ip -4 -br addr show enp0s3
```

<img width="1366" height="768" alt="03_IP_Servidor" src="https://github.com/user-attachments/assets/6e00b830-d544-4a2e-a79b-16325a3f6ee6" />


*Figura 3. Verificación de la dirección IPv4 asignada a la interfaz de red del servidor.*

## 1.5. Servicios y puertos de comunicación

La infraestructura integra tres servicios principales para proporcionar resolución de nombres, publicación web y acceso remoto seguro.

| Servicio | Software | Puerto | Protocolo |
|---|---|---:|---|
| DNS | BIND (named) | 53 | TCP/UDP |
| HTTP | Apache (httpd) | 80 | TCP |
| SSH | OpenSSH Server (sshd) | 2222 | TCP |

Los paquetes principales relacionados con la infraestructura son BIND, BIND Utilities, Apache HTTP Server y OpenSSH Server. Para la administración de la seguridad del sistema se utilizan Firewalld y SELinux.

## 1.6. Archivos y directorios de configuración

Se identificaron las siguientes rutas principales para la administración de los servicios:

| Elemento | Ruta |
|---|---|
| Configuración general de DNS | `/etc/named.conf` |
| Archivo de zona DNS | `/var/named/calle.lab.zone` |
| Configuración de Apache | `/etc/httpd/conf/httpd.conf` |
| Página principal del servidor web | `/var/www/html/index.html` |
| Configuración de SSH | `/etc/ssh/sshd_config` |
| Directorio de respaldos | `/root/backups_interciclo/` |

---

# 02. Despliegue y Configuración

## 2.1. Preparación y verificación del entorno

Se verificó la distribución Linux instalada, el nombre del servidor, el usuario administrativo y la dirección IP de la interfaz de red. Estas comprobaciones permitieron identificar el entorno de trabajo antes de realizar las configuraciones de los servicios.

Los comandos principales utilizados fueron:

```bash
cat /etc/centos-release
whoami
hostnamectl
ip -4 -br addr show enp0s3
```

## 2.2. Gestión de copias de seguridad

Como parte de las buenas prácticas de administración, se utilizó el directorio `/root/backups_interciclo/` para conservar copias de los archivos de configuración relacionados con los servicios intervenidos.

Entre los respaldos identificados se encuentran:

- `named.conf.bak`
- `named.conf.inicial.bak`
- `httpd.conf.bak`
- `sshd_config.bak.2026-11-20_12-21-44`

La conservación de estas copias permite disponer de versiones anteriores de los archivos y facilita la recuperación de la configuración en caso de errores durante las modificaciones.

**Comandos de comprobación:**

```bash
sudo ls -lh /root/backups_interciclo/
```

Para revisar los datos y fechas de los respaldos:

```bash
sudo stat /root/backups_interciclo/*
```

<img width="1366" height="768" alt="06_Respaldos" src="https://github.com/user-attachments/assets/0956e273-22bd-471d-ab8d-0006cd1c9721" />


*Figura 4. Directorio de respaldos de los archivos de configuración de los servicios.*

---

# 03. Aseguramiento de Seguridad SELinux/Firewall

## 3.1. Seguridad mediante SELinux

SELinux (Security-Enhanced Linux) es un mecanismo de seguridad que permite aplicar políticas de control de acceso obligatorio sobre los procesos y recursos del sistema.

En el servidor CentOS Stream 10 se verificó que SELinux permaneciera habilitado en modo `Enforcing`, manteniendo activo el mecanismo de protección del sistema operativo durante la implementación de los servicios y el etiquetado del puerto personalizado TCP 2222 para SSH (`ssh_port_t`).

**Comandos de comprobación:**

```bash
getenforce
sestatus
```

El estado esperado y registrado para el servidor es `Enforcing`.


<img width="1366" height="768" alt="10_SELinux" src="https://github.com/user-attachments/assets/0348f5b9-4fa7-4ec5-9d0e-016f305e1382" />

*Figura 5. Comprobación del estado de SELinux en modo Enforcing.*

## 3.2. Administración del firewall mediante Firewalld

Se utilizó Firewalld para administrar las reglas de acceso a los servicios de red. El servidor mantiene activa la zona `public`, asociada a la interfaz de red `enp0s3`.

Se verificaron las reglas configuradas para permitir la comunicación con los servicios DNS y HTTP, así como el acceso SSH mediante el puerto personalizado TCP 2222.

**Comandos de comprobación:**

```bash
sudo systemctl status firewalld
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

La revisión de estas reglas permite identificar los servicios y puertos habilitados para la comunicación con el servidor.

<img width="1366" height="768" alt="11_Firewalld" src="https://github.com/user-attachments/assets/75b9b499-0712-402d-bfea-140f477ac1cf" />


*Figura 6. Verificación del estado de Firewalld, zona activa y reglas de acceso configuradas.*

---

# 04. Pruebas de Aceptación y Troubleshooting

## 4.1. Prueba de conectividad con la red local

Se comprobó la comunicación entre el equipo cliente Windows y el servidor CentOS Stream 10 mediante el envío de paquetes ICMP.

Desde Windows PowerShell se utilizó el siguiente comando:

```powershell
ping -n 4 192.168.101.38
```

Esta prueba permite verificar la comunicación entre ambos equipos dentro de la red local.
<img width="1366" height="768" alt="04_Conectividad_LAN" src="https://github.com/user-attachments/assets/06682095-8f1f-4804-879c-6da8e8703f31" />


*Figura 7. Prueba de conectividad desde Windows hacia el servidor CentOS Stream 10.*

## 4.2. Prueba de conectividad hacia Internet

Se realizó una prueba de conectividad hacia un destino externo para comprobar que el servidor tuviera salida a Internet.

Se utilizó el siguiente comando desde CentOS:

```bash
ping -c 10 8.8.8.8
```

La prueba envía diez paquetes ICMP al destino externo y permite observar las respuestas recibidas y las estadísticas de transmisión.


<img width="1366" height="768" alt="05_Ping_Internet" src="https://github.com/user-attachments/assets/bd963844-15cb-4c6b-bc14-fb61aadea6fa" />

*Figura 8. Comprobación de conectividad hacia Internet mediante el envío de diez paquetes ICMP.*

## 4.3. Incidente encontrado y solución aplicada

### Error en la sintaxis del comando ping

Durante la comprobación de la conectividad local se utilizó inicialmente la opción `-n`, correspondiente al comando `ping` de Windows, desde una terminal Linux. Esto produjo un error porque la sintaxis de las opciones del comando varía entre ambos sistemas operativos.

**Solución aplicada:**

Se identificó la diferencia entre las opciones de los dos sistemas:

- En Linux se utiliza `-c` para indicar la cantidad de paquetes.
- En Windows se utiliza `-n` para indicar la cantidad de paquetes.

Por tanto, se ejecutaron las pruebas con la sintaxis correspondiente a cada sistema operativo:

En CentOS:

```bash
ping -c 10 8.8.8.8
```

En Windows:

```powershell
ping -n 4 192.168.101.38
```

Con esta corrección se pudieron realizar las verificaciones de conectividad desde las plataformas correspondientes.

## 4.4. Resultado general de la preparación del entorno

La preparación del entorno permitió identificar el servidor, comprobar su direccionamiento IP, establecer la comunicación con el cliente Windows y verificar los mecanismos de seguridad del sistema.

También se organizó el directorio destinado a conservar los respaldos de configuración de los servicios. Estas actividades constituyen la base para la instalación, configuración y validación de DNS, HTTPD y SSH, cuyos procedimientos específicos se desarrollan en las páginas independientes de esta Wiki.