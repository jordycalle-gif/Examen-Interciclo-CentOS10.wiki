## Documentación técnica del servidor DNS

**Servicio:** Sistema de nombres de dominio (DNS).  
**Software:** BIND (Berkeley Internet Name Domain).  
**Nombre del servicio:** `named`.  
**Dominio configurado:** `calle.lab`.  
**Servidor DNS:** `srv-calle`.  
**Dirección IP:** `192.168.101.38`.  
**Sistema operativo:** CentOS Stream 10.  
**Modalidad:** Individual.  
**Estudiante:** Jordy Rolando Calle Calderón.

---

# 01. Arquitectura y Requisitos

## 1.1. Descripción del servicio DNS

El servicio DNS (Domain Name System) permite traducir nombres de dominio en direcciones IP, facilitando la identificación y el acceso a los equipos y servicios dentro de una red.

Para el desarrollo del examen se implementó BIND en CentOS Stream 10, utilizando el servicio `named` como servidor DNS principal de la infraestructura.

Se configuró la zona directa `calle.lab`, asociada al servidor `srv-calle`, con dirección IP `192.168.101.38`. Esta zona contiene registros que permiten identificar el servidor y acceder a los servicios web y SSH mediante nombres de dominio.

El equipo Windows se utiliza como cliente para comprobar la resolución de nombres mediante la herramienta `nslookup`.

## 1.2. Parámetros y arquitectura DNS

| Parámetro | Configuración |
|---|---|
| Servidor DNS | srv-calle |
| Dirección IP | 192.168.101.38 |
| Sistema operativo | CentOS Stream 10 |
| Software | BIND |
| Servicio | named |
| Dominio | calle.lab |
| Tipo de zona | Master |
| Puerto DNS | 53 |
| Protocolos | TCP/UDP |
| Red local | 192.168.101.0/24 |
| Cliente de pruebas | Windows |

## 1.3. Paquetes y archivos de configuración

Para implementar el servicio se utilizaron los paquetes `bind` y `bind-utils`, que proporcionan el servidor DNS y las herramientas necesarias para validar su configuración y realizar consultas locales.

Los principales archivos utilizados son:

| Archivo o directorio | Función |
|---|---|
| `/etc/named.conf` | Configuración principal de BIND |
| `/var/named/calle.lab.zone` | Archivo de la zona directa |
| `/root/backups_interciclo/` | Directorio de copias de seguridad |

---

# 02. Despliegue y Configuración

## 2.1. Configuración del servidor BIND

Antes de modificar la configuración por defecto, se generó una copia de seguridad en `/root/backups_interciclo/named.conf.bak`. Posteriormente, se configuró el servicio BIND para escuchar solicitudes DNS en la dirección local y en la dirección IP del servidor `192.168.101.38`.

En el archivo `/etc/named.conf` se establecieron las opciones de escucha, las consultas permitidas desde la red local y la definición de la zona directa.

**Configuración relevante:**

```conf
options {
    listen-on port 53 { 127.0.0.1; 192.168.101.38; };
    listen-on-v6 port 53 { ::1; };
    directory "/var/named";

    allow-query { localhost; 192.168.101.0/24; };

    recursion yes;
    dnssec-validation yes;
};

zone "calle.lab" IN {
    type master;
    file "calle.lab.zone";
};
```

## 2.2. Configuración de la zona directa

Se creó el archivo `/var/named/calle.lab.zone`, correspondiente a la zona directa `calle.lab`.

La zona contiene los registros SOA, NS y A necesarios para identificar el servidor DNS y asociar los nombres de los servicios con la dirección IP del servidor.

**Contenido relevante:**

```dns
$TTL 86400

@ IN SOA srv-calle.calle.lab. admin.calle.lab. (
    2026112001
    3600
    1800
    604800
    86400
)

@         IN NS srv-calle.calle.lab.
srv-calle IN A  192.168.101.38
web       IN A  192.168.101.38
ssh       IN A  192.168.101.38
www       IN A  192.168.101.38
```

Los registros configurados permiten las siguientes resoluciones:

| Nombre DNS | Tipo de registro | Dirección IP |
|---|---|---|
| `srv-calle.calle.lab` | A | 192.168.101.38 |
| `web.calle.lab` | A | 192.168.101.38 |
| `ssh.calle.lab` | A | 192.168.101.38 |
| `www.calle.lab` | A | 192.168.101.38 |

## 2.3. Validación de la configuración DNS

Antes de comprobar el funcionamiento del servicio, se utilizaron herramientas de validación para revisar la sintaxis del archivo principal y la estructura de la zona directa.

**Comandos ejecutados:**

```bash
sudo named-checkconf /etc/named.conf
sudo named-checkzone calle.lab /var/named/calle.lab.zone
```

También se verificó el estado del servicio:

```bash
sudo systemctl status named
```

El servicio BIND quedó habilitado y en ejecución para atender las consultas DNS de la infraestructura.

<img width="971" height="481" alt="01_DNS_Completo" src="https://github.com/user-attachments/assets/f03fe6e3-b1a9-43f1-bab4-364d3228c930" />

*Figura 1. Configuración del servicio BIND, archivos DNS y comprobación de su funcionamiento.*

## 2.4. Habilitación del servicio

Se utilizó `systemd` para habilitar el servicio DNS en el arranque y iniciar su ejecución en el servidor.

**Comandos:**

```bash
sudo systemctl enable --now named
sudo systemctl status named
```

---

# 03. Aseguramiento de Seguridad SELinux/Firewall

## 3.1. Configuración de Firewalld

Para permitir las consultas DNS desde la red local, se verificó que Firewalld tuviera habilitado el servicio `dns` en la zona activa `public`.

El servicio DNS utiliza el puerto 53 mediante los protocolos TCP y UDP.

**Comandos de comprobación:**

```bash
sudo firewall-cmd --query-service=dns
sudo firewall-cmd --list-all
```

La configuración del firewall permite identificar los servicios habilitados y comprobar que DNS esté autorizado para recibir solicitudes de los clientes de la red.

## 3.2. Seguridad mediante SELinux

Se mantuvo SELinux habilitado en modo `Enforcing`, evitando desactivar los mecanismos de protección del sistema operativo.

También se verificó el contexto de seguridad correspondiente al archivo de zona DNS, asegurando que conservara el tipo `named_zone_t` para que el proceso `named` pudiera leerlo sin bloqueos.

**Comandos de comprobación:**

```bash
getenforce
sudo ls -lZ /var/named/calle.lab.zone
```

La revisión de los contextos SELinux permite comprobar que los archivos utilizados por el servicio DNS mantienen las etiquetas de seguridad apropiadas.

---

# 04. Pruebas de Aceptación y Troubleshooting

## 4.1. Pruebas de resolución DNS desde el servidor

Desde CentOS se utilizó la herramienta `dig` para consultar directamente al servidor DNS y comprobar la resolución de los nombres configurados en la zona.

**Comando:**

```bash
dig @192.168.101.38 www.calle.lab
```

Esta prueba permite consultar directamente al servidor DNS mediante su dirección IP y verificar la respuesta correspondiente al registro solicitado.

## 4.2. Configuración del cliente Windows

Para que el equipo Windows utilizara el servidor DNS del laboratorio, se configuró la dirección IP `192.168.101.38` como servidor DNS preferido en las propiedades IPv4 de la interfaz Ethernet principal.

Posteriormente, se limpió la caché de resolución DNS para que las consultas utilizaran la configuración actualizada.

**Comando ejecutado desde Windows:**

```powershell
ipconfig /flushdns
```

## 4.3. Comprobación de resolución DNS desde Windows

Se realizaron consultas desde Windows mediante `nslookup` para comprobar que los nombres de dominio configurados fueran resueltos directamente por el servidor DNS del laboratorio.

**Primera prueba:**

```powershell
nslookup web.calle.lab
```

**Segunda prueba:**

```powershell
nslookup ssh.calle.lab
```

Las consultas permitieron comprobar que los nombres `web.calle.lab` y `ssh.calle.lab` resuelven hacia la dirección IP `192.168.101.38`.

<img width="705" height="588" alt="07_DNS_BIND" src="https://github.com/user-attachments/assets/bc9373b0-fbcb-4be9-89c1-b4ef8a9e923d" />


*Figura 2. Pruebas de resolución de nombres DNS desde el cliente Windows mediante nslookup.*

## 4.4. Incidentes encontrados y soluciones aplicadas

### Incidente 1. Error de permisos al validar archivos DNS

Durante la ejecución de los comandos de validación se presentó un mensaje de acceso denegado al intentar leer los archivos de configuración del servicio DNS sin privilegios administrativos.

**Solución aplicada:**

Se utilizaron privilegios administrativos mediante `sudo` para ejecutar las herramientas de validación:

```bash
sudo named-checkconf /etc/named.conf
sudo named-checkzone calle.lab /var/named/calle.lab.zone
```

### Incidente 2. El cliente Windows no utilizaba inicialmente el DNS del laboratorio

Durante las pruebas iniciales, al tener múltiples interfaces de red en Windows (adaptador físico Ethernet en modo puente y adaptadores virtuales de VirtualBox), el sistema seguía consultando al DNS de la puerta de enlace predeterminada (`192.168.101.1`) en lugar del servidor CentOS.

**Solución aplicada:**

Se asignó la dirección `192.168.101.38` como servidor DNS preferido directamente en el adaptador activo **Ethernet** (subred `192.168.101.0/24`), dejando vacío el DNS alternativo, y se vació la caché del cliente DNS de Windows mediante:

```powershell
ipconfig /flushdns
```

Posteriormente se repitieron las consultas con `nslookup` sin especificar parámetros adicionales, confirmando la resolución autoritativa desde `192.168.101.38`.

## 4.5. Resultados del servicio DNS

La implementación de BIND permitió establecer una zona directa propia para el dominio `calle.lab`, asociando los nombres del servidor, del servicio web y del acceso SSH con la dirección IP `192.168.101.38`.

La comprobación desde el cliente Windows permitió verificar la resolución de los nombres mediante `nslookup`, proporcionando la base necesaria para acceder a los servicios de la infraestructura mediante nombres de dominio.

Los resultados y las capturas incorporadas constituyen la evidencia técnica de la configuración y validación del servicio DNS.