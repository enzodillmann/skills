# Cómo se usa la skill `rails-testing`

## Activación automática

En el uso normal dentro de Claude Code, **no hace falta invocar la skill manualmente**. Claude evalúa el contenido del mensaje del usuario contra la `description` del frontmatter de `SKILL.md` y, si hay coincidencia temática, la carga automáticamente antes de responder.

Por ejemplo, si el usuario escribe:

> "Necesito testear el método `#calculate_total` de mi modelo `Order`, ¿cómo lo estructuro?"

Claude detecta las palabras clave relacionadas con testing en Rails/RSpec y carga `rails-testing` para aplicar sus reglas al redactar la respuesta.

## Invocación explícita

También se puede invocar la skill de forma explícita escribiendo `/rails-testing` como si fuera un comando. Esto fuerza la carga de la skill independientemente de si el mensaje "calzaba" con la descripción automática.

## Qué pasa una vez que la skill está cargada

Una vez activa, Claude usa el contenido completo de `SKILL.md` como **contexto de referencia obligatorio**. Esto significa que, al escribir o revisar specs, va a:

1. **Nombrar los `describe` según la convención Ruby**: `.metodo` para métodos de clase, `#metodo` para métodos de instancia (ver regla 1).
2. **Organizar la lógica condicional en `context`**, con descripciones que arrancan con "when", "with" o "without" (regla 2).
3. **Mantener las descripciones cortas** (menos de 40 caracteres) dividiendo casos largos en contexts (regla 3).
4. **Limitar cada test a una sola expectativa** en tests unitarios, permitiendo agrupar expectativas en tests de integración (regla 4).
5. **Cubrir casos borde e inválidos**, no solo el camino feliz (regla 5).
6. **Usar siempre `expect`/`is_expected.to`**, nunca la sintaxis vieja `should` (regla 6).
7. **Usar `subject`** para evitar repetir el objeto bajo prueba (regla 7).
8. **Preferir `let`/`let!` sobre variables de instancia** en bloques `before` (regla 8).
9. **Evitar el abuso de mocks**, privilegiando comportamiento real salvo con servicios externos (regla 9).
10. **Crear solo los datos estrictamente necesarios** en cada test (regla 10).
11. **Usar FactoryBot en lugar de fixtures** (regla 11).
12. **Usar matchers legibles** de RSpec en vez de lógica custom (regla 12).
13. **Extraer lógica repetida en shared examples** (regla 13).
14. **Priorizar tests de integración** (RSpec + Capybara) sobre tests de controllers (regla 14).
15. **Redactar las descripciones en tercera persona, presente**, sin `should` (regla 15).
16. **Stubear requests HTTP externas** con webmock o VCR (regla 16).

## Ejemplo de flujo de uso

**Usuario:**
> "Escribime el spec del controller `DevicesController#destroy`."

**Lo que hace Claude con la skill activa:**

1. Arranca con `describe '#destroy' do`.
2. Define contexts como `context 'cuando el recurso existe'` y `context 'cuando el recurso no existe'`.
3. Usa `let` para el recurso y `let!` si necesita poblar la base antes del test.
4. Escribe expectativas puntuales (`it { is_expected.to respond_with 200 }`) en vez de tests largos con múltiples asserts, salvo que sea un test de integración.
5. Si el controller depende de un servicio externo, sugiere mockearlo o usar `webmock`/`VCR` en vez de golpear el servicio real.
6. Evita usar fixtures y en cambio usa `FactoryBot.create :device`.

## Cómo interpretar las recomendaciones

Es importante recordar que estas son **reglas de estilo y convención**, no restricciones técnicas del lenguaje. Si el equipo del usuario tiene sus propias convenciones (por ejemplo, permiten `should` por razones históricas, o prefieren tests de controller sobre tests de integración), esas preferencias del proyecto real deberían primar por sobre la guía genérica de la skill. La skill sirve como **default razonable**, no como regla inquebrantable.

## Relación con los evals

La skill incluye una carpeta `evals/` con casos de prueba (`evals.json`) que sirven para verificar que Claude aplica correctamente las reglas de `SKILL.md` cuando la skill está activa. Ver [`04-evals.md`](./04-evals.md) para más detalle.
