# Linux-Básico

Memoria técnica y resolución práctica correspondiente a la asignatura **Implantación de Sistemas Operativos (ISO)**.

- **Cuenta de GitHub:** https://github.com/sashagarchi13-ux
- **Repositorio:** Linux Básico

---

## 1. Introducción a Linux

GNU/Linux es un sistema operativo multiusuario y multitarea basado en la arquitectura UNIX. Su estructura se divide fundamentalmente en:

- **Kernel (Núcleo):** Desarrollado por Linus Torvalds, administra el hardware, la memoria y los procesos del sistema.
- **Shell y utilidades GNU:** Herramientas de software libre que proveen la interfaz de línea de comandos (Bash), compiladores y herramientas del sistema.
- **Distribuciones:** Empaquetan el Kernel con gestores de software. En este trabajo se estudia **Debian Linux** (paquetes `.deb` y gestor `APT`) y **Rocky Linux** (distribución empresarial basada en RHEL con paquetes `.rpm` y gestor `DNF`).

---

## 2. Resumen de comandos Linux

| Comando | Sintaxis / Ejemplo | Descripción / Función |
| :--- | :--- | :--- |
| **hostnamectl** | `hostnamectl set-hostname Debian-Server` | Consulta o modifica el nombre del equipo host. |
| **who / tty** | `who ; tty` | Muestra usuarios conectados y la terminal activa (`pts/X` o `ttyX`). |
| **uname** | `uname -r` | Muestra la versión del Kernel de Linux instalado. |
| **df / du** | `df -h ; du -sh /home/*` | Consulta el espacio libre en discos y espacio ocupado por carpetas. |
| **free** | `free -h` | Muestra el estado de la memoria RAM y Swap. |
| **ping** | `ping -c 4 8.8.8.8` | Comprueba la conectividad de red con una IP o dominio. |
| **grep** | `grep -rn "ERROR" /var/log/` | Busca texto recursivamente indicando el número de línea. |
| **tar** | `tar -czvf copia.tar.gz /ruta` | Empaqueta y comprime directorios usando gzip. |
| **head / tail** | `head -n 5 / tail -n 5 log.txt` | Muestra las primeras (`head`) o últimas (`tail`) N líneas de un fichero. |
| **sort / uniq** | `sort archivo \| uniq` | Ordena líneas de texto y elimina duplicados consecutivos. |
| **paste / join** | `paste -d ':' f1 f2` | Combina archivos por columnas o por clave común (`join`). |
| **apt / dnf** | `apt install pkg / dnf install pkg` | Gestores de paquetes para Debian (`apt`) y Rocky Linux (`dnf`). |
| **systemctl** | `systemctl status apache2` | Gestiona servicios del sistema con `systemd`. |

---

## 3. Práctica 1: Repaso de Linux

### 3.1 Instalación y Configuración Inicial

- Instalación de Debian configurando el usuario `root` y un usuario estándar.
- Particionado con tres divisiones principales: Raíz (`/`), Espacio de usuarios (`/home`) y Zona de Intercambio (`Swap`).
- Habilitación del servicio SSH para administración remota.

### 3.2 Acceso Remoto e Inspección del Sistema

- Conexión vía SSH: `ssh usuario@ip_servidor`.
- Comprobación de estado: `whoami`, `tty`, `uname -r`, `free -h` y `df -h`.

### 3.3 Configuración de Red y Conectividad

- Verificación de IP e interfaces con `ip a` e `ip route`.
- Pruebas de conectividad ICMP:

```bash
ping -c 4
````

### 4. Práctica 2: Ampliación

Estudio de Rocky Linux y realización de actividades relacionadas con la instalación y gestión de paquetes.

## 5. Bibliografía
