# Detalle de las 16 buenas prácticas de `rails-testing`

Este documento explica en español, con más contexto, cada una de las reglas que aparecen en `SKILL.md` (en inglés). Los ejemplos de código son los mismos que están en la skill, para que puedas ir y venir entre ambos archivos sin confusión.

---

## 1. Nombrá tus métodos con claridad

Convención estándar de Ruby para el primer argumento de `describe`:

- `.metodo` → método de **clase** (ej: `User.authenticate`).
- `#metodo` → método de **instancia** (ej: `user.admin?`).

```ruby
# Mal
describe 'el método authenticate del User' do
describe 'si el usuario es admin' do

# Bien
describe '.authenticate' do
describe '#admin?' do
```

**Por qué importa:** cuando corrés `rspec` y ves fallar `User .authenticate returns true`, sabés inmediatamente si el método fallido es de clase o de instancia, sin tener que abrir el archivo.

---

## 2. Usá contextos (`context`)

`context` es simplemente un alias de `describe`, pero se usa por convención para representar **condiciones o estados** distintos bajo los cuales se ejecuta el mismo comportamiento. Siempre debería arrancar con "cuando", "con" o "sin".

```ruby
context 'cuando está logueado' do
  it { is_expected.to respond_with 200 }
end

context 'cuando no está logueado' do
  it { is_expected.to respond_with 401 }
end
```

**Por qué importa:** separar por contexto hace que el output de RSpec se lea como una especificación legible ("cuando está logueado, responde 200"), en vez de una lista plana de asserts sueltos.

---

## 3. Mantené las descripciones cortas

Regla práctica: **menos de 40 caracteres** en la descripción de un `it`. Si necesitás más texto para explicar la condición, esa condición probablemente merece su propio `context`.

```ruby
# Mal
it 'tiene status 422 si se agregan parámetros inesperados' do

# Bien
context 'cuando no es válido' do
  it { is_expected.to respond_with 422 }
end
```

---

## 4. Una sola expectativa por test

En **tests unitarios (aislados)**, cada `it` debería verificar una única cosa. Esto facilita saber exactamente qué se rompió cuando falla un test.

```ruby
it { is_expected.to respond_with_content_type(:json) }
it { is_expected.to assign_to(:resource) }
```

En **tests de integración** (que tocan base de datos o servicios externos), sí está permitido agrupar varias expectativas en un mismo `it`, porque el costo de montar el escenario (setup) es alto y repetirlo por cada expectativa sería ineficiente.

```ruby
it 'crea el recurso' do
  expect(response).to respond_with_content_type(:json)
  expect(response).to assign_to(:resource)
end
```

---

## 5. Testeá todos los casos posibles

No alcanza con testear el "camino feliz". Hay que cubrir:

- El caso donde el recurso **existe**.
- El caso donde el recurso **no existe** (404).
- El caso donde el recurso **existe pero no le pertenece al usuario actual** (también debería dar 404, no 403, para no filtrar información sobre la existencia del recurso).

```ruby
describe '#destroy' do
  context 'cuando el recurso existe' do
    it 'responde con 200'
    it 'muestra el recurso'
  end

  context 'cuando el recurso no existe' do
    it 'responde con 404'
  end

  context 'cuando el recurso no pertenece al usuario' do
    it 'responde con 404'
  end
end
```

---

## 6. Usá la sintaxis `expect` (nunca `should`)

RSpec tuvo históricamente dos sintaxis: la vieja `should` (monkey-patching sobre `Object`) y la moderna `expect`. La sintaxis `should` está deprecada porque modifica todos los objetos del sistema, lo cual puede generar conflictos raros. En proyectos nuevos, usá siempre `expect`.

```ruby
# Bien
it 'crea el recurso' do
  expect(response).to respond_with_content_type(:json)
end
```

Para expectativas de una sola línea sobre el `subject` implícito, usá `is_expected.to` (que es azúcar sintáctico de `expect(subject).to`):

```ruby
context 'cuando no es válido' do
  it { is_expected.to respond_with 422 }
end
```

Para forzar esta convención en todo el proyecto, se configura en `spec_helper.rb`:

```ruby
RSpec.configure do |config|
  config.expect_with :rspec do |c|
    c.syntax = :expect
  end
end
```

---

## 7. Usá `subject`

Cuando varios tests verifican distintos aspectos del **mismo objeto**, definirlo como `subject` evita repetirlo en cada `it`.

```ruby
subject { assigns('message') }
it { is_expected.to match /nació en Billyville/ }
```

También se puede nombrar el subject, lo cual mejora la legibilidad cuando el nombre por defecto (`subject`) no es descriptivo:

```ruby
subject(:heroe) { Heroe.first }
it "lleva una espada" do
  expect(heroe.equipamiento).to include "espada"
end
```

---

## 8. Usá `let` y `let!`

`let(:nombre) { ... }` define un método memoizado: el bloque se evalúa **la primera vez que se lo llama** dentro de un test, y el resultado se cachea para el resto de ese mismo test. Esto reemplaza el patrón viejo de `before { @variable = ... }`.

```ruby
describe '#type_id' do
  let(:resource) { FactoryBot.create :device }
  let(:type)     { Type.find resource.type_id }

  it 'asigna el campo type_id' do
    expect(resource.type_id).to eq(type.id)
  end
end
```

Ventajas sobre `@variable`:
- Es **lazy**: si un test no usa `resource`, nunca se crea, ahorrando tiempo.
- Evita errores de tipeo silenciosos: si escribís mal `@resource` como `@resourse`, Ruby no tira error (las variables de instancia no definidas son `nil`); si escribís mal `resource` como `resourse` con `let`, RSpec lanza `NameError` inmediatamente.

`let!` es la variante **no perezosa**: ejecuta el bloque en un `before` automáticamente, útil cuando necesitás que el dato exista en la base **antes** de que corra la lógica bajo test (por ejemplo, para testear un método que hace un `Model.all`).

---

## 9. No abuses de los mocks

Los mocks (dobles de prueba) reemplazan un objeto real por uno simulado que responde lo que vos le digas. Son útiles para:

- Servicios externos (APIs de terceros, pasarelas de pago, etc.).
- Casos difíciles o costosos de reproducir con datos reales.

Pero como regla general, **testear el comportamiento real es preferible**, porque los mocks pueden "mentir": si el objeto real cambia su interfaz, el mock puede seguir pasando aunque el código esté roto en producción.

```ruby
context "cuando no se encuentra el recurso" do
  before do
    allow(Resource).to receive(:where).with(created_from: params[:id])
      .and_return(false)
  end

  it { is_expected.to respond_with 404 }
end
```

---

## 10. Creá solo los datos que necesitás

Un patrón común de suites lentas es crear de más: por ejemplo, generar 50 registros cuando el test solo necesita 2 o 3 para verificar el comportamiento.

```ruby
describe "User" do
  describe ".top" do
    before { FactoryBot.create_list(:user, 3) }
    it { expect(User.top(2)).to have(2).item }
  end
end
```

Acá alcanza con 3 usuarios para probar que `.top(2)` devuelve exactamente 2 — no hace falta crear decenas.

---

## 11. Usá factories, no fixtures

Las **fixtures** de Rails son archivos YAML estáticos que se cargan en la base antes de correr los tests. El problema es que quedan desacopladas del código: si cambiás el modelo, tenés que acordarte de actualizar el YAML a mano, y no es obvio a simple vista qué datos usa cada test.

**FactoryBot** en cambio define "recetas" de creación de objetos en Ruby, con valores por defecto sensatos, que podés sobreescribir puntualmente en cada test.

```ruby
# Mal (fixture-style, manual)
user = User.create(
  name: 'Genoveffa',
  surname: 'Piccolina',
  city: 'Billyville',
  birth: '17 Agosto 1982',
  active: true
)

# Bien
user = FactoryBot.create :user
```

> Nota de la skill: para tests **unitarios puros** (por ejemplo, testear una clase de dominio sin dependencias de Rails/ActiveRecord), lo ideal es no necesitar ni factories ni fixtures — la lógica debería poder testearse instanciando objetos Ruby simples.

---

## 12. Usá matchers legibles

RSpec trae una gran cantidad de **matchers** built-in (`eq`, `include`, `raise_error`, `respond_to`, `change`, etc.) pensados para que la expectativa se lea casi como una oración en inglés.

```ruby
expect { model.save! }.to raise_error Mongoid::Errors::DocumentNotFound
```

Antes de escribir un matcher custom o una comparación manual compleja, conviene revisar la [documentación oficial de matchers](https://rspec.info/features/3-12/rspec-expectations/built-in-matchers/): es muy probable que ya exista uno que resuelva el caso de forma más legible.

---

## 13. Usá shared examples

Cuando varios specs repiten la misma lógica de verificación (por ejemplo, "este endpoint soporta paginación", "este endpoint soporta búsqueda"), esa lógica se puede extraer a un **shared example** reutilizable con `it_behaves_like`.

```ruby
describe 'GET /devices' do
  let!(:resource) { FactoryBot.create :device, created_from: user.id }
  let!(:uri)      { '/devices' }

  it_behaves_like 'un recurso listable'
  it_behaves_like 'un recurso paginable'
  it_behaves_like 'un recurso buscable'
  it_behaves_like 'una lista filtrable'
end
```

Esto evita copiar y pegar el mismo bloque de tests de paginación en cada controller que soporta paginación, centralizando el mantenimiento en un solo lugar (típicamente en `spec/support/shared_examples/`).

---

## 14. Testeá lo que el usuario ve

La skill recomienda una jerarquía de prioridades:

1. **Tests de modelo**: cubren la lógica de negocio pura (validaciones, cálculos, scopes).
2. **Tests de integración/sistema** (RSpec + Capybara): simulan al usuario interactuando con la app real (clickeando, llenando formularios) y verifican lo que ve en pantalla.
3. **Tests de controller**: se consideran, en general, un paso intermedio innecesario, porque terminan testeando detalles de implementación (qué instancia se asigna, qué vista se renderiza) en vez de comportamiento observable por el usuario.

Esto no significa que los tests de controller estén prohibidos, sino que si ya existe una buena cobertura de integración, agregar tests de controller suele ser redundante y aumenta el costo de mantenimiento sin sumar mucha confianza extra.

---

## 15. No uses `should` en las descripciones

Además de la sintaxis (`should` vs `expect`, ver regla 6), esta regla es sobre el **texto** de la descripción del `it`. RSpec ya interpreta la descripción como una afirmación sobre el comportamiento, así que agregar "should" es redundante.

```ruby
# Mal
it 'should not change timings' do
  consumption.occur_at.should == valid.occur_at
end

# Bien
it 'does not change timings' do
  expect(consumption.occur_at).to eq(valid.occur_at)
end
```

Se recomienda redactar en **tercera persona, tiempo presente**, como si describieras el comportamiento actual del sistema ("no cambia los horarios"), no una aspiración futura ("debería no cambiar...").

---

## 16. Stubeá las requests HTTP externas

Los tests nunca deberían depender de que un servicio externo (una API de terceros, una pasarela de pago, etc.) esté disponible y responda de cierta manera. Esto los haría **lentos, no determinísticos y frágiles** (fallan si el servicio externo está caído, aunque el código propio esté bien).

Para esto se usan librerías como **webmock** (para interceptar y simular requests HTTP) o **VCR** (para grabar y reproducir respuestas HTTP reales como "cassettes").

```ruby
context "con acceso no autorizado" do
  let(:uri) { 'http://api.ejemplo.com/tipos' }
  before    { stub_request(:get, uri).to_return(status: 401, body: fixture('401.json')) }

  it "muestra notificación de acceso denegado" do
    page.driver.get uri
    expect(page).to have_content 'Acceso denegado'
  end
end
```

---

## Tabla resumen (traducida)

| Práctica | Regla |
|---|---|
| Nombres | `.metodo` (clase), `#metodo` (instancia) |
| Contextos | Empezar con "cuando", "con", "sin" |
| Descripciones | Menos de 40 caracteres |
| Expectativas | Una por test (unitario), varias OK en integración |
| Sintaxis | `expect(...)` y `is_expected.to` — nunca `should` |
| Variables | `let`/`let!` en lugar de `before` + `@variable` |
| Datos | Solo los necesarios, factories > fixtures |
| Duplicación | Shared examples para lógica repetida |
| HTTP externo | Stubearlo con webmock/VCR |
