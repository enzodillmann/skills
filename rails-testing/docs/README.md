# Documentación de la skill `rails-testing` (Español)

Esta carpeta contiene la explicación en español de la skill `rails-testing`, cuyo contenido principal (`SKILL.md`) está en inglés. Acá vas a encontrar qué es esta skill, cómo funciona, cuándo se activa y el detalle de cada una de sus 16 buenas prácticas.

## Índice

- [`01-que-es-la-skill.md`](./01-que-es-la-skill.md) — Qué es una skill, para qué sirve `rails-testing` y cuándo se dispara automáticamente.
- [`02-como-se-usa.md`](./02-como-se-usa.md) — Cómo invocarla manualmente, cómo la usa Claude Code internamente y cómo interpretar sus recomendaciones.
- [`03-buenas-practicas.md`](./03-buenas-practicas.md) — Explicación en español de cada una de las 16 prácticas de BetterSpecs incluidas en `SKILL.md`, con ejemplos traducidos y comentados.
- [`04-evals.md`](./04-evals.md) — Qué son los evals de esta skill (`evals/evals.json`) y para qué se usan.

## Resumen rápido

`rails-testing` es una skill de Claude Code que actúa como una **guía de referencia** para escribir y revisar tests en Rails usando RSpec (con Capybara y FactoryBot como herramientas complementarias). Está basada en [BetterSpecs](https://www.betterspecs.org/), un compendio clásico de buenas prácticas de testing en la comunidad Ruby.

Cuando la skill está activa, Claude sigue las 16 reglas descritas en `SKILL.md` a la hora de:

- Escribir specs nuevos.
- Revisar o refactorizar specs existentes.
- Sugerir cómo estructurar `describe`, `context` e `it`.
- Decidir entre `let`, `let!`, `subject` y variables de instancia.
- Definir cuándo usar mocks, factories o shared examples.

Ver los documentos del índice para el detalle completo.
