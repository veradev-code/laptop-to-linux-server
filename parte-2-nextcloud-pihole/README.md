# Parte 2: Nextcloud + Pi-hole v6 en Docker

Despliega tu propia nube privada y un bloqueador de anuncios por DNS para toda tu red local. Todo el stack corre estable con alrededor de **1 GB de RAM**.

> **Requisito previo:** Tener tu servidor listo con Linux, SSH, UFW y Docker (ver Parte 1 en la raíz de este repositorio).

---

## Paso 1: Liberar el puerto 53 (Ubuntu / systemd-resolved)

En Ubuntu Server, el servicio `systemd-resolved` ocupa el puerto 53 por defecto y bloqueará el inicio de Pi-hole. Desactívalo antes de levantar Docker:

```bash
sudo sed -i 's/#DNSStubListener=yes/DNSStubListener=no/' /etc/systemd/resolved.conf
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

Verifica que el puerto 53 quedó libre:

```bash
sudo ss -tulpn | grep :53
```

*(No debería devolver ningún proceso escuchando en el puerto 53).*

---

## Paso 2: Abrir los puertos en el firewall (UFW)

```bash
sudo ufw allow 53
sudo ufw allow 8080/tcp
sudo ufw allow 8081/tcp
sudo ufw reload
sudo ufw status
```

---

## Paso 3: Configurar variables y levantar el stack

1. Crea tu archivo `.env` a partir de la plantilla y edita las contraseñas:

```bash
cp .env.example .env
nano .env
```

2. Levanta los contenedores en segundo plano:

```bash
docker compose up -d
```

3. Verifica que todo esté corriendo y revisa el consumo real de RAM:

```bash
docker ps
docker stats --no-stream
```

---

## Paso 4: Acceder a los paneles

Reemplaza `TU_IP` por la IP fija local de tu laptop (ej. `192.168.1.50`):

* **Nextcloud:** `http://TU_IP:8080`
* **Pi-hole v6:** `http://TU_IP:8081/admin`

---

## Paso 5: Activar el bloqueo de anuncios en toda tu red

Para que todos tus celulares, PCs y Smart TVs bloqueen anuncios automáticamente:

1. Entra al panel de configuración de tu **router Wi-Fi**.
2. Busca la sección **DHCP / DNS**.
3. Coloca la **IP fija de tu laptop** como **DNS Primario**.
4. Guarda y reinicia el Wi-Fi en tus dispositivos.