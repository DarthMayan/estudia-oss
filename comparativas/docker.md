# Docker + Docker Compose

## Nombre y descripción breve

**Docker** es una plataforma de contenerización que permite empaquetar aplicaciones junto con todas sus dependencias en unidades portátiles llamadas *contenedores*. Cada contenedor es un proceso aislado que corre de forma idéntica en cualquier servidor Linux, sin importar la distribución o configuración del sistema operativo base.

**Docker Compose** es la herramienta complementaria que permite definir y gestionar aplicaciones multicontenedor mediante un único archivo YAML (`docker-compose.yml`). Con un solo comando (`docker compose up`) se levantan todos los servicios configurados, con sus redes, volúmenes y variables de entorno.

---

## Licencia OSS

| Componente | Licencia |
|------------|----------|
| Docker Engine (Moby) | Apache 2.0 |
| Docker Compose | Apache 2.0 |
| Docker CLI | Apache 2.0 |

El motor de Docker (conocido como Moby) y la CLI son completamente de código abierto. Docker Desktop tiene restricciones para uso comercial en empresas grandes, pero no es necesario para un entorno de servidores Linux.

---

## Comunidad activa

- **Repositorio principal:** [github.com/moby/moby](https://github.com/moby/moby) — más de 68 000 estrellas en GitHub
- Más de 14 millones de imágenes públicas disponibles en Docker Hub
- Actualizaciones frecuentes con ciclos de lanzamiento estables y predecibles
- Comunidad masiva en Stack Overflow, Reddit (r/docker), Discord y foros oficiales
- Respuestas a preguntas comunes en horas; documentación de errores muy extensa

---

## Documentación disponible

- Documentación oficial completa en [docs.docker.com](https://docs.docker.com), disponible en inglés y parcialmente en español
- Guías de inicio rápido, tutoriales interactivos y referencia completa de la CLI
- Documentación de Docker Compose con ejemplos de casos de uso reales
- Cientos de cursos gratuitos en YouTube, freeCodeCamp, Udemy y plataformas universitarias

---

## Curva de aprendizaje

| Nivel | Contenido | Tiempo estimado |
|-------|-----------|-----------------|
| **Básico** | Instalar Docker, correr contenedores desde imágenes públicas | 1–2 horas |
| **Intermedio** | Escribir un `docker-compose.yml` para múltiples servicios | 1–2 días |
| **Avanzado** | Optimizar imágenes, configurar networking y preparar producción | 1–2 semanas |

**Curva de aprendizaje: baja a moderada.** Cualquier persona con conocimientos básicos de terminal puede levantar un entorno multicontenedor en su primer día.

---

## Compatibilidad con el entorno de Estud-IA

| Criterio | Evaluación |
|----------|------------|
| Corre completamente on-premise en servidor Linux | ✅ Sí, en cualquier distribución Linux moderna |
| No requiere conexión continua a servicios externos | ✅ Las imágenes se descargan una sola vez; luego operan sin Internet |
| Compatible con Nextcloud | ✅ Imagen oficial disponible en Docker Hub |
| Compatible con PostgreSQL y Redis | ✅ Imágenes oficiales, ampliamente documentadas |
| Compatible con Ollama | ✅ Imagen oficial con soporte para CPU y GPU |
| Mantenible por un equipo pequeño | ✅ Un único archivo YAML describe toda la infraestructura |
| Permite aislar servicios entre sí | ✅ Cada contenedor tiene su red y sistema de archivos propio |

---

## Veredicto final

> **✅ SELECCIONADA**
>
> Docker + Docker Compose es la herramienta central de infraestructura de Estud-IA. Permite desplegar todos los servicios de la plataforma (Nextcloud, Ollama, PostgreSQL) de forma reproducible y aislada dentro del servidor institucional, sin dependencias externas y con una curva de aprendizaje manejable para el equipo de operaciones.
