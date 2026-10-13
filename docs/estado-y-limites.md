# Estado de la copia pública y límites

Revisión local del 12 de octubre de 2026. La validación técnica existente registra pruebas anteriores; este documento identifica qué puede reproducirse con los archivos actuales.

| Módulo | Disponible | Límite |
|---|---|---|
| Generador | Python, Dockerfile, Makefile y 15 plantillas. | Genera secretos locales; no tiene rollback transaccional. |
| Proxy | Compose y variables de ejemplo. | Requiere red externa, DNS y TLS configurados por el operador. |
| Portainer | Compose con panel en localhost. | Acceso al socket da control sobre Docker. |
| Trivy | Compose, configuración y scripts. | Ejecutar el contenedor no prueba remediación de hallazgos. |
| Monitoring | Configuraciones y reglas Prometheus/Alertmanager. | Faltan Compose y dashboard exportado; no ejecutable completo desde esta copia. |
| n8n | Compose y variables de ejemplo. | Servicio auxiliar; revisar su autenticación antes de exposición real. |

## Decisiones y riesgos

- Un host Docker: sin alta disponibilidad entre servidores.
- `--solo-generar` evita redes y contenedores; crea archivos y `.env` en el destino.
- El modo completo modifica el Compose compartido del proxy y reinicia `infra_nginx_proxy`, pudiendo afectar otras aplicaciones.
- El generador deja recursos parciales si una etapa falla; no realiza limpieza automática.
- No ejecutar dos generaciones simultáneas sobre el mismo Compose del proxy.
- Los paneles se acceden por localhost/túnel; los puertos 80/443 del proxy son públicos si el host los permite.
- Socket Docker, incluso montado como read-only, no equivale a una API limitada a lectura.
- Secretos `.env` quedan fuera de Git; en POSIX el generador aplica permisos 0600. Esto no sustituye un gestor de secretos.

## Evidencia y pendientes

Comprobación del 12-10-2026: las 15 plantillas se generaron en una carpeta temporal con `--solo-generar` y validaron con `docker compose config --quiet`. También se comprobó el rechazo de destinos existentes y la equivalencia de lógica del generador tras agregar comentarios. No se crearon redes ni contenedores; esta prueba no es una validación de runtime.

La validación histórica documenta generación de 15 plantillas, Compose y ejecución de módulos. Sus pruebas de Monitoring no se pueden repetir mientras falte el Compose. Conservar ese antecedente sin presentarlo como una comprobación vigente.

Pendientes: completar Monitoring con validación de runtime, adjuntar capturas sanitizadas al repositorio, registrar versiones/entorno de benchmarks, validar el acceso por dominio/TLS y mejorar recuperación del generador. CI/CD, backups restaurados y alta disponibilidad no se atribuyen a esta copia sin sus artefactos y pruebas.
