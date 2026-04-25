# Ecosistema de Infraestructura — Contribución de Diego Morales Gómez

> **Nota:** Este archivo documenta la propuesta correspondiente al área de **Infraestructura de servidores y Gestión documental**, a cargo de **Diego Morales Gómez**. El diagrama completo del ecosistema tecnológico de Estud-IA, que incluirá los componentes de IA (Joseph Arias) y seguridad (Salvador Padilla), se integrará en este repositorio cuando los demás integrantes suban sus contribuciones.

---

## Docker + Nextcloud: la columna vertebral documental de Estud-IA

### ¿Cómo trabajan juntos?

Docker y Nextcloud forman el núcleo de la infraestructura de Estud-IA dentro de cada servidor universitario. Su relación es directa:

- **Docker** es el entorno de ejecución que corre Nextcloud (y todos los demás servicios) como contenedores aislados dentro del servidor institucional.
- **Nextcloud** es la capa que los usuarios finales —docentes y estudiantes— ven y usan para gestionar sus documentos académicos.
- **PostgreSQL** almacena toda la información estructurada de Nextcloud: cuentas de usuario, permisos, metadatos de archivos y estructura de carpetas.
- **Redis** actúa como caché en memoria para acelerar las operaciones de Nextcloud: sesiones activas, colas de tareas en segundo plano y actualizaciones en tiempo real de la interfaz.

Esta combinación tiene tres ventajas directas para Estud-IA:

1. **Portabilidad:** El mismo `docker-compose.yml` despliega la plataforma completa en el servidor de cualquier universidad, sin importar su distribución Linux o configuración base.
2. **Aislamiento:** Cada servicio corre en su propio contenedor sin interferir con otros programas del servidor institucional.
3. **Reproducibilidad:** El estado completo del sistema queda definido en archivos de texto bajo control de versiones; cualquier incidente puede recuperarse repitiendo el despliegue.

---

### Componentes del ecosistema de infraestructura

| Servicio | Imagen Docker | Puerto | Rol dentro de Estud-IA |
|----------|--------------|--------|------------------------|
| **Docker Engine** | — | — | Motor de contenerización que orquesta todos los servicios |
| **Nextcloud** | `nextcloud:27` | 8081 | Interfaz web de gestión documental para docentes y estudiantes |
| **PostgreSQL** | `postgres:15` | 5432 (interno) | Base de datos relacional de Nextcloud |
| **Redis** | `redis:7` | 6379 (interno) | Caché de sesiones y cola de tareas en memoria |
| **Ollama** | `ollama/ollama` | 11434 (interno) | Motor de IA local que procesa documentos de Nextcloud |

---

## Diagrama del ecosistema de infraestructura

```mermaid
graph TD
    subgraph SERVIDOR["Servidor Institucional — Universidad"]
        direction TB

        subgraph DOCKER["Docker Engine"]
            direction LR

            NC["Nextcloud :8081\nInterfaz web documental"]
            PG["PostgreSQL :5432\nBase de datos"]
            RD["Redis :6379\nCaché y sesiones"]
            OL["Ollama :11434\nModelos de IA locales"]
        end

        NC -->|"Lee y escribe\nmetadatos"| PG
        NC -->|"Gestiona sesiones\ny tareas"| RD
        OL -->|"Solicita documentos\nvía API interna"| NC
    end

    USUARIO["Docente o Estudiante\nNavegador web"] -->|"HTTP — red interna\nde la universidad"| NC

    SERVIDOR -. "Sin conexión\nal exterior" .- EXTERIOR["Internet / Nube"]
```

---

## Flujo: un docente sube un documento

El siguiente flujo describe el ciclo completo de un archivo desde que el docente lo sube hasta que queda disponible para ser procesado por los servicios de IA de la plataforma.

```
1. El docente abre el navegador y accede a Nextcloud en http://servidor-universidad/
   └─ La petición viaja únicamente por la red interna de la institución

2. Nextcloud recibe el archivo y lo almacena en su volumen persistente
   └─ Guarda metadatos (nombre, propietario, fecha, permisos) en PostgreSQL

3. Nextcloud registra la operación en Redis
   └─ Otros usuarios con acceso a la carpeta ven el archivo en tiempo real

4. La API REST interna de Nextcloud expone el documento a los demás servicios
   └─ Ollama puede solicitar el contenido del documento para procesarlo localmente

5. En ningún paso el archivo ni sus metadatos abandonan el servidor institucional
   └─ Todos los contenedores están en una red bridge interna de Docker
```

### Por qué este flujo garantiza la privacidad de los datos

- Los contenedores Docker están conectados por una red `bridge` interna (`estudia-net`). Ningún servicio es accesible desde fuera del servidor salvo los puertos explícitamente expuestos en `docker-compose.yml`.
- Nextcloud puede configurarse para deshabilitar la telemetría de uso y las notificaciones de actualización automática desde Internet.
- PostgreSQL y Redis **no tienen puertos expuestos fuera de la red Docker interna**: solo Nextcloud puede comunicarse con ellos desde dentro del servidor.
- Los volúmenes persistentes almacenan los archivos directamente en el disco del servidor universitario, bajo control exclusivo de la institución.

---

## Próximos pasos — integración con los demás componentes

Una vez que los demás integrantes suban sus contribuciones al repositorio, este documento se ampliará para incluir:

| Componente pendiente | Integrante | Descripción |
|----------------------|------------|-------------|
| **Capa de IA** | Joseph Arias | Cómo Ollama recibe documentos de Nextcloud y devuelve respuestas procesadas localmente |
| **Capa de seguridad** | Salvador Padilla | Cifrado en tránsito, autenticación con LDAP/SSO y auditoría de acceso a documentos |
| **Diagrama completo** | Todos | Ecosistema integrado de Estud-IA con los tres componentes |
