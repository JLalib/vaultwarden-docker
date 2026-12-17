# 🔐 Vaultwarden Docker

[![GitHub](https://img.shields.io/badge/GitHub-dani--garcia%2Fvaultwarden-181717?logo=github)](https://github.com/dani-garcia/vaultwarden)
[![Docker](https://img.shields.io/badge/Docker-vaultwarden%2Fserver-2496ED?logo=docker)](https://hub.docker.com/r/vaultwarden/server)
[![License](https://img.shields.io/badge/License-AGPL--3.0-orange)](https://github.com/dani-garcia/vaultwarden/blob/main/LICENSE.txt)

## 📋 Descripción general

**Vaultwarden** es una implementación ligera y no oficial del servidor API de Bitwarden, escrita en **Rust**. Es compatible con los clientes oficiales de Bitwarden (móvil, escritorio, navegador) y está diseñada para despliegues autohospedados donde ejecutar el servicio oficial, que consume muchos recursos, no sea ideal. El proyecto se conocía anteriormente como `bitwarden_rs` y fue renombrado para evitar confusiones con el servidor oficial de Bitwarden.

Ofrece una implementación casi completa de la API de Bitwarden con un consumo de recursos muy inferior, permitiendo autohospedar un gestor de contraseñas compatible con todos los clientes oficiales.

## ✨ Características principales

- **Bóveda personal completa**: Soporte para elementos, envíos (Send), adjuntos, iconos de sitios web y claves API personales
- **Organizaciones y compartición**: Colecciones, uso compartido de contraseñas, roles de miembro, grupos, registros de eventos, restablecimiento de contraseña de administrador, conector de directorio y políticas
- **Autenticación de dos factores**: Compatible con autenticador, correo electrónico, FIDO2 WebAuthn, YubiKey y Duo
- **Acceso de emergencia**: Configuración de contactos de confianza para acceso a la bóveda en caso de emergencia
- **Panel de administración**: Backend de administración para gestión de usuarios y configuración del servidor
- **Cliente web integrado**: Versión modificada del cliente web oficial (web-vault) empaquetada en los contenedores

## 📋 Requisitos del sistema

- **HTTPS obligatorio** para el cliente web (requiere contexto seguro para Web Crypto API)
- **Proxy inverso recomendado** (Nginx, Traefik, Caddy, etc.)
- **Volumen persistente** para almacenar datos (`/data` en el contenedor)
- **Docker** o **Podman** para ejecución en contenedor
- **Dominio válido** con certificado TLS para acceso externo

## 🐳 Instalación

### Docker Compose

Crea un archivo `compose.yaml` con la siguiente configuración:

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped
    environment:
      DOMAIN: "https://vw.domain.tld"
    volumes:
      - ./vw-data/:/data/
    ports:
      - 127.0.0.1:8000:80
```

### Despliegue

```bash
# Iniciar el servicio
docker compose up -d

# Ver logs
docker compose logs -f

# Detener el servicio
docker compose down
```

## ⚙️ Configuración

1. **Variable `DOMAIN` (obligatoria)**: Define la URL pública HTTPS para generar enlaces correctos y habilitar WebAuthn
2. **Base de datos**: Configura `DATABASE_URL` según el motor deseado (SQLite por defecto, PostgreSQL o MySQL para producción)
3. **Registro de usuarios**: Ajusta `SIGNUPS_ALLOWED` y `INVITATIONS_ALLOWED` según tu política
4. **Correo electrónico (SMTP)**: Configura `SMTP_HOST`, `SMTP_FROM`, `SMTP_PORT`, `SMTP_SSL`, `SMTP_USERNAME`, `SMTP_PASSWORD` para notificaciones e invitaciones
5. **Panel de administración**: Genera un hash Argon2 con `vaultwarden hash` y configúralo en `ADMIN_TOKEN`
6. **Proxy inverso**: Configura terminación TLS en tu proxy (Nginx/Traefik/Caddy) apuntando al puerto 8000

## 🚀 Primeros pasos

1. Clona este repositorio o crea el archivo `compose.yaml` con la configuración anterior
2. Modifica la variable `DOMAIN` con tu dominio real (ej. `https://vault.midominio.com`)
3. Configura tu proxy inverso con certificado TLS válido apuntando a `http://localhost:8000`
4. Ejecuta `docker compose up -d`
5. Accede a la interfaz web en tu dominio configurado
6. Crea tu cuenta de usuario (si `SIGNUPS_ALLOWED=true`)
7. Configura los clientes oficiales de Bitwarden apuntando a tu URL del servidor

## 💡 Casos de uso

- Autohospedaje de gestor de contraseñas para uso personal o familiar
- Pequeñas organizaciones que requieren compartición segura de credenciales
- Entornos con recursos limitados donde el servidor oficial de Bitwarden es demasiado pesado
- Despliegues en servidores propios, VPS, Raspberry Pi o NAS
- Alternativa privada y controlada a servicios en la nube de terceros

## 🔒 Acceso remoto seguro

Para acceso externo seguro, **es obligatorio** configurar un proxy inverso con terminación TLS. El contenedor expone internamente el puerto 80; en el ejemplo Docker Compose se mapea al puerto 8000 en localhost.

Ejemplo con **Caddy** (configuración automática de HTTPS):

```caddy
vw.domain.tld {
    reverse_proxy localhost:8000
}
```

Ejemplo con **Nginx** + **Certbot**:

```nginx
server {
    server_name vw.domain.tld;
    location / {
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 🛠️ Gestión y mantenimiento

### Actualización de versión

```bash
docker compose pull
docker compose up -d
```

Los datos persisten en el volumen montado. Revisa las notas de versión en [GitHub Releases](https://github.com/dani-garcia/vaultwarden/releases) para cambios importantes o migraciones.

### Copias de seguridad

Realiza copias periódicas del directorio de datos (`/data` en el contenedor, `./vw-data` en el host). Incluye la base de datos (`db.sqlite3` o dump SQL), adjuntos, iconos y configuración.

```bash
# Ejemplo backup SQLite
cp -r ./vw-data ./vw-data-backup-$(date +%F)
```

La Wiki recomienda backups regulares y probar restauraciones.

### Healthcheck integrado

El contenedor incluye un healthcheck que se ejecuta cada 60 segundos (script `/healthcheck.sh`). Verifica que el servicio responde correctamente. Docker reiniciará el contenedor si falla (política `restart: unless-stopped`).

```bash
# Comprobar estado de salud
docker inspect --format='{{.State.Health.Status}}' vaultwarden
```

### Stack técnico

- **Rust 1.99**
- **Rocket** (framework web)
- **Diesel** (ORM)
- **SQLite / MySQL / PostgreSQL**
- **Docker / Podman / OCI**
- **Web Vault** (frontend TypeScript/React empaquetado)
- **OpenSSL / Ring** (criptografía)

## 📝 Licencia

Este proyecto está licenciado bajo **AGPL-3.0** - ver el archivo [LICENSE.txt](https://github.com/dani-garcia/vaultwarden/blob/main/LICENSE.txt) para más detalles.

---

> 📖 **Artículo original**: [Vaultwarden: Servidor Bitwarden compatible escrito en Rust](https://genbyte.blogspot.com/2026/11/vaultwarden-servidor-bitwarden.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> 💬 **Comunidad**: [Matrix](https://matrix.to/#/#vaultwarden:matrix.org) | [Discourse](https://vaultwarden.discourse.group/) | [GitHub Discussions](https://github.com/dani-garcia/vaultwarden/discussions)