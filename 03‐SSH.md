## Documentación técnica del servicio de administración remota

**Servicio:** Secure Shell (SSH).  
**Software:** OpenSSH Server.  
**Nombre del servicio:** `sshd`.  
**Sistema operativo:** CentOS Stream 10.  
**Hostname:** `srv-calle`.  
**Usuario remoto:** `jcalle`.  
**Dirección IP del servidor:** `192.168.101.38`.  
**Dirección IP del cliente:** `192.168.101.40`.  
**Dominio de conexión:** `ssh.calle.lab`.  
**Puerto personalizado:** TCP 2222.  
**Modalidad:** Individual.  
**Estudiante:** Jordy Rolando Calle Calderón.

---

# 01. Arquitectura y Requisitos

## 1.1. Descripción del servicio SSH

SSH (Secure Shell) es un protocolo de red que permite establecer conexiones remotas seguras entre equipos, proporcionando acceso a una terminal de administración mediante comunicaciones cifradas.

Para el desarrollo del examen se implementó OpenSSH Server en CentOS Stream 10, utilizando el servicio `sshd` para permitir la administración remota del servidor desde un equipo cliente Windows.

El servidor se identifica mediante el hostname `srv-calle` y utiliza la dirección IP `192.168.101.38`. La conexión se realiza mediante el nombre de dominio `ssh.calle.lab`, configurado previamente en el servidor DNS BIND.

Como medida de endurecimiento (*hardening*), se estableció el puerto personalizado TCP 2222 para el servicio SSH, en lugar del puerto predeterminado 22.

## 1.2. Parámetros de conexión

| Parámetro | Configuración |
|---|---|
| Servidor | srv-calle |
| Sistema operativo | CentOS Stream 10 |
| Software | OpenSSH Server |
| Servicio | sshd |
| Usuario remoto | jcalle |
| IP del servidor | 192.168.101.38 |
| IP del cliente | 192.168.101.40 |
| Dominio SSH | ssh.calle.lab |
| Puerto | 2222 |
| Protocolo | TCP |
| Red local | 192.168.101.0/24 |

## 1.3. Paquetes y archivos utilizados

Para implementar y asegurar el servicio se utilizaron los paquetes `openssh-server` y `policycoreutils-python-utils` (herramienta `semanage` para la gestión de puertos en SELinux).

| Archivo o directorio | Función |
|---|---|
| `/etc/ssh/sshd_config` | Archivo principal de configuración del demonio SSH |
| `/root/backups_interciclo/` | Directorio de copias de seguridad |
| `sshd_config.bak.2026-11-20_12-21-44` | Respaldo previo a la modificación del puerto SSH |

---

# 02. Despliegue y Configuración

## 2.1. Habilitación del servicio SSH

Se utilizó `systemd` para habilitar y administrar el servicio OpenSSH Server en el arranque del sistema.

**Comandos utilizados:**

```bash
sudo systemctl enable --now sshd
sudo systemctl status sshd
```

La comprobación del servicio permitió verificar que SSH permaneciera activo en el servidor.

## 2.2. Configuración del puerto personalizado

Antes de aplicar modificaciones, se realizó una copia de seguridad del archivo de configuración original:

```bash
sudo cp -a /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.bak.2026-11-20_12-21-44
```

Posteriormente, se editó el archivo `/etc/ssh/sshd_config` para establecer el puerto TCP 2222 como puerto de escucha del servicio SSH:

```text
Port 2222
```

Una vez guardado el cambio, se validó la sintaxis de la configuración antes de reiniciar el servicio:

```bash
sudo sshd -t
sudo systemctl restart sshd
```

## 2.3. Comprobación del puerto de escucha

Se utilizaron herramientas de administración para verificar el puerto configurado y comprobar que el servicio estuviera escuchando correctamente.

**Comando para consultar la configuración efectiva:**

```bash
sudo sshd -T | grep '^port'
```

**Resultado:**

```text
port 2222
```

**Comando para comprobar los puertos en escucha:**

```bash
sudo ss -tlnp | grep sshd
```

El servicio se encontró escuchando mediante las direcciones IPv4 e IPv6 en el puerto TCP 2222.

---

# 03. Aseguramiento de Seguridad SELinux/Firewall

## 3.1. Configuración de SELinux

Se mantuvo SELinux habilitado en modo `Enforcing`, conservando los mecanismos de control de acceso obligatorio del sistema operativo.

Debido a que el servicio SSH utiliza un puerto personalizado, se registró el puerto TCP 2222 dentro del contexto de tipo `ssh_port_t`.

**Comando utilizado:**

```bash
sudo semanage port -a -t ssh_port_t -p tcp 2222
```

**Para comprobar la asignación:**

```bash
sudo semanage port -l | grep ssh_port_t
```

**El resultado mostró:**

```text
ssh_port_t    tcp    2222, 22
```

La presencia del puerto 22 en esta política de SELinux no significa que esté abierto en Firewalld ni que SSH esté escuchando en él; el único puerto activo para el servicio es el TCP 2222.

## 3.2. Configuración de Firewalld

Se configuró Firewalld para permitir las conexiones SSH mediante el puerto personalizado TCP 2222 y retirar los servicios predeterminados innecesarios (`ssh` en puerto 22 y `cockpit`) de la zona activa `public`.

**Reglas aplicadas:**

```bash
sudo firewall-cmd --permanent --add-port=2222/tcp
sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --permanent --remove-service=cockpit
sudo firewall-cmd --reload
```

**Para comprobar las reglas vigentes:**

```bash
sudo firewall-cmd --list-all
sudo firewall-cmd --query-port=2222/tcp
```

**Resultado de la consulta del puerto:**

```text
yes
```

La configuración final de la zona `public` mantiene los siguientes servicios y puertos:

| Elemento | Estado |
|---|---|
| DNS (53 TCP/UDP) | Permitido |
| HTTP (80 TCP) | Permitido |
| SSH (2222 TCP) | Permitido |
| SSH estándar (servicio 22) | Retirado del firewall |
| Cockpit | Retirado del firewall |

<img width="1366" height="768" alt="09_SSH_Personalizado09" src="https://github.com/user-attachments/assets/b66bef9b-5ad8-429e-9357-618be4d3fb29" />


*Figura 1. Verificación del puerto personalizado SSH, escucha del servicio, reglas de Firewalld y asignación del puerto en SELinux.*

---

# 04. Pruebas de Aceptación y Troubleshooting

## 4.1. Comprobación de resolución DNS desde Windows

Antes de establecer la conexión SSH se verificó que el nombre `ssh.calle.lab` pudiera resolverse correctamente mediante el servidor DNS del laboratorio.

**Comando ejecutado desde Windows PowerShell:**

```powershell
nslookup ssh.calle.lab
```

La respuesta obtenida identificó la dirección IP `192.168.101.38`, correspondiente al servidor CentOS Stream 10.

## 4.2. Prueba de conectividad del puerto SSH

Se utilizó `Test-NetConnection` para comprobar que el puerto personalizado estuviera accesible desde el equipo cliente Windows.

**Comando:**

```powershell
Test-NetConnection ssh.calle.lab -Port 2222
```

**Resultado obtenido:**

```text
ComputerName     : ssh.calle.lab
RemoteAddress    : 192.168.101.38
RemotePort       : 2222
InterfaceAlias   : Ethernet
SourceAddress    : 192.168.101.40
TcpTestSucceeded : True
```

Este resultado confirma que el cliente Windows pudo establecer comunicación TCP con el puerto 2222 del servidor.

## 4.3. Conexión remota desde Windows

Una vez comprobada la resolución DNS y la disponibilidad del puerto, se estableció una conexión SSH utilizando el nombre de dominio y el puerto personalizado.

**Comando ejecutado:**

```powershell
ssh -p 2222 jcalle@ssh.calle.lab
```

Después de introducir las credenciales correspondientes, se estableció correctamente la sesión remota. Dentro de la sesión se ejecutaron los siguientes comandos de verificación:

```bash
whoami
hostname
hostname -I
```

**Resultados obtenidos:**

```text
jcalle
srv-calle
192.168.101.38
```

Estos resultados permitieron verificar que la sesión remota correspondía al usuario `jcalle` y al servidor `srv-calle`.

<img width="833" height="644" alt="03_SSH_Conexion_Completa" src="https://github.com/user-attachments/assets/cedc4055-a29a-4d92-acbd-f1cdf0080299" />


*Figura 2. Conexión SSH desde Windows mediante ssh.calle.lab y el puerto personalizado TCP 2222.*

## 4.4. Incidentes encontrados y soluciones aplicadas

### Incidente 1. Configuración de SSH en un puerto personalizado

Al utilizar un puerto diferente al predeterminado, fue necesario autorizar el puerto TCP 2222 tanto en SELinux como en Firewalld para evitar el bloqueo del servicio al reiniciar `sshd`.

**Solución aplicada:**

Se registró el puerto en la política de SELinux mediante `semanage`:

```bash
sudo semanage port -a -t ssh_port_t -p tcp 2222
```

Después se permitió el puerto en Firewalld:

```bash
sudo firewall-cmd --permanent --add-port=2222/tcp
sudo firewall-cmd --reload
```

Se verificó la conectividad desde Windows mediante:

```powershell
Test-NetConnection ssh.calle.lab -Port 2222
```

El resultado `TcpTestSucceeded: True` confirmó la comunicación exitosa.

### Incidente 2. Verificación inicial de la clave del servidor

Durante la primera conexión SSH desde Windows apareció un mensaje solicitando confirmar la autenticidad del host (`ECDSA key fingerprint`), debido a que la clave de identificación del servidor aún no estaba registrada en el archivo `known_hosts` del cliente.

**Solución aplicada:**

Se confirmó la incorporación de la huella digital escribiendo `yes` en la consola durante la primera conexión de laboratorio, quedando almacenada la clave pública del servidor para las sesiones posteriores.

## 4.5. Resultados del servicio SSH

La implementación de OpenSSH Server permitió establecer conexiones remotas cifradas desde Windows hacia CentOS Stream 10 utilizando el puerto personalizado TCP 2222.

Las pruebas realizadas confirmaron la correcta resolución del nombre `ssh.calle.lab`, la disponibilidad del puerto desde el cliente y el establecimiento de una sesión remota con el usuario `jcalle`, manteniendo activos los controles de seguridad de SELinux y Firewalld en toda la infraestructura integrada.