# Guías de Usuario

Guías prácticas para usar los agentes de control de calidad.

---

## Agentes Disponibles

| Agente | Guía de Usuario | Guía de Adopción |
|--------|----------------|-----------------|
| CodeGuard | [codeguard.md](codeguard) | [adopcion-codeguard.md](adopcion-codeguard) |
| DesignReviewer | [designreviewer.md](designreviewer) | [adopcion-designreviewer.md](adopcion-designreviewer) |
| ArchitectAnalyst | [architectanalyst.md](architectanalyst) | [adopcion-architectanalyst.md](adopcion-architectanalyst) |

---

## Inicio Rápido

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/vvalotto/software_limpio.git
cd software_limpio

# Crear entorno virtual
python3.11 -m venv .venv
source .venv/bin/activate  # En Windows: .venv\Scripts\activate

# Instalar en modo desarrollo
pip install -e ".[dev]"
```

### Uso Básico

```bash
# CodeGuard - Análisis rápido pre-commit
codeguard .

# DesignReviewer - Análisis de diseño (bloquea si hay CRITICAL)
designreviewer src/

# ArchitectAnalyst - Análisis de arquitectura (solo informa)
architectanalyst src/
```

---

## Documentación Adicional

- [Especificación Técnica de Agentes](especificacion_agentes_calidad)
- [Catálogo de Métricas](Metricas_Clasificadas)
- [Teoría de Principios](fundamentos)

---

[← Volver a Documentación](https://github.com/vvalotto/software_limpio/blob/main/docs/README.md)
