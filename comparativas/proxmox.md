# Proxmox VE

## Nombre y descripción breve

**Proxmox Virtual Environment (Proxmox VE)** es una plataforma de virtualización empresarial de código abierto que combina dos tecnologías en una sola interfaz web: virtualización completa con **KVM** (Kernel-based Virtual Machine) y contenerización ligera con **LXC** (Linux Containers). Permite crear, administrar y monitorear máquinas virtuales y contenedores desde un panel centralizado, con funcionalidades de clustering, alta disponibilidad, snapshots y copias de seguridad automatizadas.

---

## Licencia OSS

| Componente | Licencia |
|------------|----------|
| Proxmox VE | GNU AGPL v3 |
| Sistema base | Debian GNU/Linux |

El software es libre y de código abierto. Proxmox ofrece suscripciones comerciales opcionales para acceder al repositorio empresarial y soporte técnico oficial, pero no son necesarias para instalar y usar la plataforma.

---

## Comunidad activa

- **Repositorio:** [github.com/proxmox](https://github.com/proxmox)
- Foros oficiales en [forum.proxmox.com](https://forum.proxmox.com) con más de 500 000 publicaciones acumuladas
- Wiki detallada mantenida conjuntamente por el equipo de Proxmox y la comunidad
- Canal de YouTube oficial con guías de instalación y configuración
- Comunidad activa en Reddit (r/Proxmox) y grupos de Telegram en español

---

## Documentación disponible

- Wiki oficial en [pve.proxmox.com/wiki](https://pve.proxmox.com/wiki/Main_Page) con cobertura exhaustiva de todas las funcionalidades
- Manuales de administración en PDF descargables por versión
- Tutoriales comunitarios para configuraciones avanzadas: clustering, alta disponibilidad, backup con PBS
- Documentación principalmente en inglés; comunidades activas en español en foros y YouTube

---

## Curva de aprendizaje

| Nivel | Contenido | Tiempo estimado |
|-------|-----------|-----------------|
| **Básico** | Instalar Proxmox y crear una máquina virtual sencilla | 2–4 horas |
| **Intermedio** | Configurar almacenamiento, redes virtuales (VLANs) y snapshots | 1–2 semanas |
| **Avanzado** | Clustering multi-nodo, alta disponibilidad y backup automatizado | 1 mes o más |

**Curva de aprendizaje: moderada a alta.** Requiere conocimientos de redes, almacenamiento y administración de sistemas Linux. No es una herramienta que un desarrollador sin experiencia en sysadmin pueda operar sin capacitación.

---

## Compatibilidad con el entorno de Estud-IA

| Criterio | Evaluación |
|----------|------------|
| Corre completamente on-premise | ✅ Diseñado para servidores físicos locales |
| No requiere conexión continua al exterior | ✅ Opera de forma completamente aislada una vez instalado |
| Puede correr Docker dentro de él | ✅ Docker funciona dentro de una VM o contenedor LXC en Proxmox |
| Mantenible por un equipo pequeño | ⚠️ Requiere un administrador de sistemas con experiencia en virtualización |
| Necesario para el alcance actual de Estud-IA | ❌ Añade una capa de complejidad que no aporta valor en este modelo de despliegue |

---

## Veredicto final

> **❌ DESCARTADA**
>
> Proxmox VE aporta una capa de virtualización completa que excede lo que Estud-IA necesita en esta etapa. El ecosistema de servicios de la plataforma corre perfectamente con Docker directamente sobre el sistema operativo del servidor universitario, sin necesidad de gestionar máquinas virtuales ni un hipervisor adicional. Podría reconsiderarse en el futuro si se requiere aislar instancias de múltiples instituciones en un mismo servidor físico compartido.
