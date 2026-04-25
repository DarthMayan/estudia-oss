# Nextcloud

## Nombre y descripción breve

**Nextcloud** es una plataforma de colaboración y almacenamiento de archivos de código abierto que permite a cualquier organización alojar su propio servicio de gestión documental en sus propios servidores, sin depender de proveedores externos como Google Drive o Microsoft OneDrive.

Además de la gestión de archivos, ofrece: calendario, contactos, videoconferencias, edición colaborativa de documentos en línea y una API extensible que permite a otros servicios interactuar con los documentos almacenados. Todo esto puede ejecutarse de forma completamente aislada de Internet.

---

## Licencia OSS

| Componente | Licencia |
|------------|----------|
| Nextcloud Server | GNU AGPL v3 |
| Aplicaciones de la tienda oficial | Varía (mayoritariamente AGPL v3 o MIT) |
| Clientes de escritorio y móvil | GNU GPL v2 |

Completamente de código abierto. Existe una versión Nextcloud Enterprise con soporte comercial y funcionalidades adicionales de cumplimiento, pero el servidor base es libre y funcional para todos los casos de uso de Estud-IA.

---

## Comunidad activa

- **Repositorio principal:** [github.com/nextcloud/server](https://github.com/nextcloud/server) — más de 26 000 estrellas en GitHub
- Foro oficial en [help.nextcloud.com](https://help.nextcloud.com) con más de 300 000 publicaciones
- Más de 400 aplicaciones disponibles en la tienda oficial de Nextcloud
- Actualizaciones frecuentes: versión mayor anual, parches de seguridad mensuales
- Comunidad activa en Reddit (r/NextCloud) y grupos en Telegram

---

## Documentación disponible

- Documentación de administración en [docs.nextcloud.com](https://docs.nextcloud.com) con guías detalladas para instalación, configuración y actualización
- API REST y WebDAV completamente documentadas para integraciones con otros servicios
- Guías oficiales de despliegue con Docker, Kubernetes y bare metal
- Documentación parcialmente traducida al español; comunidad activa en foros hispanohablantes

---

## Curva de aprendizaje

| Nivel | Contenido | Tiempo estimado |
|-------|-----------|-----------------|
| **Básico** | Desplegar con Docker y crear cuentas de usuario | 2–4 horas |
| **Intermedio** | Configurar almacenamiento externo, apps adicionales, cuotas | 1–3 días |
| **Avanzado** | Tuning de rendimiento, integración con LDAP/SSO, clustering | 1–2 semanas |

**Curva de aprendizaje: baja a moderada.** La interfaz web es intuitiva para usuarios finales y el despliegue con Docker es sencillo para el equipo técnico.

---

## Compatibilidad con el entorno de Estud-IA

| Criterio | Evaluación |
|----------|------------|
| Corre completamente on-premise | ✅ Diseñado específicamente para auto-hospedaje |
| Ningún dato sale del servidor institucional | ✅ Sin telemetría obligatoria; puede operar totalmente aislado de Internet |
| Compatible con Docker | ✅ Imagen oficial en Docker Hub (`nextcloud:27`) |
| Compatible con PostgreSQL como base de datos | ✅ Soporte nativo y recomendado para producción |
| API REST para integración con otros servicios | ✅ REST API y WebDAV completamente documentados |
| Gestión documental colaborativa para uso académico | ✅ Versionado de archivos, carpetas compartidas, edición en línea |
| Compatible con modelos de IA locales (Ollama) | ✅ La API permite que otros servicios accedan a los documentos localmente |

---

## Veredicto final

> **✅ SELECCIONADA**
>
> Nextcloud es la solución de gestión documental de Estud-IA. Permite a docentes y estudiantes subir, organizar y compartir materiales académicos sin que ningún archivo abandone el servidor institucional. Su API REST permite que los demás servicios de la plataforma, como el motor de IA local Ollama, accedan a los documentos para procesarlos sin enviarlos al exterior.
