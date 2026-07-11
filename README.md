# Capital-Flow-Intelligence-Engine
Estamos construyendo un motor de inteligencia de mercado que no intenta predecir el futuro; intenta entender cómo se mueve el capital para identificar oportunidades de inversión antes de que sean evidentes para la mayoría.
# CFIE — Capital Flow Intelligence Engine

CFIE es una plataforma modular de inteligencia cuantitativa diseñada para analizar acciones, criptomonedas, índices, materias primas y sectores mediante una arquitectura basada en evidencia, explicabilidad y comportamiento del capital.

Plataforma profesional de inteligencia de mercado.

> **No seguimos el precio. Seguimos el comportamiento del capital.**
> **CFIE no intenta predecir el futuro.**

> **CFIE intenta detectar cuándo existen suficientes evidencias objetivas de que el comportamiento del mercado está cambiando.**

> **Toda decisión deberá poder explicarse.**

> **Toda regla deberá validarse.**

> **Toda hipótesis deberá probarse.**

## Arquitectura

> Versión actual de la arquitectura: **v1.2**. El historial de cambios
> arquitectónicos se documenta en la cabecera de `docs/ARCHITECTURE.md`.

La arquitectura completa de CFIE se encuentra en:

- `docs/ARCHITECTURE.md`

Este documento describe:

- Pipeline de producción y su Orquestador (`cfie.pipeline`)
- Organización de paquetes
- Arquitectura modular y regla de motores puros
- Reglas de arquitectura (verificadas en CI con `import-linter`)
- Dependencias entre motores (tablas exhaustivas y normativas)
- Mecanismo de propagación `snapshot_id` / *as-of* **bitemporal**
  (point-in-time correctness sobre `event_time` + `knowledge_time`)
- Modos *replay* / *simulation* de la Knowledge Base
- Políticas de degradación y de relojes asíncronos del Capital Rotation
  Engine
- Contrato de explicabilidad (`Explanation`)
- Interfaz pública de lectura (`cfie.api`)

## Documentación

La documentación del proyecto se encuentra en la carpeta `docs/`.

- `docs/MASTER_SPECIFICATION.md` → Especificación funcional completa (v1.2).
- `docs/ARCHITECTURE.md` → Arquitectura, módulos y reglas de dependencia (v1.2).
- `docs/ROADMAP.md` → Epics, Sprints y planificación.
- `docs/CONTRIBUTING.md` → Normas para contribuir al proyecto.

## Principios no negociables

Los principios inmutables (cinco desde v1.2, incluido el nuevo principio de
protección estadística contra overfitting) se encuentran en:

- `docs/MASTER_SPECIFICATION.md`

## Desarrollo

Requisitos: Python ≥ 3.12 y [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv venv && source .venv/bin/activate
pre-commit install
```

Ciclo de calidad (idéntico al de CI):

```bash
ruff check src tests && ruff format --check src tests
mypy
lint-imports
pytest
```

## Metodología

Epics → Features → Issues (~1 h cada uno). Ningún Issue avanza sin
validación del anterior: Diseño → Implementación → Tests → Revisión →
Refactorización → Commit → Integración.
