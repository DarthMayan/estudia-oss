# Paperless-ngx

## Nombre y descripción breve

**Paperless-ngx** es un sistema de gestión documental de código abierto enfocado en la **digitalización y organización de documentos escaneados o en PDF**. Su característica principal es el uso de reconocimiento óptico de caracteres (OCR) para indexar automáticamente el contenido de los documentos al momento de subirlos, permitiendo búsqueda de texto completo en todo el archivo.

Es un fork comunitario activo del proyecto original Paperless (descontinuado), y es una de las herramientas más populares del ecosistema *self-hosted* (auto-hospedado) para hogares y pequeñas organizaciones.

---

## Licencia OSS

| Componente | Licencia |
|------------|----------|
| Paperless-ngx | GNU GPL v3 |

Completamente de código abierto, mantenido por la comunidad sin respaldo comercial directo. No existe versión de pago ni restricciones de uso.

---

## Comunidad activa

- **Repositorio:** [github.com/paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) — más de 22 000 estrellas en GitHub
- Comunidad muy activa en GitHub Discussions y en Reddit (r/selfhosted, r/paperlessngx)
- Actualizaciones frecuentes con versiones mensuales
- Sostenido enteramente por contribuidores voluntarios; sin empresa detrás
- Amplia documentación de configuraciones avanzadas generada por la comunidad

---

## Documentación disponible

- Documentación oficial en [docs.paperless-ngx.com](https://docs.paperless-ngx.com), clara y bien organizada
- Guías de despliegue con Docker Compose incluidas desde el inicio
- Wiki comunitaria con casos de uso y configuraciones avanzadas
- Documentación disponible únicamente en inglés

---

## Curva de aprendizaje

| Nivel | Contenido | Tiempo estimado |
|-------|-----------|-----------------|
| **Básico** | Instalar y empezar a subir documentos | 1–3 horas |
| **Intermedio** | Configurar etiquetas automáticas, correspondientes y reglas de ingesta | 1–2 días |
| **Avanzado** | Integración con escáneres físicos, webhooks y flujos personalizados | 1 semana |

**Curva de aprendizaje: baja.** Es uno de los proyectos self-hosted más accesibles del ecosistema; el primer uso puede lograrse en menos de una hora.

---

## Compatibilidad con el entorno de Estud-IA

| Criterio | Evaluación |
|----------|------------|
| Corre completamente on-premise | ✅ Diseñado para auto-hospedaje |
| Compatible con Docker | ✅ Despliegue oficial con Docker Compose |
| Sin datos al exterior | ✅ Todo el OCR y procesamiento es local |
| Colaboración activa entre múltiples usuarios | ⚠️ Soporte multiusuario básico; no es su caso de uso principal |
| Gestión de materiales académicos activos | ❌ Optimizado para archivo y consulta, no para trabajo colaborativo |
| Integración con flujos educativos (LMS, IA) | ❌ Sin integraciones nativas con herramientas educativas o modelos de IA |
| Adecuado para reemplazar gestión documental colaborativa | ❌ Su enfoque es el archivo de documentos, no la plataforma de trabajo |

---

## Veredicto final

> **❌ DESCARTADA**
>
> Paperless-ngx es excelente para digitalizar y archivar documentos físicos escaneados, pero Estud-IA necesita una plataforma de colaboración documental activa: docentes que suben presentaciones, estudiantes que acceden a materiales, equipos que comparten versiones de documentos en tiempo real. Nextcloud cubre ese caso de uso con mucho mayor profundidad. Paperless-ngx podría ser útil como herramienta complementaria de archivo histórico en el futuro, pero no como solución principal de gestión documental.
