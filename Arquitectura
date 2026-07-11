# CFIE — ARCHITECTURE

> **Versión: v1.2**
>
> **Changelog v1.2** (respecto a v1.1) — correcciones derivadas de la
> revisión arquitectónica crítica:
>
> 1. **Orquestador explícito.** Se crea el paquete `cfie.pipeline`
>    (Orquestador), dueño del ciclo de vida del pipeline y único generador
>    del `snapshot_id`. Se elimina la ambigüedad "`cfie.data` / orquestador"
>    de v1.1, que violaba la Regla de Oro al mezclar responsabilidades en el
>    Data Engine.
> 2. **Storage bitemporal.** El Point-in-Time Storage Engine pasa a ser
>    bitemporal (`event_time` + `knowledge_time`); el `snapshot_id`
>    identifica un par inmutable de ambos ejes. Sin esto, la promesa
>    "determinista y reproducible" de v1.1 era incumplible ante
>    restatements de vendors.
> 3. **Motores puros.** Se establece como regla que los motores analíticos
>    son funciones puras sobre modelos de `cfie.models`; todo el I/O vive en
>    el Orquestador. Consecuencias: tests sin mocks de storage, backtesting
>    por lotes en memoria y verificación de la propagación del
>    `snapshot_id` en un único punto.
> 4. **Modos replay/simulation en Knowledge Base.** Se distinguen dos modos
>    de resolución de definiciones versionadas, resolviendo la contradicción
>    v1.1 que hacía técnicamente imposible backtestear definiciones nuevas.
> 5. **Políticas de Rotation.** Se definen la política de universo parcial
>    (degradación) y la política de relojes asíncronos cross-asset (stale
>    prices), ausentes en v1.1.
> 6. **Tablas de dependencia exhaustivas.** Cada motor lista *todas* sus
>    dependencias permitidas; la sección de infraestructura deja de ser
>    normativa y pasa a ser un resumen. Se corrigen dos inconsistencias
>    v1.1: acceso a `cfie.knowledge` ("cualquier módulo" vs. lista
>    autorizada — prevalece la lista autorizada, ampliada con `decision`) y
>    la omisión de `config`/`storage` en el Event Engine.
> 7. **Reglas de arquitectura ejecutables.** Las reglas de dependencia se
>    verifican en CI mediante `import-linter`, con un contrato por cada fila
>    de las tablas.
> 8. **Contrato `Explanation`.** Se define la obligación de cada motor de
>    emitir explicaciones estructuradas (`cfie.models.Explanation`),
>    persistidas bajo el snapshot.
> 9. **Capa de interfaz pública.** Se crea `cfie.api` como única superficie
>    de consumo para el Dashboard, que en v1.1 tenía prohibido el acceso a
>    storage sin que existiera la "interfaz pública" que debía usar.
> 10. **Modelos de frontera vs. internos.** `cfie.models` contiene
>     exclusivamente modelos de frontera (los que cruzan entre motores);
>     los modelos internos viven en cada motor y no se exportan.
> 11. Se formaliza la tabla de dependencias del Alert Engine y el artefacto
>     de publicación de Rotation (`RotationSnapshot`).
> 12. Se documenta la **única relajación admisible** de la prohibición
>     Rotation → scores (scores del ciclo N−1 con lag estricto), sin
>     adoptarla.
>
> **Changelog v1.1** (respecto a v1.0): se corrigieron 3 riesgos de diseño:
> `snapshot_id` como contrato de propagación; Rotation depende solo de
> `features` y `events` (nunca de `scores`); acceso de lectura de producción
> a `cfie.knowledge`; consistencia diagrama/tabla del Market Context Engine.

---

## Pipeline de producción (Inmutable)

Ver `MASTER_SPECIFICATION.md` (v1.2).

```
Datos → Features → Eventos → Behavior Patterns → Scores → Estados
      → Decision Engine → Explainability Engine → Alertas → Dashboard
```

El pipeline es orquestado por `cfie.pipeline`, que no forma parte de la
secuencia analítica: la ejecuta.

---

## Mapa de paquetes

### Infraestructura

| Paquete        | Motor                        |
| -------------- | ---------------------------- |
| `cfie.models`  | Lenguaje del sistema (modelos de frontera) |
| `cfie.storage` | Point-in-Time Storage Engine (bitemporal) |
| `cfie.config`  | Cerebro de la configuración  |
| `cfie.core`    | Utilidades transversales     |

### Orquestación

| Paquete         | Motor        |
| --------------- | ------------ |
| `cfie.pipeline` | Orquestador  |

### Motores

| Paquete               | Motor                    |
| --------------------- | ------------------------ |
| `cfie.data`           | Data Engine              |
| `cfie.features`       | Feature Engine           |
| `cfie.events`         | Event Engine             |
| `cfie.behaviors`      | Behavior Engine          |
| `cfie.scores`         | Score Engine             |
| `cfie.states`         | State Engine             |
| `cfie.decision`       | Decision Engine          |
| `cfie.explainability` | Explainability Engine    |
| `cfie.alerts`         | Alert Engine             |
| `cfie.backtesting`    | Validation & Backtesting |
| `cfie.research`       | Research Engine          |

### Motores transversales

| Paquete         | Motor                    |
| --------------- | ------------------------ |
| `cfie.context`  | Market Context Engine    |
| `cfie.rotation` | Capital Rotation Engine  |

### Interfaz

| Paquete          | Motor                                   |
| ---------------- | --------------------------------------- |
| `cfie.api`       | Interfaz pública de consulta (lectura)  |
| `cfie.dashboard` | Interfaz interactiva                    |

### Conocimiento

| Paquete          | Motor          |
| ---------------- | -------------- |
| `cfie.knowledge` | Knowledge Base |

---

## Orquestador (`cfie.pipeline`) — nuevo en v1.2

Responsabilidad única: **el ciclo de vida del pipeline**. En concreto:

- **Genera el `snapshot_id`** al inicio de cada ciclo (par inmutable
  `as_of_event_time` / `as_of_knowledge_time`; ver Storage).
- **Decide el orden de ejecución**, incluida la barrera de sincronización de
  Rotation: Features y Events de todo el universo se completan (o se declara
  universo parcial, ver Rotation) antes de ejecutar Rotation; Rotation se
  completa antes del primer Score.
- **Realiza todo el I/O del ciclo**: carga los inputs desde `cfie.storage`
  resueltos al `snapshot_id`, invoca los motores como funciones puras y
  persiste sus outputs (incluidas las explicaciones parciales) bajo el mismo
  `snapshot_id`.
- **Gestiona fallos parciales** y aplica las políticas de degradación
  definidas en este documento.
- Es el **único punto** donde se verifica y garantiza la propagación del
  `snapshot_id`.

Puede utilizar: `data`, `features`, `events`, `behaviors`, `scores`,
`states`, `decision`, `explainability`, `alerts`, `context`, `rotation`,
`models`, `core`, `config`, `storage`, `knowledge` (lectura).

Ningún motor puede depender de `cfie.pipeline`.

---

## Regla de motores puros (v1.2)

Todo motor analítico (`features`, `events`, `behaviors`, `scores`, `states`,
`decision`, `explainability`, `context`, `rotation`) se implementa como
**función pura sobre modelos de `cfie.models`**:

```
outputs = Engine.compute(inputs_del_snapshot, definiciones_resueltas, config)
```

- Los motores **no consultan** `cfie.storage` ni realizan I/O: reciben sus
  inputs ya resueltos al `snapshot_id` por el Orquestador.
- Las dependencias listadas en las tablas de este documento expresan de qué
  motores proceden los **modelos de entrada** que un motor puede recibir,
  además de las importaciones de código permitidas.
- Consecuencias buscadas: tests unitarios sin mocks, backtesting por lotes
  (precarga de datos y ejecución en memoria), paralelización sin contención
  en storage, y un único punto de verificación del contrato de snapshot.
- Excepciones con I/O propio: `cfie.data` (ingesta), `cfie.storage`
  (persistencia), `cfie.pipeline` (orquestación), `cfie.api` (lectura),
  `cfie.dashboard` (consumo de `cfie.api`).

---

## Snapshot / As-Of Propagation (regla obligatoria)

Materializa el Principio No Negociable #1 (bitemporal desde v1.2).

- Cada ciclo se identifica mediante un `snapshot_id` **inmutable** generado
  por `cfie.pipeline` al inicio del ciclo. El `snapshot_id` identifica el par
  `(as_of_event_time, as_of_knowledge_time)`.
- `cfie.models` define el tipo transportador (`PipelineSnapshot`), y **todo**
  modelo que cruce la frontera entre motores debe incluirlo.
- Ninguna resolución de datos, contexto, rotación o definiciones puede
  realizarse sin el `snapshot_id` del ciclo. En el diseño de motores puros
  esta regla se cumple por construcción: los motores no pueden consultar
  nada "en vivo" porque no realizan I/O; el Orquestador resuelve todos los
  inputs contra el mismo `snapshot_id`.
- **Score y Decision comparten snapshot:** los inputs de Context y Rotation
  que recibe el Decision Engine son exactamente los mismos objetos (mismo
  `snapshot_id`) que recibió el Score Engine en ese ciclo. Decision nunca
  recibe una resolución independiente "a fecha de hoy".
- La misma regla aplica a las definiciones versionadas de `cfie.knowledge`
  en modo replay (ver Knowledge Base).

---

## Point-in-Time Storage Engine (`cfie.storage`) — bitemporal desde v1.2

Responsabilidades:

- Almacenamiento histórico **bitemporal**: todo dato lleva `event_time`
  (cuándo ocurrió en el mercado) y `knowledge_time` (cuándo lo supo el
  sistema, incluyendo correcciones/restatements como nuevos registros).
- Resolución `as-of(snapshot_id)` **determinista y reproducible** por
  construcción: devuelve el estado del conocimiento en el par
  `(as_of_event_time, as_of_knowledge_time)`, excluyendo cualquier registro
  con `knowledge_time` posterior. Dos ejecuciones de la misma consulta, en
  cualquier momento futuro, devuelven bytes idénticos.
- Los datos nunca se sobrescriben: los restatements y los datos llegados
  tarde (*late-arriving*) se insertan como nuevos registros con su propio
  `knowledge_time`.
- Gestión de snapshots y persistencia del pipeline (outputs de cada motor,
  incluidas explicaciones parciales, bajo el `snapshot_id` del ciclo).
- Versionado.
- Eliminación del lookahead bias (ahora con mecanismo: la exclusión por
  `knowledge_time`).

---

## Motores transversales

Los motores transversales no forman parte del pipeline de producción.

Proporcionan información contextual a los motores analíticos. Desde v1.2,
como el resto de motores analíticos, son funciones puras: el Orquestador los
ejecuta con inputs resueltos al `snapshot_id` del ciclo y entrega sus
outputs a los motores autorizados.

No generan eventos, estados, decisiones ni alertas. Nunca modifican el
estado del pipeline. Nunca pueden depender de motores situados en fases
posteriores del pipeline ni introducir dependencias circulares.

Sus outputs pueden ser consumidos **únicamente por los motores autorizados
en las tablas de dependencia** — no por defecto por todos los motores: la
autorización es explícita y módulo-por-módulo.

### Market Context Engine (`cfie.context`)

Puede utilizar:

- `data`, `features`
- `models`, `core`, `config`

No puede utilizar: `events`, `behaviors`, `scores`, `states`, `decision`,
`explainability`, `alerts` (fases posteriores del pipeline).

**Consumido únicamente por:** Score Engine y Decision Engine, ambos con los
mismos objetos del mismo `snapshot_id` dentro de un mismo ciclo. Si Behavior
Engine necesitara contexto de régimen de mercado en el futuro, requiere una
revisión arquitectónica explícita (Regla de Oro), no un acceso ad hoc.

### Capital Rotation Engine (`cfie.rotation`)

Puede utilizar:

- `features`, `events`
- `models`, `core`, `config`

**No puede utilizar `scores` bajo ninguna circunstancia.** Restricción
intencional: Rotation cruza `features` y `events` ya calculados para
múltiples instrumentos del universo, sin depender de score alguno, lo que
evita el ciclo Score → Rotation → Score.

*Única relajación admisible, documentada pero **no adoptada**:* si algún día
se quisiera rotación basada en momentum de scores, el único camino no
circular es consumir scores del ciclo **N−1** (lag estricto, resueltos con
el mecanismo as-of del snapshot anterior). Cualquier otra vía queda
prohibida; adoptarla requeriría revisión arquitectónica y nueva versión de
este documento.

Rotation opera a nivel de universo (cross-asset): es un job que agrega
Features/Events de N instrumentos calculados en el mismo `snapshot_id` y
publica un artefacto **`RotationSnapshot`** (definido en `cfie.models`,
persistido por el Orquestador bajo el `snapshot_id` del ciclo), consumible
por Score y Decision.

**Consumido por:** Score Engine y Decision Engine, siempre con el mismo
`snapshot_id`.

#### Política de universo parcial (degradación) — nueva en v1.2

El fallo parcial de datos (vendor caído, instrumento corrupto, retraso de un
mercado) es el caso normal, no el excepcional. Reglas:

1. `RotationSnapshot` incluye obligatoriamente la **cobertura**: qué
   instrumentos del universo participaron y cuáles quedaron excluidos, con
   motivo.
2. Existe un umbral de cobertura mínima configurable (`config`) por debajo
   del cual el `RotationSnapshot` se marca como **degradado**.
3. Un `RotationSnapshot` degradado sigue siendo consumible, pero Score y
   Decision deben reflejar la degradación en sus explicaciones
   (`Explanation`), y Decision puede, por regla configurable, reducir o
   suspender decisiones dependientes de rotación.
4. Un instrumento excluido del universo de Rotation no bloquea el cálculo
   de scores del resto: la barrera de sincronización se aplica sobre el
   universo *disponible*, decidido por el Orquestador al cierre de la fase
   Features/Events, nunca esperando indefinidamente.

#### Política de relojes asíncronos (stale prices) — nueva en v1.2

CFIE cubre mercados con calendarios y husos distintos (crypto 24/7, bolsas
con horario, materias primas). Un snapshot global contiene datos con
frescura desigual; ignorarlo produce correlaciones y momentum espurios.
Reglas:

1. Todo dato de instrumento lleva su marca de frescura (`event_time` de la
   última barra cerrada disponible bajo el snapshot).
2. Rotation declara explícitamente su política de alineación temporal en su
   configuración versionada. Política por defecto: **última barra cerrada
   común** entre los instrumentos comparados; el forward-fill solo se admite
   con penalización de frescura explícita y documentada.
3. La política de alineación usada forma parte del `RotationSnapshot` y de
   su explicación (es una decisión cuantitativa auditable, no un detalle de
   implementación).

---

## Contrato de explicabilidad (`Explanation`) — nuevo en v1.2

- `cfie.models` define el modelo de frontera `Explanation` (y
  `ExplanationFragment` por motor).
- **Todo motor analítico emite, junto a su output, sus fragmentos de
  explicación estructurados**, que el Orquestador persiste bajo el
  `snapshot_id` del ciclo.
- Cada fragmento embebe las referencias necesarias para trazar hasta el dato
  crudo: `snapshot_id`, identificadores de los datos/barras usados y la
  versión de cada definición aplicada (patrón o feature). Así, la
  explicación final es trazable de extremo a extremo sin conceder a
  Explainability acceso a `features` o `data`.
- El Explainability Engine **no reconstruye decisiones**: agrega los
  fragmentos del ciclo en una explicación final completa y trazable.

---

## Reglas de Arquitectura

### Regla de Oro

Cada módulo debe tener una única responsabilidad claramente definida. Si una
funcionalidad requiere modificar varios motores simultáneamente, la
arquitectura deberá revisarse antes de implementarla.

### Reglas generales

- Las dependencias solo pueden fluir hacia abajo en la arquitectura.
- Ningún motor puede depender de un motor situado en una fase posterior del
  pipeline.
- Ningún motor puede modificar directamente el estado interno de otro motor.
- La comunicación entre motores se realiza mediante **modelos de frontera**
  definidos en `cfie.models`, incluyendo obligatoriamente el `snapshot_id`
  del ciclo. Los modelos internos de cada motor viven en su propio paquete y
  **no se exportan** (evita que `cfie.models` degenere en god-package).
- Quedan prohibidas las dependencias circulares.
- Los motores analíticos son funciones puras (ver Regla de motores puros);
  todo I/O pertenece al Orquestador o a los paquetes de infraestructura.
- El acceso a `cfie.knowledge` **no** es universal: solo los módulos
  autorizados en las tablas siguientes pueden leerlo (corrección v1.2 de la
  inconsistencia v1.1).

### Verificación en CI (nueva en v1.2)

Las reglas de dependencia no son prosa: son invariantes ejecutables. El
repositorio incluye configuración de **`import-linter`** con un contrato por
cada fila de las tablas siguientes, y su ejecución forma parte del ciclo de
calidad obligatorio (junto a `ruff`, `mypy`, `pytest`):

```bash
lint-imports
```

Un PR que viole una regla de dependencia no puede fusionarse. Cualquier
cambio en los contratos exige la revisión arquitectónica correspondiente y
una nueva versión de este documento.

---

### Dependencias permitidas

Las tablas siguientes son **exhaustivas y normativas**: cada motor lista
*todas* sus dependencias permitidas. Cualquier cambio deberá justificarse
mediante revisión arquitectónica.

Como resumen (no normativo): `cfie.models`, `cfie.core` y `cfie.config`
aparecen en casi todas las listas; `cfie.storage` solo en los componentes
con I/O; `cfie.knowledge` solo en los autorizados.

#### Data Engine (`cfie.data`)

Puede utilizar: `models`, `core`, `config`, `storage`.

#### Feature Engine (`cfie.features`)

Puede utilizar: `data`, `models`, `core`, `config`.

#### Event Engine (`cfie.events`)

Puede utilizar: `features`, `data`, `models`, `core`, `config`.

*(Corrección v1.2: la lista v1.1 omitía `config` mientras la sección de
infraestructura lo permitía a todos. La tabla es ahora la única fuente de
verdad. `storage` se retira de los motores puros — sus inputs los resuelve
el Orquestador.)*

#### Behavior Engine (`cfie.behaviors`)

Puede utilizar: `events`, `features`, `data`, `models`, `core`, `config`,
`knowledge` (lectura; definiciones versionadas de patrones: Spring, FVG,
CHoCH...).

#### Score Engine (`cfie.scores`)

Puede utilizar: `behaviors`, `events`, `features`, `models`, `core`,
`config`, `knowledge` (lectura).

Consume los outputs de `context` y `rotation` del ciclo (mismo
`snapshot_id`), entregados por el Orquestador.

#### State Engine (`cfie.states`)

Puede utilizar: `scores`, `behaviors`, `events`, `models`, `core`, `config`.

#### Decision Engine (`cfie.decision`)

Puede utilizar: `states`, `scores`, `behaviors`, `models`, `core`, `config`,
`knowledge` (lectura; reglas de decisión versionadas — añadido v1.2: las
reglas de decisión son conocimiento validado igual que los patrones y deben
poder residir en la KB).

Consume los outputs de `context` y `rotation` del ciclo.

**Regla crítica:** dichos outputs son exactamente los mismos objetos (mismo
`snapshot_id`) que consumió el Score Engine en ese ciclo. Decision no recibe
resoluciones independientes "a fecha de hoy" — hereda el snapshot del ciclo,
nunca genera uno propio.

#### Explainability Engine (`cfie.explainability`)

No reconstruye las decisiones: agrega los fragmentos `Explanation` generados
por cada motor del pipeline (ver Contrato de explicabilidad) para producir
la explicación final completa y trazable.

Puede utilizar: `decision`, `scores`, `states`, `behaviors`, `events`,
`models`, `core`, `config`.

#### Alert Engine (`cfie.alerts`) — tabla formalizada en v1.2

Puede utilizar: `decision`, `explainability`, `models`, `core`, `config`.

Consume las decisiones junto con su explicación final generada por el
Explainability Engine. Toda alerta incluye la justificación completa de la
decisión. Nunca genera señales propias.

#### Research Engine (`cfie.research`)

Puede leer cualquier módulo. Nunca puede modificar la lógica de producción
automáticamente. Toda mejora propuesta debe validarse mediante Backtesting
(en modo simulation y cumpliendo el Principio #5: holdout, walk-forward,
registro de procedencia) antes de incorporarse al sistema.

#### Backtesting Engine (`cfie.backtesting`)

Puede utilizar todos los motores analíticos (los ejecuta como funciones
puras sobre datos históricos precargados, resueltos point-in-time), además
de `models`, `core`, `config`, `storage` y `knowledge`.

Es, junto a `cfie.research`, el único módulo autorizado a usar el modo
**simulation** de Knowledge Base (versión de definición fijada).

Nunca puede modificar los resultados de producción.

#### Interfaz pública (`cfie.api`) — nueva en v1.2

Única superficie de lectura para consumidores externos al pipeline
(Dashboard hoy; otros clientes mañana). Expone consultas de solo lectura
sobre resultados persistidos (decisiones, explicaciones, scores, alertas,
snapshots), siempre resueltas por `snapshot_id`.

Puede utilizar: `storage`, `models`, `core`, `config`.

Nunca ejecuta motores ni cálculos de negocio.

#### Dashboard (`cfie.dashboard`)

Puede utilizar: `cfie.api`, `models`, `core`, `config`.

Solo consume información. Nunca realiza cálculos de negocio. Nunca modifica
estados. **Nunca accede a `cfie.storage` ni a ningún motor directamente**:
toda la información se obtiene a través de `cfie.api` (que en v1.1 se
mencionaba como "interfaces públicas" sin existir como paquete).

---

## Knowledge Base (`cfie.knowledge`)

Almacena únicamente conocimiento validado mediante investigación y
backtesting: definiciones versionadas de **patrones**, de **features**
(añadido v1.2, ver Principio #3) y de **reglas de decisión** (añadido
v1.2).

Toda nueva regla sigue obligatoriamente el flujo:

```
Research → Backtesting → Aprobación → Knowledge Base → Producción
```

con los requisitos estadísticos del Principio #5 (holdout, walk-forward,
registro de procedencia de datos de descubrimiento vs. validación).

### Propiedades

- La Knowledge Base es **append-only**. El conocimiento nunca se
  sobrescribe; las nuevas versiones sustituyen a las anteriores únicamente
  mediante versionado.
- **La activación también es append-only (v1.2):** activar una versión (p.
  ej. "Spring v2 pasa a estar vigente") es un registro con su propio
  `knowledge_time`, nunca una mutación de estado. La resolución as-of se
  realiza contra el **momento de activación**, no contra el momento de
  creación de la versión.
- `cfie.knowledge` nunca puede ser escrito por un motor de producción: el
  único camino de escritura es el flujo de aprobación descrito arriba.

### Modos de resolución (v1.2)

La API de consulta de la Knowledge Base distingue dos modos semánticos:

1. **Replay** — `resolve(definición, as_of=snapshot_id)`. Devuelve la
   versión **activada** en el par temporal del snapshot. Es el único modo
   disponible para producción (`behaviors`, `scores`, `decision`, vía
   Orquestador) y para auditoría. Garantiza que un recálculo histórico
   reproduce exactamente lo que el sistema sabía y aplicaba entonces.
2. **Simulation** — `resolve(definición, pinned_version=...)`. Fija
   explícitamente una versión (p. ej. una candidata aún no aprobada) sobre
   datos que siguen siendo estrictamente point-in-time. **Solo accesible
   desde `cfie.backtesting` y `cfie.research`.** Sin este modo, el
   Principio #2 (nada entra sin backtesting) sería incumplible: validar
   `Spring v2` exige ejecutarla sobre histórico en el que no estaba vigente.

Regla de oro de los modos: la garantía point-in-time aplica a los **datos**
siempre y en ambos modos; a las **definiciones** solo en replay.

### Lectores autorizados (corrección v1.2)

`cfie.knowledge` **no** puede ser leído por cualquier módulo. Lectores
autorizados, en modo estrictamente lectura:

| Módulo             | Modo                 |
| ------------------ | -------------------- |
| `cfie.behaviors`   | replay               |
| `cfie.scores`      | replay               |
| `cfie.decision`    | replay (añadido v1.2)|
| `cfie.pipeline`    | replay (resuelve definiciones para los motores puros) |
| `cfie.backtesting` | replay + simulation  |
| `cfie.research`    | replay + simulation  |

Cualquier otro módulo requiere revisión arquitectónica explícita.

---

## Diagrama de flujo del ciclo

```
                        cfie.pipeline (Orquestador)
        genera snapshot_id = (as_of_event_time, as_of_knowledge_time)
        resuelve inputs as-of · invoca motores puros · persiste outputs
────────────────────────────────────────────────────────────────────────
Data (ingesta → storage bitemporal)
 ↓
Features ───────────────────────────────┐
 ↓                                      │
Events ─────────────────────────────────┤
 ↓                                      ▼
 │                    Rotation (universo disponible, política de
 │                    frescura, cobertura → RotationSnapshot)
 │                    Context (as-of)
 ↓                          │                │
Behaviors ← knowledge (replay: patrones)     │
 ↓                          │                │
Scores  ◄────────── Context, Rotation ───────┘   (mismo snapshot_id)
 ↓
States
 ↓
Decision ◄───────── Context, Rotation             (mismos objetos que Score)
 ↓         ← knowledge (replay: reglas de decisión)
Explainability (agrega fragmentos Explanation de todos los motores)
 ↓
Alerts
 ↓
cfie.api  →  Dashboard
```

Backtesting y Research quedan fuera del ciclo de producción: ejecutan los
mismos motores puros sobre históricos precargados, con acceso adicional al
modo *simulation* de la Knowledge Base.
