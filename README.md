# Plataforma Docker Lab

Un laboratorio funcional para preparar, operar, monitorear y revisar entornos Docker desde un flujo más ordenado y reproducible.

El proyecto nació a partir de un prototipo desarrollado durante una práctica profesional. Reúne un generador de stacks basado en plantillas, administración visual, proxy inverso, monitoreo y revisión inicial de imágenes con Trivy.

> **Alcance honesto:** es un prototipo/laboratorio funcional sobre un único host Docker. No se presenta como una plataforma productiva terminada ni como una solución completa de seguridad o alta disponibilidad.

## Mi aporte y evidencia

Desarrollé el prototipo durante mi práctica profesional y lo utilicé como base de mi trabajo de título. Mi aporte reúne generación de stacks con Python, integración con el proxy, operación visual, monitoreo y documentación.

La medición de 35 minutos manuales en VPS a aproximadamente 1 minuto corresponde a pruebas controladas del trabajo de título. No es un benchmark repetido sobre cualquier equipo ni una medición nueva de esta copia pública.

**Estado de esta copia:** generador, plantillas, proxy, Portainer y módulo Trivy presentes. Monitoring conserva configuraciones Prometheus/Alertmanager, pero faltan su Compose y el dashboard exportado; su README histórico no constituye un despliegue reproducible completo. Consulta [estado y límites](docs/estado-y-limites.md).

## Inicio rápido sin modificar Docker

En Linux/WSL, clona el repositorio en una carpeta de laboratorio:

```bash
git clone https://github.com/Jose-DC/plataforma-docker-lab.git
cd plataforma-docker-lab
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install -r automatizacion/requirements.txt
PROJECTS_BASE_DIR="$PWD" python3 automatizacion/crearStack.py \
  -n demo_static -s static_nginx --solo-generar
docker compose -f demo_static/docker-compose.yml config --quiet
```

La generación crea `demo_static/` y su `.env`; no crea redes ni contenedores. La validación Compose no requiere daemon. El destino debe ser nuevo: el generador rechaza sobrescribir una carpeta existente.

Para ejecutar servicios, configurar proxy, comprobarlos y recuperar fallas, sigue [la guía de operación](docs/operacion.md). No empezar con todos los módulos a la vez.

## Por dónde empezar

Si es tu primera visita, esta es la ruta más corta para entender el proyecto:

1. Revisa la [validación técnica](docs/validacion-tecnica.md) para ver qué se comprobó realmente.
2. Explora [`automatizacion/`](automatizacion/) para conocer el generador y sus plantillas.
3. Consulta los módulos de [monitoreo](monitoring/), [Portainer](portainer/), [proxy inverso](proxy/) y [Trivy](security-trivy/).
4. Sigue el flujo de ejecución más abajo para levantar una prueba local.

## Problema que aborda

En entornos pequenos de laboratorio, desarrollo o apoyo operativo, levantar
servicios Docker de forma manual suele repetir pasos sensibles: preparar
variables, crear redes, publicar servicios, revisar logs, exponer paneles y
mantener documentacion minima. Cuando cada stack se arma de forma distinta, se
vuelve mas dificil diagnosticar, replicar o mantener el entorno.

Este proyecto propone una base ordenada para centralizar esas tareas: proxy,
gestion visual, monitoreo, escaneo de imagenes y generacion de stacks desde
plantillas reutilizables.

## Que resuelve

- Reduce repeticion al crear nuevos servicios Docker.
- Separa redes internas de redes de exposicion hacia el proxy inverso.
- Mantiene paneles administrativos ligados a localhost y acceso por tunel SSH.
- Agrega monitoreo base para host y contenedores.
- Incorpora revision inicial de imagenes con Trivy.
- Documenta limites, riesgos y pasos de operacion para no depender solo de
  conocimiento informal.

## Modos de uso

### Validacion local

En un equipo local, el proyecto sirve para comprobar que las plantillas,
redes, contenedores, variables y scripts funcionan correctamente. En este modo,
los servicios de aplicacion no publican puertos directamente al host; quedan
expuestos dentro de Docker y pueden conectarse al proxy por red interna.

Nginx Proxy Manager puede levantarse localmente para validar la conexion entre
contenedores, pero no reemplaza la configuracion real de dominio, DNS, IP
publica y certificados.

### Servidor con IP publica o dominio

El flujo completo con Nginx Proxy Manager esta pensado principalmente para un
servidor Linux: el proxy publica `80/443`, los servicios quedan en redes Docker
privadas y cada dominio/certificado se configura manualmente desde el panel.

En este modo el generador puede crear el entorno, crear la red externa,
registrarla en el compose del proxy, levantar el stack y conectar el proxy a la
red del proyecto.

## Alcance

- Administracion visual de contenedores con Portainer.
- Proxy inverso con Nginx Proxy Manager para exponer servicios mediante dominios y SSL.
- Monitoreo con Prometheus, Grafana, cAdvisor, Node Exporter y Alertmanager.
- Escaneo de imagenes locales con Trivy.
- Automatizacion con Python para generar estructuras base de nuevos stacks.
- Separacion de redes, volumenes y variables por servicio/proyecto.

## Validacion tecnica

La validacion local esta documentada en
[`docs/validacion-tecnica.md`](docs/validacion-tecnica.md). Hasta ahora se
comprobo la generacion de las 15 plantillas, la sintaxis del generador Python,
la validez de los archivos Docker Compose generados y pruebas históricas de runtime con
Docker Desktop/WSL. El estado actual de cada módulo se detalla en
[`docs/estado-y-limites.md`](docs/estado-y-limites.md).

Tambien se probo el flujo completo del generador con una plantilla
`static_nginx`, incluyendo creacion de red externa, registro en el proxy,
inicio del stack y conexion del contenedor de Nginx Proxy Manager a la red del
proyecto.

## Estructura del repositorio

```text
plataforma-docker/
|-- automatizacion/   # Script y plantillas para crear nuevos stacks
|-- monitoring/       # Prometheus, Grafana, cAdvisor, Node Exporter y Alertmanager
|-- n8n/              # Ejemplo de servicio n8n con PostgreSQL
|-- portainer/        # Portainer CE para gestion visual de contenedores
|-- proxy/            # Nginx Proxy Manager y base de datos
|-- security-trivy/   # Escaneo de imagenes Docker con Trivy
|-- docs/             # Validacion tecnica local
|-- .gitignore
`-- README.md
```

## Arquitectura general

```text
Usuario/Admin
    |
    | Tunel SSH para paneles administrativos
    v
Servidor Linux con Docker
    |
    |-- Proxy inverso: Nginx Proxy Manager
    |-- Gestion: Portainer CE
    |-- Monitoreo: Prometheus + Grafana + Alertmanager
    |-- Seguridad: Trivy
    |-- Automatizacion: Python + plantillas Docker Compose
    `-- Servicios/proyectos desplegados como stacks independientes
```

## Flujo esperado

1. Crear un nuevo stack desde una plantilla o de forma manual.
2. Definir variables locales en `.env` a partir de `.env.example`.
3. Levantar el servicio con Docker Compose.
4. Conectar el servicio al proxy inverso cuando corresponda.
5. Monitorear estado, logs y metricas.
6. Ejecutar revisiones de seguridad sobre imagenes Docker.

## Accesos administrativos

Los paneles administrativos se dejan ligados a `127.0.0.1` y se acceden mediante tunel SSH.

```bash
ssh -L 9443:127.0.0.1:9443 usuario@servidor    # Portainer
ssh -L 3000:127.0.0.1:3000 usuario@servidor    # Grafana
ssh -L 9090:127.0.0.1:9090 usuario@servidor    # Prometheus
ssh -L 9093:127.0.0.1:9093 usuario@servidor    # Alertmanager
ssh -L 81:127.0.0.1:81 usuario@servidor        # Nginx Proxy Manager
```

## Seguridad y versionado

- No subir archivos `.env` con credenciales reales.
- No versionar claves, tokens, certificados privados, respaldos ni datos persistentes.
- Mantener `.env.example` solo con valores de ejemplo.
- Revisar configuraciones antes de exponer servicios mediante proxy.
- Validar el uso de `/var/run/docker.sock`, ya que entrega control sobre el motor Docker del host.
- Publicar imagenes o capturas solo si no muestran dominios internos, IPs reales,
  usuarios, rutas privadas ni datos operacionales sensibles.

## Modulos

### `portainer/`

Panel local para administracion de contenedores, volumenes, redes, imagenes y stacks.

### `monitoring/`

Stack de observabilidad con Prometheus, Grafana, cAdvisor, Node Exporter y Alertmanager. Permite revisar metricas del host, contenedores y alertas basicas.

### `proxy/`

Proxy inverso basado en Nginx Proxy Manager. Centraliza dominios, certificados y publicacion de servicios.

### `security-trivy/`

Modulo para escanear imagenes Docker locales con Trivy y generar reportes de vulnerabilidades.

### `automatizacion/`

Script y plantillas para crear estructuras base de nuevos proyectos Docker de manera mas rapida.

### `n8n/`

Ejemplo de servicio desplegable dentro de la plataforma, con PostgreSQL y conexion esperada mediante proxy inverso.

## Estado del proyecto

Repositorio preparado como proyecto de portafolio. El alcance real es un
prototipo/laboratorio funcional sobre un unico host Docker, no una plataforma
productiva terminada.
