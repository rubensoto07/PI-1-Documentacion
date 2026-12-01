
# Manual de usuario

## 1. Acceso a la plataforma

El usuario accede a Uptime Kuma mediante el dominio configurado en Nginx Proxy Manager utilizando HTTPS.

Para acceder al panel de administración debe introducir sus credenciales.

## 2. Panel de administración

Desde el Dashboard podemos consultar:

- Estado de los servicios monitorizados.
- Disponibilidad de los servicios.
- Tiempo de respuesta.
- Historial de incidencias.
- Estadísticas de funcionamiento.

## 3. Creación de un monitor

1. Pulsar Add New Monitor.
2. Seleccionar el tipo de monitor HTTP(s).
3. Introducir un nombre identificativo.
4. Introducir la URL del servicio.
5. Establecer el intervalo de comprobación.
6. Pulsar Save.

Uptime Kuma comprobará periódicamente la disponibilidad del servicio.

## 4. Estados de monitorización

| Estado | Significado |
| --- | --- |
| UP | Servicio disponible. |
| DOWN | Servicio no disponible o comprobación fallida. |
| PENDING | Comprobación pendiente. |
| MAINTENANCE | Servicio en mantenimiento. |

## 5. Configuración de notificaciones

Uptime Kuma permite enviar alertas mediante diferentes plataformas, como Discord, Telegram o correo electrónico.

Desde Settings y Notifications podemos añadir un sistema de notificaciones y asociarlo a los monitores correspondientes.

## 6. Resolución de problemas

### El servicio no responde

Comprobar el estado del contenedor:

```bash
docker ps
```

Consultar los registros:

```bash
docker logs --tail 50 p10_uptime_kuma
```

Comprobar la respuesta HTTP local:

```bash
curl -I http://127.0.0.1:3001
```

### Error HTTP 400 en Nextcloud

Durante la revisión de los registros se detectaron respuestas HTTP 400 en el monitor NextCloud-Sauron.

Una posible causa es que la URL utilizada no coincida con los dominios autorizados en Nextcloud.

Para diagnosticar esta incidencia debemos revisar:

- La URL configurada en el monitor.
- Los dominios de confianza de Nextcloud.
- La configuración del proxy inverso.
- Los registros del servicio.

### Error 502 Bad Gateway

Comprobar que Uptime Kuma y Nginx Proxy Manager están conectados a la red proxy-net.

```bash
docker network inspect proxy-net
```

Revisar el nombre del contenedor y el puerto 3001 en la configuración del proxy.

## 7. Buenas prácticas

- Utilizar contraseñas seguras.
- Mantener el servicio actualizado.
- Realizar copias de seguridad.
- Revisar periódicamente las incidencias.
- Utilizar conexiones HTTPS.
- No publicar credenciales en GitHub.
