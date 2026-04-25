# Mayan EDMS

## Nombre y descripción breve

**Mayan EDMS** (Electronic Document Management System) es un sistema de gestión documental empresarial de código abierto enfocado en la captura, indexación, búsqueda, flujos de aprobación y retención de documentos. Está orientado a organizaciones con requerimientos estrictos de cumplimiento normativo: contratos, facturas, documentos legales, expedientes de empleados y similares.

Entre sus características destacan el reconocimiento óptico de caracteres (OCR) para indexar el contenido de los documentos, flujos de trabajo (workflows) configurables, firma electrónica y auditoría exhaustiva de quién accedió a qué documento y cuándo.

---

## Licencia OSS

| Componente | Licencia |
|------------|----------|
| Mayan EDMS | Apache 2.0 |

De código abierto y sin restricciones comerciales para uso propio. El proyecto es mantenido por Mayan EDMS LLC, con un modelo de negocio basado en soporte profesional y servicios de implementación.

---

## Comunidad activa

- **Repositorio:** [gitlab.com/mayan-edms/mayan-edms](https://gitlab.com/mayan-edms/mayan-edms)
- Foro oficial en [forum.mayan-edms.com](https://forum.mayan-edms.com)
- Lista de correo y canal de chat (Matrix) para soporte comunitario
- Comunidad considerablemente más pequeña que Nextcloud; actualizaciones regulares pero con un ritmo más lento
- Documentación técnica mantenida principalmente por el equipo núcleo

---

## Documentación disponible

- Documentación oficial en [docs.mayan-edms.com](https://docs.mayan-edms.com) bastante completa y bien organizada
- Guías de instalación con Docker Compose incluidas
- API REST documentada para integraciones
- Documentación disponible únicamente en inglés

---

## Curva de aprendizaje

| Nivel | Contenido | Tiempo estimado |
|-------|-----------|-----------------|
| **Básico** | Instalar, crear usuarios y subir documentos | 4–8 horas |
| **Intermedio** | Configurar flujos de trabajo, tipos de documento, etiquetas y permisos | 1–2 semanas |
| **Avanzado** | Integración con OCR personalizado, firma electrónica y workflows complejos | 1 mes o más |

**Curva de aprendizaje: moderada a alta.** La interfaz es funcional pero densa, con muchas opciones de configuración que pueden resultar abrumadoras para equipos sin experiencia en gestión documental empresarial.

---

## Compatibilidad con el entorno de Estud-IA

| Criterio | Evaluación |
|----------|------------|
| Corre completamente on-premise | ✅ Diseñado para auto-hospedaje |
| Sin datos al exterior | ✅ No requiere servicios externos para operar |
| Compatible con Docker | ✅ Despliegue recomendado vía Docker Compose |
| API REST para integración | ✅ API disponible y documentada |
| Colaboración en tiempo real entre usuarios | ❌ Enfocado en flujos de aprobación, no en colaboración activa |
| Adecuado para uso académico cotidiano | ⚠️ Orientado a compliance empresarial; interfaz poco amigable para estudiantes |
| Comunidad comparable a Nextcloud | ❌ Comunidad significativamente más pequeña |

---

## Veredicto final

> **❌ DESCARTADA**
>
> Mayan EDMS está optimizado para entornos corporativos con requerimientos de cumplimiento normativo estrictos (contratos, facturas, documentos legales). Las necesidades de Estud-IA en gestión documental son de colaboración académica activa: subir materiales de clase, compartir apuntes y versionar el plan de estudios. Para ese caso de uso, Nextcloud es más apropiado, más fácil de usar para usuarios finales y cuenta con una comunidad mucho más activa.
