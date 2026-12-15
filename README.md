# 🖥️ Convierte tu Laptop Vieja en un Servidor Linux Privado

Repositorio oficial de la serie de **VeraDev_** para reutilizar hardware antiguo como un servidor doméstico seguro, sin suscripciones y 100% bajo tu control.

## 📂 Contenido de la serie

### Parte 1: Servidor Base Seguro (SSH, UFW y Uptime Kuma)
Configuración de Linux sin entorno gráfico, tapa cerrada 24/7, llaves SSH Ed25519, firewall UFW y monitoreo con Docker.
* 📄 [Guía de comandos (Parte 1)](./guia_de_comandos_servidor_linux_seguro.md)
* 🐳 [docker-compose.yml (Uptime Kuma)](./docker-compose.yml)

### Parte 2: Nube Privada + Bloqueo de Anuncios en tu WiFi
Despliegue de **Nextcloud** (alternativa privada a Google Drive) y **Pi-hole v6** (bloqueador de anuncios y rastreadores por DNS para toda tu red) en un solo stack de Docker (~1 GB de RAM).
* 📁 [Ir a la carpeta de la Parte 2 (Nextcloud + Pi-hole v6)](./parte-2-nextcloud-pihole/)

---
*Proyecto educativo de [VeraDev_](https://github.com/veradev-code).*