# Guías de Usuario

Guías prácticas para usar los agentes de control de calidad.

---

## Agentes Disponibles

| Agente | Guía de Usuario | Guía de Adopción |
|--------|----------------|-----------------|
| CodeGuard | [codeguard.md](guias/codeguard) | [adopcion-codeguard.md](guias/adopcion-codeguard) |
| DesignReviewer | [designreviewer.md](guias/designreviewer) | [adopcion-designreviewer.md](guias/adopcion-designreviewer) |
| ArchitectAnalyst | [architectanalyst.md](guias/architectanalyst) | [adopcion-architectanalyst.md](guias/adopcion-architectanalyst) |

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

- [Especificación Técnica de Agentes](agentes/especificacion_agentes_calidad)
- [Catálogo de Métricas](metricas/Metricas_Clasificadas)
- [Teoría de Principios](teoria/fundamentos/README)

---

[← Volver a Documentación](README)
