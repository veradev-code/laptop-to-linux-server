# De Laptop Vieja a Servidor Linux Seguro | VeraDev_

Guía paso a paso y archivos de configuración del video de **VeraDev_** para transformar una laptop antigua en un servidor Linux privado, ligero y blindado con llaves SSH, firewall UFW y contenedores Docker.

---

## Fase 01: Sistema Base (Linux Server sin GUI)

1. Descarga la ISO de **Ubuntu Server LTS** o **Debian Stable** y crea una USB booteable con [Ventoy](https://www.ventoy.net/) o [Rufus](https://rufus.ie/).
2. Durante la instalación, asegúrate de marcar la casilla **`[X] Install OpenSSH server`**.
3. Recomendado: conecta el equipo por cable Ethernet y asigna una IP fija desde tu router.

### Evitar que la laptop se suspenda al cerrar la tapa

Edita la configuración de energía de `systemd`:

```bash
sudo nano /etc/systemd/logind.conf
```

Busca la siguiente línea, quítale el `#` para descomentarla y déjala así:

```ini
HandleLidSwitch=ignore
```

Guarda los cambios (`Ctrl + O`, `Enter`, `Ctrl + X`), reinicia el servicio y verifica el consumo de memoria RAM:

```bash
sudo systemctl restart systemd-logind
free -h
```

---

## Fase 02: Hardening (Llaves SSH Ed25519 + Firewall UFW)

### 1. Generar y copiar tu llave SSH (desde tu PC principal)

```bash
# Generar par de llaves criptográficas Ed25519
ssh-keygen -t ed25519

# Copiar la llave pública al servidor
ssh-copy-id usuario@IP_SERVIDOR

# Probar el acceso sin contraseña
ssh usuario@IP_SERVIDOR
```

### 2. Bloquear acceso `root` y contraseñas (dentro del servidor)

> **Buena práctica:** Mantén una segunda terminal abierta y verifica que puedes entrar con tu llave antes de cerrar tu sesión actual.

```bash
sudo nano /etc/ssh/sshd_config
```

Busca y ajusta estas dos directivas:

```text
PermitRootLogin no
PasswordAuthentication no
```

Guarda el archivo y reinicia el servicio SSH:

```bash
sudo systemctl restart ssh
```

### 3. Configurar el Firewall UFW

```bash
# 1. Bloquear todo el tráfico entrante por defecto
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 2. Permitir SSH ANTES de activar el firewall (crítico para no quedar fuera)
sudo ufw allow OpenSSH

# 3. Activar y verificar reglas
sudo ufw enable
sudo ufw status verbose
```

---

## Fase 03: Despliegue con Docker y Docker Compose

### 1. Instalar Docker Engine (script oficial)

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

*(Cierra sesión y vuelve a entrar por SSH para aplicar el permiso del grupo `docker` sin usar `sudo`).*

### 2. Levantar el servicio de ejemplo (Uptime Kuma)

Crea una carpeta, coloca el archivo `docker-compose.yml` de este repositorio y ejecuta:

```bash
# Levantar el contenedor en segundo plano
docker compose up -d

# Verificar que el contenedor esté activo
docker ps

# Abrir únicamente el puerto del servicio en el firewall
sudo ufw allow 3001/tcp
```

Abre tu navegador en `http://IP_SERVIDOR:3001` para acceder al panel de monitoreo.

---

**VeraDev_** — *No consumas tecnología, entiéndela.*