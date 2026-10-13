# Operación del laboratorio Docker

## Preparación

Usar Linux o WSL, Python 3, Docker Engine con Compose v2 y GNU Make para el flujo contenedorizado. Elegir un host de laboratorio administrado, comprobar espacio/puertos y revisar `.env.example` sin publicar sus valores reales.

El modo Python `--solo-generar` del README crea archivos sin operar Docker. El modo Make monta el socket Docker incluso para generación: no tiene el mismo aislamiento.

## Flujo completo con proxy

Desde la raíz clonada, en un host autorizado para iniciar servicios:

```bash
cp proxy/.env.example proxy/.env
# Editar proxy/.env con valores locales antes de continuar.
docker network create proxy_n8n_net
docker compose -f proxy/docker-compose.yml --env-file proxy/.env config --quiet
docker compose -f proxy/docker-compose.yml --env-file proxy/.env up -d
cd automatizacion
make build
make crear nombre=demo_static_full stack=static_nginx
```

Crear `proxy_n8n_net` solo si no existe (`docker network inspect proxy_n8n_net`). El generador copia una plantilla, configura variables, crea la red, modifica el Compose del proxy, levanta el stack y conecta/reinicia el proxy. DNS, proxy host y TLS siguen siendo pasos manuales.

## Comprobación

Desde la raíz del repositorio:

```bash
docker compose -f demo_static_full/docker-compose.yml ps
docker compose -f demo_static_full/docker-compose.yml logs --tail 50
docker network inspect proxy_demo_static_full_net
```

Comprobar aplicación y proxy en la misma red. Después configurar el proxy host y probar una respuesta HTTP. Running no garantiza funcionamiento ni conexión a una base de datos.

Para Portainer: `docker compose -f portainer/docker-compose.yml up -d`; panel en `https://127.0.0.1:9443`. Monitoring no se inicia desde esta copia hasta completar sus archivos faltantes.

## Fallas y recuperación

| Síntoma | Revisión |
|---|---|
| No encuentra plantillas | PROJECTS_BASE_DIR debe apuntar a la raíz con automatizacion/templates. |
| Destino existente | Elegir otro nombre; no sobrescribir trabajo previo. |
| Permission denied del socket | Revisar permisos/grupo Docker del operador. |
| Red externa ausente | Inspeccionar y crear solo la red prevista. |
| Proxy ausente | Comprobar contenedor infra_nginx_proxy y Compose del proxy. |
| Fallo después de generar | Inspeccionar carpeta, red y Compose: no hay rollback automático. |

Antes del modo completo, guardar una copia del Compose del proxy. Si falla, conservar logs, detener únicamente el stack nuevo y revisar referencias a su red. No restaurar una copia antigua sobre cambios concurrentes.

`docker compose -f demo_static_full/docker-compose.yml down` retira contenedores del stack, pero no su red externa ni referencias del proxy. Retirar esas referencias solo tras comprobar que ningún otro servicio las utiliza. No usar `down -v` salvo autorización para perder datos persistentes.
