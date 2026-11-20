# Infraestructura de Servicios de Red en Linux — Evaluación Práctica de Interciclo

**Estudiante:** Jordy Rolando Calle Calderón  
**Asignatura:** S01 — Infraestructura de Servicios de Red  
**Modalidad:** Individual  
**Entorno:** CentOS Stream 10 (`srv-calle` — `192.168.101.38`) | Dominio `calle.lab`  

---

## Índice de Documentación Técnica

1. [[00 - Entorno Base]] — Arquitectura general, direccionamiento IP, respaldos y aseguramiento inicial (`SELinux` / `Firewalld`).
2. [[01 - Servicio DNS (BIND)]] — Despliegue de zona directa `calle.lab`, validación sintáctica y resolución desde cliente Windows.
3. [[02 - Servicio HTTPD (Apache)]] — Publicación web en `web.calle.lab` conservando la página oficial de prueba con identificación institucional.
4. [[03 - Servicio SSH (Acceso Remoto Seguro)]] — Administración remota endurecida mediante puerto personalizado TCP 2222 en `ssh.calle.lab`.
