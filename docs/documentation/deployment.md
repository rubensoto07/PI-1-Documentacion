
# Guía de despliegue

## 1. Requisitos previos

- Servidor VPS con Debian.
- Acceso SSH.
- Docker 29.10.0.
- Docker Compose v5.8.0.
- Dominio configurado mediante DNS.
- Nginx Proxy Manager.

## 2. Configuración de Docker Compose

El archivo original del despliegue se encuentra en:

`/opt/stacks/p10/compose.yaml`

Para realizar una instalación independiente de Uptime Kuma, utilizaremos la siguiente configuración, adaptada del despliegue existente:

```yaml
name: p10

services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: p10_uptime_kuma
    restart: unless-stopped
    ports:
      - "127.0.0.1:3001:3001"
    volumes:
      - uptime_data:/app/data
    networks:
      - default
      - proxy-net

volumes:
  uptime_data:

networks:
  proxy-net:
    external: true
```

## 3. Variables de entorno

Uptime Kuma no requiere variables de entorno adicionales para este despliegue básico.

Las credenciales del administrador se configuran desde la interfaz web durante el primer acceso.

## 4. Despliegue del servicio

En una instalación nueva, comprobamos si existe la red del proxy:

```bash
docker network inspect proxy-net
```

Si no existe, la creamos:

```bash
docker network create proxy-net
```

Desde el directorio que contiene el archivo Compose, ejecutamos:

```bash
docker compose up -d
```

## 5. Comprobación del funcionamiento

Comprobamos el estado del contenedor:

```bash
docker ps
```

Consultamos los registros del servicio:

```bash
docker logs --tail 50 p10_uptime_kuma
```

Comprobamos el acceso local:

```bash
curl -I http://127.0.0.1:3001
```

## 6. Configuración del proxy inverso

Desde Nginx Proxy Manager creamos un Proxy Host con los siguientes parámetros:

- Domain Names: dominio asignado a Uptime Kuma.
- Scheme: http.
- Forward Hostname: p10_uptime_kuma.
- Forward Port: 3001.
- Websockets Support: activado.

Desde el apartado SSL solicitamos un certificado Let's Encrypt y activamos Force SSL.

## 7. Almacenamiento persistente

Los datos se almacenan en el volumen Docker:

`p10_uptime_data`

Este volumen se encuentra montado en `/app/data` dentro del contenedor.

De esta manera, los datos se conservan aunque se elimine o recree el contenedor.

## 8. Mantenimiento

Consultar el estado:

```bash
docker compose ps uptime-kuma
```

Detener el servicio:

```bash
docker compose stop uptime-kuma
```

Iniciar el servicio:

```bash
docker compose start uptime-kuma
```

Reiniciar el servicio:

```bash
docker compose restart uptime-kuma
```

## 9. Seguridad

- Acceso mediante HTTPS.
- Puerto 3001 publicado únicamente en localhost.
- Autenticación mediante usuario y contraseña.
- Comunicación interna mediante la red Docker proxy-net.
- Almacenamiento persistente de los datos.
