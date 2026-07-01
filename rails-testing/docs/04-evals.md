# Los evals de `rails-testing`

## ¿Qué son los evals?

Dentro de `rails-testing/evals/evals.json` hay un conjunto de **casos de evaluación** que sirven para comprobar automáticamente que Claude aplica correctamente las reglas descritas en `SKILL.md` cuando la skill está activa. No son tests de RSpec en sí — son tests **sobre el comportamiento de la skill**.

Cada eval tiene esta estructura:

```json
{
  "id": 1,
  "prompt": "el mensaje que le mandaría un usuario a Claude",
  "expected_output": "descripción general de cómo debería verse una buena respuesta",
  "files": [],
  "expectations": [
    "lista de afirmaciones puntuales que la respuesta debería cumplir"
  ]
}
```

- **`prompt`**: simula una consulta real de un usuario pidiendo ayuda con tests de Rails.
- **`expected_output`**: resumen en lenguaje natural de qué se espera de la respuesta.
- **`files`**: archivos de contexto adicionales que se le pasarían a Claude junto con el prompt (en los tres evals actuales está vacío).
- **`expectations`**: una lista de chequeos concretos y verificables que se usan para puntuar si la respuesta de Claude cumplió con las buenas prácticas de la skill.

## Evals actuales

### Eval 1 — Refactor de un test viejo

**Prompt:** el usuario pega un test escrito con la sintaxis vieja (`should`, `before` + `@variable`, múltiples expectativas en un mismo `it`, `describe` mal nombrado) y pide mejorarlo.

**Qué verifica:**
- Que Claude renombre el `describe` a `#authenticate` (regla 1).
- Que reemplace `before`/`@variable` por `let` (regla 8).
- Que use `expect(...).to` en vez de `.should` (regla 6).
- Que las descripciones de los `it` no digan "should" (regla 15).
- Que cada test tenga una sola expectativa (regla 4).
- Que los contexts arranquen con "cuando"/"con"/"sin" (regla 2).

Este eval cubre, en un solo caso, la mayoría de las reglas de sintaxis y estructura básica de la skill.

### Eval 2 — Diseño de tests desde cero para un controller

**Prompt:** el usuario pide ayuda para testear el endpoint `DELETE /orders/:id` sin dar código previo, es decir, evalúa la capacidad de **proponer** una estructura de tests y no solo de corregir una existente.

**Qué verifica:**
- Que se propongan al menos 3 contextos: recurso encontrado, no encontrado y no perteneciente al usuario (regla 5).
- Que el `describe` esté bien nombrado (regla 1).
- Que los contexts usen la convención de "cuando" (regla 2).
- Que se sugiera FactoryBot en lugar de crear objetos a mano (regla 11).
- Que se use sintaxis `expect` (regla 6).
- Que se cubran los casos borde (regla 5).

### Eval 3 — Tests de integración con Capybara

**Prompt:** el usuario pide tests de integración para un flujo de login, para validar que Claude prioriza correctamente tests de integración sobre tests de controller (regla 14) y aplica las reglas de estilo dentro de ese contexto.

**Qué verifica:**
- Contextos separados para credenciales válidas e inválidas (regla 2).
- Uso de FactoryBot para crear el usuario (regla 11).
- Expectativas centradas en lo que **ve el usuario** (`have_content`, `have_css`), no en detalles internos del controller (regla 14).
- Uso de `let` en vez de `@variable` (regla 8).
- Que no se testee el controller directamente, sino el comportamiento visible.

## Para qué sirven en la práctica

Estos evals se usan para:

1. **Regresión**: si en el futuro se modifica el contenido de `SKILL.md`, correr estos evals ayuda a detectar si el cambio rompió algún comportamiento esperado.
2. **Validación de calidad**: sirven como criterio objetivo para medir si las respuestas de Claude, con la skill activa, realmente siguen las buenas prácticas de BetterSpecs o si hace falta reforzar alguna instrucción en `SKILL.md`.
3. **Documentación viva de casos de uso**: además de servir como test, cada eval es un ejemplo concreto de qué tipo de preguntas dispara esta skill y cómo se espera que se resuelvan (útil como referencia rápida, complementaria a [`02-como-se-usa.md`](./02-como-se-usa.md)).

## Nota

Como el resto de esta carpeta `docs/`, este documento es una traducción/explicación en español y **no reemplaza** el archivo fuente `evals/evals.json`, que es el que efectivamente se ejecuta o consulta al validar la skill. Si `evals.json` cambia, conviene revisar que esta explicación siga siendo precisa.
