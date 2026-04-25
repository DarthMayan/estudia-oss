# Kubernetes

## Nombre y descripción breve

**Kubernetes** (abreviado como K8s) es un sistema de orquestación de contenedores de código abierto, desarrollado originalmente por Google y donado a la **Cloud Native Computing Foundation (CNCF)** en 2014. Automatiza el despliegue, el escalado horizontal, el balanceo de carga, la recuperación ante fallos y la gestión del ciclo de vida de aplicaciones contenerizadas distribuidas en clústeres de múltiples nodos (servidores).

Es el estándar de la industria para despliegues a gran escala en la nube y en centros de datos empresariales.

---

## Licencia OSS

| Componente | Licencia |
|------------|----------|
| Kubernetes | Apache 2.0 |
| kubectl (CLI) | Apache 2.0 |
| Helm (gestor de paquetes K8s) | Apache 2.0 |
| K3s (distribución ligera) | Apache 2.0 |

Todo el ecosistema central de Kubernetes es de código abierto bajo la CNCF. Existen distribuciones gestionadas de pago (EKS, GKE, AKS), pero todas las piezas base son libres.

---

## Comunidad activa

- **Repositorio:** [github.com/kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) — más de 110 000 estrellas; uno de los proyectos OSS más activos del mundo
- Miles de contribuidores activos de Google, Red Hat, Microsoft, VMware y la comunidad independiente
- Slack oficial con más de 150 000 miembros registrados
- Conferencia anual KubeCon + CloudNativeCon con decenas de miles de asistentes
- Certificaciones profesionales reconocidas: CKA, CKAD, CKS

---

## Documentación disponible

- Documentación oficial en [kubernetes.io/docs](https://kubernetes.io/docs) con traducciones al español
- Tutoriales interactivos en el navegador en kubernetes.io/docs/tutorials
- Miles de cursos en Udemy, Linux Foundation, Pluralsight, YouTube
- Documentación de Helm y el catálogo de charts en [artifacthub.io](https://artifacthub.io)

---

## Curva de aprendizaje

| Nivel | Contenido | Tiempo estimado |
|-------|-----------|-----------------|
| **Básico** | Entender pods, deployments, services y namespaces | 1–2 semanas |
| **Intermedio** | Configurar ingress, persistent volumes, ConfigMaps, RBAC | 1–3 meses |
| **Avanzado** | Operar un clúster en producción con HA, monitoreo y autoscaling | 6 meses o más |

**Curva de aprendizaje: alta.** Kubernetes introduce una terminología propia extensa y una complejidad operativa significativa. En la industria existe un dicho: *"Kubernetes resuelve problemas que la mayoría de equipos aún no tienen"*.

---

## Compatibilidad con el entorno de Estud-IA

| Criterio | Evaluación |
|----------|------------|
| Corre completamente on-premise | ✅ Con K3s o kubeadm en servidores propios |
| No requiere conexión a servicios externos | ✅ Puede operar en redes completamente aisladas |
| Compatible con Nextcloud y Ollama | ✅ Existen Helm charts disponibles para ambos |
| Mantenible por un equipo pequeño sin experiencia en K8s | ❌ Requiere al menos un SRE o DevOps dedicado y con experiencia |
| Justificado para despliegue en 1 servidor por universidad | ❌ Exceso de ingeniería; K8s está diseñado para clústeres multi-nodo |
| Tiempo de implementación razonable para este proyecto | ❌ Configurarlo correctamente lleva semanas o meses |

---

## Veredicto final

> **❌ DESCARTADA**
>
> Kubernetes introduce una complejidad operativa que no está justificada en el modelo de despliegue actual de Estud-IA: un servidor por universidad cliente, sin necesidad de escalar a decenas de nodos ni orquestar cientos de servicios. Docker Compose cubre completamente las necesidades actuales con una fracción de la complejidad y el tiempo de implementación. Kubernetes sería candidato si el modelo de negocio evolucionara hacia despliegues multi-nodo o si el número de servicios por instancia creciera considerablemente.
