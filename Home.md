# Software Limpio — Documentación

Framework de control de calidad automatizado para Python.
Tres agentes, tres niveles, un pipeline continuo.

| Agente | Nivel | Cuándo usar |
|---|---|---|
| [CodeGuard](guias/codeguard) | Código | Pre-commit (< 5s) |
| [DesignReviewer](guias/designreviewer) | Diseño | Pull Request (2-5 min) |
| [ArchitectAnalyst](guias/architectanalyst) | Arquitectura | Fin de sprint (10-30 min) |

## Secciones

- [Guías de Usuario](guias/README) — Instalación, uso y configuración de los tres agentes
- [Especificación Técnica](agentes/README) — Arquitectura interna y decisiones de diseño
- [Teoría](teoria/README) — Fundamentos, principios y marco conceptual
- [Métricas](metricas/README) — Catálogo completo con umbrales y herramientas

---

*Documentación sincronizada automáticamente desde el [repositorio principal](https://github.com/vvalotto/software_limpio).*
