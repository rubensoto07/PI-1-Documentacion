
# Arquitectura del sistema

## Infraestructura

El proyecto se encuentra alojado en un servidor VPS denominado sauron, con Debian como sistema operativo y Docker como plataforma de contenedores.

## Componentes

- VPS sauron: servidor que aloja los servicios.
- Docker: ejecución de contenedores.
- Docker Compose: gestión del despliegue.
- Nginx Proxy Manager: proxy inverso.
- Let's Encrypt: certificados TLS.
- Uptime Kuma: monitorización de servicios.
- Almacenamiento persistente: conservación de los datos.

## Diagrama de arquitectura

```mermaid
flowchart TD
    A[Usuario] -->|HTTPS| B[Dominio]
    subgraph VPS[Sauron - VPS Debian]
        subgraph Docker[Docker]
            C[Nginx Proxy Manager]
            D[Uptime Kuma]
            E[(Datos persistentes)]
            C --> D
            D --> E
        end
    end
    B --> C
    D -->|Monitorizacion| F[Servicios web]
    D -->|Monitorizacion| G[Servidores]
```

## Funcionamiento

El usuario accede mediante HTTPS al dominio configurado. Nginx Proxy Manager recibe las peticiones y las redirige al contenedor de Uptime Kuma.

Uptime Kuma realiza comprobaciones periodicas de los servicios monitorizados y almacena sus datos de forma persistente.

## Seguridad

- Comunicaciones cifradas mediante HTTPS.
- Autenticacion de usuarios.
- Aislamiento mediante contenedores.
- Gestion de certificados con Let's Encrypt.
