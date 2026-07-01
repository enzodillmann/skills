# ¿Qué es la skill `rails-testing`?

## Concepto general

Una **skill** en Claude Code es un archivo (`SKILL.md`) con instrucciones especializadas que Claude carga cuando detecta que la tarea del usuario coincide con la descripción de esa skill. Funciona como una guía de conocimiento específico que Claude sigue al pie de la letra mientras esa skill está activa, en lugar de depender únicamente de su conocimiento general.

`rails-testing` es una skill enfocada en **testing de aplicaciones Ruby on Rails**, específicamente con el framework **RSpec**, y complementada con herramientas del ecosistema como:

- **Capybara**: para tests de integración/sistema que simulan el comportamiento del usuario en el navegador.
- **FactoryBot**: para generar datos de prueba de forma programática (en vez de fixtures estáticos).

El contenido de la skill está basado en [BetterSpecs](https://www.betterspecs.org/), una guía muy conocida en la comunidad Ruby que recopila convenciones de estilo y buenas prácticas para escribir specs claros, rápidos y mantenibles.

## ¿Cuándo se activa?

La activación de una skill depende del campo `description` en el frontmatter de `SKILL.md`. En este caso, la descripción le indica a Claude que debe activar `rails-testing` cuando el usuario:

1. Quiera **escribir, revisar o mejorar tests en Rails**.
2. Mencione explícitamente **RSpec, Capybara o FactoryBot**.
3. Pregunte cómo **estructurar** specs, contexts, ejemplos compartidos (shared examples), factories o mocks.
4. Pida ayuda con **TDD** (Test-Driven Development) o **cobertura de tests**.
5. Use palabras clave típicas de RSpec como `describe`, `context`, `it`, `let`, `subject`, `expect`.

Ejemplos de mensajes del usuario que dispararían esta skill:

- "Ayudame a escribir los tests para este modelo de Rails."
- "¿Cómo debería estructurar los contexts de este spec?"
- "Revisá este archivo `user_spec.rb` y decime si sigue las mejores prácticas."
- "¿Cuándo conviene usar `let` en vez de una variable de instancia?"

## ¿Qué NO hace la skill?

- No es un generador automático de tests: no escanea el código de la aplicación por sí sola ni corre los tests. Es una **guía de criterios** que Claude aplica al razonar y escribir código.
- No reemplaza el conocimiento general de Ruby on Rails ni de testing; lo **complementa** con un conjunto de reglas de estilo muy específicas y opinionadas (las de BetterSpecs).
- No cubre en profundidad otros frameworks de testing de Ruby como Minitest — está pensada específicamente para RSpec.

## Objetivo final

El objetivo declarado en `SKILL.md` es que los tests resultantes sean:

- **Claros**: fáciles de leer y entender qué se está probando.
- **Rápidos**: que no generen más datos ni dependencias de las necesarias.
- **Mantenibles**: usando abstracciones como `let`, `subject` y shared examples para evitar duplicación.
- **Confiables**: testeando comportamiento real por sobre mocks siempre que sea posible.

Para el detalle de cómo se usa esta skill en la práctica, ver [`02-como-se-usa.md`](./02-como-se-usa.md). Para el detalle de cada regla, ver [`03-buenas-practicas.md`](./03-buenas-practicas.md).
