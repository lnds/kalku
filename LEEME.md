# kalku

[![km score](https://lnds.github.io/kalku/km-score.svg)](https://kimun.tools)

<p align="center">
  <img src="docs/img/mascot.png" alt="La mascota de kalku: un pájaro negro con una cinta ninja roja, sonriendo con la boca llena de dientes" width="380">
</p>

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

**Mutation testing para personas, CI y agentes de código.** Nativo donde un lenguaje no lo tiene, y una sola barrera honesta sobre las herramientas que ya existen.

<p align="center">
  <a href="docs/video/kalku-explicado.mp4"><img src="docs/img/video-es.jpg" alt="Reproducir el video: Kalku, el cóndor brujo, junto a las palabras 'Tus tests pasan. Todo en verde. ¿Y de verdad prueban algo?'" width="720"></a>
</p>

**¿No conoces el mutation testing? [Mira kalku explicado en tres minutos](docs/video/kalku-explicado.mp4)**: Kalku, el cóndor brujo, cuenta qué es un wekufe, por qué 100% de cobertura no es lo mismo que buenos tests, y cómo se cierra el hoyo que deja uno que sobrevive. También [en inglés](README.md).

kalku comprueba qué tan buena es de verdad una suite de tests rompiendo el código a propósito, un defecto pequeño a la vez, y mirando si algún test se da cuenta. Un defecto que ningún test detecta es un hoyo en la suite, y kalku lo reporta con un archivo, una línea y un diff.

Los agentes de código escriben tests rápido, pero un test puede ejecutar una línea sin comprobar nada sobre ella. La cobertura no detecta eso; el mutation testing sí. **Los agentes escriben tests rápido; kalku les dice si esos tests prueban algo.**

Apunta primero a Elixir. Está escrito en [kaikai](https://kaikai-lang.org/) y usa kalku para probar su propio código.

> **Estado: beta.** Los kalku para Elixir, Rust, Python, Java, Go, TypeScript, C y C++, y kaikai vienen en el binario de Homebrew, y el de Elixir también está en [Hex](https://hex.pm/packages/kalku_elixir). Todo lo que sigue funciona hoy; [qué está hecho y qué no](#qué-funciona-hoy) está al final.

## Instalación

```sh
brew install lnds/kalku/kalku
```

macOS en Apple Silicon y Linux en x86_64 con GLIBC 2.38 o más nuevo: las
plataformas para las que [kaikai](https://kaikai-lang.org/) publica
un toolchain, y su piso es el piso de kalku. Los mismos tarballs están en
cada [release](https://github.com/lnds/kalku/releases): descomprímelo y deja
`kalku`, `kalku-kaikai`, `kalku-rust`, `kalku-python`, `kalku-java`, `kalku-go`, `kalku-typescript` y `kalku-cpp` en tu `PATH`.

Desde el código fuente, con kaikai instalado (la versión de `.kaikai-version`):

```sh
git clone https://github.com/lnds/kalku
cd kalku
make install                  # PREFIX=/usr/local by default
kalku info                    # check it answers
```

### Como servidor MCP

`kalku mcp` sirve las cuatro herramientas para agentes por stdio, de modo
que un agente de código puede medir, volver a lanzar y leer un wekufe sin
pasar por la shell. No recibe argumentos ni lee configuración propia: el
proyecto es aquel en el que el host está trabajando, o el `root` que nombre
una llamada.

Claude Code:

```sh
claude mcp add kalku -- kalku mcp
```

Cursor, Windsurf, Zed, Claude Desktop y cualquier otro que lea un bloque
`mcpServers`:

```json
{
  "mcpServers": {
    "kalku": {
      "command": "kalku",
      "args": ["mcp"]
    }
  }
}
```

`kalku` tiene que estar en el `PATH` con el que arranca el host, que no
siempre es el de tu shell: una aplicación gráfica en macOS no lee tu perfil.
Si el host no lo encuentra, entrégale la ruta absoluta que muestra `which kalku`.

Las herramientas son `kalku_run`, `kalku_cast`, `kalku_show` y
`kalku_propose_equivalent`. A propósito, no existe ninguna herramienta que
suprima, excluya o ignore algo; mira [Para agentes de código](#para-agentes-de-código).

`kalku_run` ejecuta la suite del proyecto muchas veces y toma minutos, así
que apúntalo a uno o dos archivos y no a todo. Acepta el mismo acotamiento
que la línea de comandos: `since`, una referencia de git, mide solo las
líneas cambiadas desde ella y no necesita que nombres archivos; `limit`
fija cuántos wekufe se lanzan como máximo, 100 si no dices otra cosa y
todos cuando hay `since`.

Un host que pide enterarse de una llamada, entregándole un `progressToken`,
recibe cómo va la corrida mientras avanza: cada etapa, cuántos wekufe se
han lanzado y cualquier lanzamiento que lleve 30 s o más, con su worker y su
wekufe. Sin eso una corrida calla por minutos, y un host la da por
muerta.

Un host que cancela una corrida (`notifications/cancelled`) la termina y
sigue siendo atendido. Si cierra el pipe mientras una corrida está en
curso, la corrida también termina, y el servidor con ella; lo mismo pasa
con SIGTERM. En todos los casos los kalku se despiden. Un script que maneje
`kalku mcp` mantiene su extremo abierto hasta leer la respuesta.

## Medir un proyecto Elixir

Desde la raíz del proyecto, sin configurar nada:

```sh
kalku run lib/thing.ex        # measure one file
```

Un proyecto sin `.kalku.toml` se mide tal como está y se deja tal como
está. La corrida lo dice, y dice dónde guarda lo que necesita: el reni, bajo
el directorio temporal de esta máquina. No se escribe nada en el proyecto:
ni su `mix.exs`, ni su `mix.lock`, ni un archivo junto a ellos.

El kalku de Elixir corre *dentro* del proyecto que mide —así es como carga
un wekufe en una BEAM caliente en vez de recompilar—. Para un proyecto que
no depende de él, la corrida descarga `kalku_elixir` desde Hex al reni, en
su misma versión, y lo compila ahí con el Elixir del proyecto.

Para dejar kalku en un proyecto —una configuración que el equipo comparte,
equivalentes que se argumentan y se registran, un control en CI—,
configúralo:

```sh
kalku init                    # detects Elixir, writes .kalku.toml, .kalku/summon and the kalku_elixir dependency
mix deps.get
```

`init` lee los marcadores propios del proyecto —`mix.exs`, `kai.toml`—, dice
lo que encontró y lo que va a escribir, y pregunta antes (`-y` se salta la
pregunta). Escribe `.kalku.toml` más un script `.kalku/summon` con lo que el
toolchain necesite para iniciar el kalku con un canal de protocolo limpio.
Nunca escribe sobre un archivo que ya existe. El kalku de Elixir corre dentro
del proyecto, así que `init` además agrega una línea a `deps` en `mix.exs`,
`{:kalku_elixir, "~> <versión>"}`, y no toca nada más en él. Si no reconoce
los `deps` de un `mix.exs`, lo deja tal cual: imprime la línea que hay que
agregar y explica por qué.

Empieza con un archivo y un límite. La primera corrida sobre un proyecto
completo, en una base de código real, es larga, y no enseña nada que un solo
archivo no muestre ya.

Para una primera mirada al proyecto completo, lanza una muestra:

```sh
kalku run --all --sample 200
```

Una muestra saca sus wekufe de todos los archivos, por sus ids y no por el
lugar que ocupan en el plan, así que dos corridas sobre un mismo commit sacan
los mismos en cualquier máquina. Dice cuántos lanzó de cuántos había, y el
rango en que probablemente está el puntaje del proyecto completo, con 95% de
confianza. Es una estimación y lo dice: no guarda baseline, y un proyecto con
umbral o ratchet recibe `could not measure` (salida `2`), no un aprobado.

Una corrida pregunta si la suite mata cada wekufe. Para preguntar si lo hace
un archivo de tests, sin apoyarse en tests de otros archivos, nómbralo:

```sh
kalku run lib/my_app/parser.ex --tests test/my_app/parser_test.exs
```

Cada wekufe se castea entonces contra los tests de ese archivo que lo
alcanzan, y uno que no alcanzan queda `no_coverage`. El reporte dice con qué
se juzgó, porque un wekufe que solo mata el test de otro archivo cuenta como
sobreviviente. `--tests` se puede repetir. Una corrida así no se compara con
el umbral ni con el ratchet del proyecto, y no va con `--store-baseline`,
`--sample` ni `--every-kill`, que son sobre la suite completa.

El kalku corre con el entorno con el que se inició kalku, y nada más. Un
proyecto que fija su entorno con direnv lo recibe desde una shell donde
direnv está cargado, o con `direnv exec . kalku run lib/thing.ex`; una
corrida iniciada sin él lo avisa.

`workers` en `.kalku.toml` fija cuántos kalku castean a la vez. En un
proyecto Elixir cada worker compila su propio build en la reni, y todos los
workers salvo el primero corren con un `MIX_TEST_PARTITION` propio: un
proyecto cuyo `config/test.exs` nombra su base de datos según la partición,
como el de Phoenix, obtiene una base por worker, creada por los pasos de su
alias `test` anteriores a `test`. Un `.kalku/summon` escrito por un `init`
anterior les da a todos los workers el mismo build, y un worker que no
sea el primero se niega a arrancar con él: bórralo y corre `kalku init`
para escribirlo de nuevo antes de subir `workers`.

## Qué te dice una corrida

```sh
kalku run lib/green.ex --limit 6 --verbose
```

```
lib/green.ex:4  compare  Green.classify/1
  - >=
  + >
  covered by 4 tests
  No test tells `>=` apart from `>` in `Green.classify/1`. Add a case at the boundary where the two sides are equal.

score 60% · 3 killed · 2 survived · 1 compile error
```

Los sobrevivientes van primero y el puntaje después, porque el sobreviviente
es aquello sobre lo que puedes actuar. `covered by 4 tests` no es adorno: la
línea base registra qué tests alcanzan qué líneas, y un wekufe se lanza solo
contra esos tests. Un site que ningún test alcanza es `no_coverage`, nunca
un kill; tampoco lo es un timeout, una caída, ni un wekufe que no compiló.
El puntaje es `killed / (killed + survived)` y nada más lo mueve.

Mientras corre, kalku dice en stderr en qué fase va y cuánto lleva lanzado,
con una estimación de lo que falta: en una terminal, una sola línea que se
redibuja en su lugar; en un log de CI, una línea por fase y un conteo cada
30 s. Un lanzamiento que lleva 30 s o más se nombra (`worker 2 is still on
lib/green.ex:4 compare after 95 s`), y eso es lo que distingue una suite
lenta de una colgada. Antes del lanzamiento, una primera compilación o una
primera baseline que el kalku no ha respondido en 30 s se dice igual, cada
30 s, con la última línea que el kalku escribió: ``worker 0 is still waiting
for `prepared` after 90 s; it last wrote: Compiling 412 files (.ex)``. `--verbose` muestra cada nota, una línea por wekufe;
`--quiet` no dice nada hasta el reporte. stdout lleva solo el reporte.

Un lanzamiento estimado en diez minutos o más sugiere un camino más corto
antes de empezar: sobre el proyecto completo, `--sample 200`, un archivo o
`--since main`; sobre algunos archivos, `--limit` o `--since main`. Es un
consejo, y la corrida sigue como se pidió. Una corrida sobre un cambio no
recibe ninguno, porque un gate que lanzara parte de un cambio aprobaría
líneas que nadie miró.

En una terminal, con el reporte para personas, cada sobreviviente se muestra
apenas nada de lo que queda de la corrida puede cambiarlo (dónde está, su
diff, los tests que lo juzgaron), encima de la línea de progreso, así que
el primer test se puede escribir mientras la corrida sigue. Un
sobreviviente del que respondió una corrida anterior se muestra antes de
empezar a castear. El reporte del final los vuelve a listar todos, con el
puntaje.

Cada corrida, además, guarda un log en la reni, nunca en el proyecto: cada
nota con el momento de la corrida en que se hizo, y cada línea que cada
kalku escribió en stderr. Su ruta es lo primero que dice una corrida; un
`tail -f` sobre ella es la forma de mirar dentro de una corrida que parece
pegada, y la reni guarda las últimas 20. El reporte JSON y el resumen del
formato para agentes también la nombran, en `log`.

Un wekufe se nombra por el texto en el que fue lanzado, así que editar su archivo lo renombra; volver a lanzar un nombre antiguo te lo dice, y un nuevo `kalku run` entrega los nuevos.

Lee uno de vuelta, o vuelve a lanzarlo después de escribir un test:

```sh
kalku show <wekufe>            # site, diff, covering tests, hint, history
kalku cast <wekufe>            # re-cast just that one
kalku info outcomes            # what each outcome means
```

### Pesa tus tests

Toda corrida dice qué tests le cuestan más al lanzamiento. Saber qué tests
no matan nada, y cuáles son redundantes, pide algo más: un cast se detiene
en el primer test que falla, así que un test que habría matado un wekufe
después del que lo mató nunca se nombra.

```sh
kalku run --all --every-kill
```

Cada wekufe muerto se vuelve a lanzar sin el test que lo mató hasta que
ninguno de los tests que quedan lo nota, y el reporte lista entonces los
tests que no matan nada, los redundantes (cada wekufe que matan lo mata
también otro test), los más caros primero, y aparte, los tests que no
alcanzan ninguna línea que un spell tocó. Un test redundante puede irse
solo sin que viva un wekufe; varios a la vez quizás no, y un test puede
atrapar un defecto que ningún spell modela. Un wekufe cuya persecución no
terminó cuenta como incierto y queda fuera en vez de adivinarse. Cuesta un
cast por cada kill, así que nunca es lo predeterminado; `--format json`
trae `test_weights`, `redundant_tests` y `test_costs`.

## Mantenlo caliente

Una corrida gasta la mayor parte de su tiempo preparando el proyecto.
`kalku serve` conserva los kalku con los que se midió un proyecto, de modo
que la siguiente corrida lanza sobre uno caliente:

```sh
kalku serve                    # a 0600 Unix socket, streaming a run as it happens
```

El pool se descarta en el momento en que cambia cualquier archivo de código
o de tests: medir con un kalku que tiene el código de ayer es medir el
código de ayer. Atiende a un cliente a la vez.

Un cliente recibe dónde está el log de la corrida, y qué wekufe lleva 30 s o más
en un kalku, como eventos de la corrida (`log`,
`still_casting` en [el protocolo](docs/protocol.md)).

## Para agentes de código

Las personas leen una corrida y CI controla una corrida por pull request. Un
agente itera: encuentra un sobreviviente, escribe un test, revisa si el
wekufe murió, y repite. kalku está hecho para ese ciclo.

```sh
kalku run lib/thing.ex --format agent   # survivors as compact JSON, each with a hint
kalku cast <wekufe>                     # re-cast just that one, against a warm kalku
kalku info agents --snippet             # lines to paste into CLAUDE.md / AGENTS.md
```

- **Todo lo necesario para actuar, en un objeto:** archivo, línea, función que lo contiene, el cambio, el código alrededor, los tests que lo cubren y una pista. Las pistas salen de una plantilla fija por spell (*"no test tells `i == 0` apart from `i > 0`"*), no de un modelo.
- **MCP:** `kalku mcp` sirve `kalku_run`, `kalku_cast`, `kalku_show` y `kalku_propose_equivalent` por stdio a Claude Code, Cursor y hosts similares. A propósito, no existe ninguna herramienta que suprima, excluya o ignore algo. [Cómo instalarlo](#como-servidor-mcp).
- **Resguardos:** un agente solo puede *proponer* un mutante equivalente; una persona tiene que aceptarlo. Las supresiones agregadas en un pull request aparecen bajo su propio encabezado en cada reporte. Un test solo cuenta como que mató a un wekufe si pasa en el código original. Un timeout nunca cuenta como kill.

## Cómo funciona

```
             kaikai side                          kalku
  ┌───────────────────────────────┐     ┌──────────────────────┐
  │ plan · schedule · cache       │────►│ kalku[elixir] × N    │  warm BEAM nodes,
  │ score · report · gate CI      │◄────│ kalku[kaikai]        │  project loaded once
  └───────────────────────────────┘     └──────────────────────┘
                  versioned NDJSON protocol
```

1. **Línea base.** Corre la suite una vez y registra qué tests cubren qué líneas. Un test que ya falla no juzga nada, así que la corrida sigue sin él y lo nombra en cada reporte, junto a un puntaje que entonces es de los tests que pasan; esa corrida termina con código `2`. Si ningún test pasa, se detiene.
2. **Plan.** Encuentra los lugares donde aplica cada spell, usando el parser propio del lenguaje y no expresiones regulares. Se salta las líneas que ningún test cubre y los mutantes declarados equivalentes.
3. **Cast.** Carga cada wekufe en un kalku caliente y corre solo los tests que lo cubren. Se detiene en el primer test que falla.
4. **Reporte.** Lista primero los sobrevivientes. El puntaje viene después, como contexto. Los timeouts y las caídas se reportan aparte y nunca se cuentan como kills.

Los workers calientes son el punto. Un timeout se aborta dentro de la VM en ejecución, y un worker se reinicia solo cuando deja de responder. Un cast también tiene un techo de memoria (`memory_limit_mb`; por defecto, un cuarto de la máquina repartido entre los workers): un wekufe que asigna memoria sin límite termina como `crashed` en vez de llevarse la máquina, y lo que el kalku inició termina con él. Después de la primera corrida, una sesión caliente solo vuelve a lanzar lo que cambió, lo que hace posibles el modo watch y un CI rápido.

## El elenco

En la creencia mapuche, un *kalku* es un brujo que trabaja en una cueva escondida, el *reni*, y manda a los *wekufe*, espíritus que hacen daño. kalku toma prestado ese elenco:

| Término | Significado |
|---|---|
| **kalku** | un worker ligado a un lenguaje, que sabe romper código en ese lenguaje |
| **wekufe** | un mutante: tu programa con exactamente un defecto lanzado en él |
| **kalkutun** / **spell** | un tipo de defecto: borrar una cláusula de un `case`, correr `>=` a `>`, cambiar `and` por `or`, … *Kalkutun* es el daño que obra un kalku; el código y el protocolo dicen `spell` |
| **reni** | un espacio de trabajo aislado donde se lanzan los wekufe. Tu árbol de trabajo nunca se toca |

Los reportes usan palabras simples (`killed`, `survived`, `timeout`) para que un log de CI se lea sin el glosario.

## Lenguajes

| Lenguaje | kalku | Cómo |
|---|---|---|
| Elixir | nativo | kalku es dueño del ciclo: nodos BEAM calientes, carga en memoria, selección de tests por cobertura |
| kaikai | nativo (delgado) | construido sobre `kai mutate`; así es como kalku se prueba a sí mismo |
| Rust | nativo | los sites vienen de `syn`, el parser propio de Rust; **solo la edición 2024** (Rust 1.85 o posterior). Encuentra sites y los lanza, responde `abort` en el lugar, y selecciona tests por cobertura donde están las herramientas de LLVM. Un crate cuyo build lee archivos que están al lado (`include_str!("../../docs/x")`) pone `copy_from = ".."` bajo `[rust]`, para que la copia en el reni los tenga |
| Python | nativo | los sites vienen de `ast` y `tokenize`, el parser propio de Python; corre en el **intérprete del propio proyecto** (3.12 o posterior) solo con la biblioteca estándar. Cada corrida de la suite es un hijo creado con fork, así que `abort` es un kill y un wekufe nunca se filtra; la cobertura por test viene de `sys.monitoring`; se conservan las opciones de pytest del proyecto |
| Java | nativo | los sites vienen de `javac`, el compilador del propio proyecto, a través de su API pública de árboles; corre en el **JDK del propio proyecto** (11 o posterior) sin dependencias. Construye el proyecto con Maven en el reni, compila cada wekufe en memoria y corre los tests en una JVM propia: JUnit 5 o posterior, JUnit 4 o TestNG. Maven o Gradle, uno o varios módulos |
| Go | nativo | los sites vienen de `go/parser`, el parser propio de Go; corre el **`go` del propio módulo** (1.21 o posterior) y es un solo binario estático de la biblioteca estándar. Un wekufe llega a `go test` por `-overlay` y nunca se escribe en un archivo; la cobertura por test viene de la herramienta de cobertura de Go, acreditada por función; solo vuelven a correr los paquetes cuyos tests se construyen con el mutado, y `abort` termina el grupo de procesos del cast |
| TypeScript | nativo | los sites vienen del parser propio del compilador de TypeScript, que va dentro del kalku y también lee JavaScript; corre en el **Node del propio proyecto** (20 o posterior) con su propio **Vitest** (3 o posterior) o **Jest** (29 o posterior). El wekufe le llega al runner en memoria, por un plugin de Vite o envolviendo el transformer de Jest del proyecto, así que nada se escribe en el proyecto; la cobertura por test viene de contadores que el kalku pone en cada sentencia y sirve de la misma forma; `abort` termina el grupo de procesos de la corrida |
| C y C++ | nativo | un mismo kalku para ambos: los sites vienen del **parser propio de Clang**, a través del libclang que tenga la máquina, con las opciones de cada archivo tomadas del `compile_commands.json` del build, así que un `.c` se lee como C y un header como lo que compila el comando de los archivos a su lado; un proyecto **CMake** (3.21 o posterior) se configura y se compila con su propia toolchain en una copia en el reni, y lo juzga **CTest**. Un cast recompila lo que el archivo mutado alcanza, incluido un header; un test que falla es el kill, uno que termina por una señal es `crashed`; `abort` termina el grupo de procesos del build o de la corrida. Un test es un test de CTest, así que una suite de ejecutables de test — simples, o escritos con Unity, CMocka o Check — se juzga ejecutable por ejecutable, mientras que a un ejecutable de Catch2 o doctest que CTest corre entero se le piden sus casos y se juzga caso por caso. Con Clang, a cada test se le acreditan las líneas que ejecutó, a partir de un segundo build con cobertura de fuente, así que un wekufe enfrenta solo los tests que lo alcanzan; con GCC el baseline dice por qué no hay cobertura |
| otros | driver | envuelve un framework existente (Stryker, …), normaliza sus resultados y recalcula el puntaje |

## Qué funciona hoy

| Pieza | Estado |
|---|---|
| **`kalku init`** — detecta el lenguaje, escribe `.kalku.toml` y el script de invocación | hecho |
| **`kalku run <files>`** — mide esos archivos y reporta los sobrevivientes | hecho |
| **`kalku cast <wekufe>`** — vuelve a lanzar un wekufe, y `kalku show` para leerlo de vuelta | hecho |
| **`kalku propose-equivalent`** — un agente propone, una persona acepta | hecho |
| **`kalku info`** — spells, resultados, formatos y el ciclo del agente, en el binario | hecho |
| **`kalku mcp`** — las cuatro herramientas para agentes, por stdio | hecho |
| **`kalku serve`** — el protocolo de cliente en un socket Unix `0600`, transmitiendo una corrida mientras ocurre | hecho: un cliente a la vez |
| **Sesiones calientes** — el pool con el que se midió un proyecto sobrevive a la corrida, recibe `reload` con lo que cambió, y se reemplaza solo cuando no puede tomar el cambio | hecho |
| **Protocolo** — en ambas direcciones, NDJSON canónico, fixtures para cada mensaje | hecho |
| **Core** — planificador, selección de tests, resultados, puntaje, barrera, equivalentes, `.kalku.toml`, sharding, líneas cambiadas | hecho |
| **Reportes** — humano, JSON, anotaciones de GitHub, y NDJSON `agent` con pistas por spell | hecho |
| **Orquestador** — pool de kalku, scheduler, escalamiento de timeout (abort → reset → kill), presupuesto de reinicios, cancelación | hecho |
| **kalku de Elixir** — sites, `prepare`, `baseline` con cobertura por test, `cast`, `abort`, `reset`, `reload` | hecho: todos los mensajes del protocolo salvo `delegate` |
| **kalku de kaikai** — el kalku con el que kalku se mide a sí mismo | hecho |
| **kalku de Rust** — sites para `arm`, `compare`, `connect`, `negate`, `literal`, `return` (opcional) desde `syn`, detrás del protocolo de kalku | hecho: encuentra sites |
| kalku de Rust: `prepare`, `baseline` y `cast` en el reni, `abort`, `reload`, cobertura por test con LLVM | hecho |
| kalku de Rust: `kalku init` para proyectos Cargo, incluido en el release | hecho |
| **kalku de Python** — sites desde `ast`, `prepare`/`baseline`/`cast` en hijos creados con fork, `abort`, cobertura por test con `sys.monitoring`, `kalku init`, incluido en el release | hecho |
| **kalku de Java** — sites para `arm`, `compare`, `connect`, `negate`, `literal`, `call`, `return` (opcional) desde `javac`, detrás del protocolo de kalku, en Java 11, 17, 21 y 25 | hecho: encuentra sites |
| kalku de Java: `prepare`, `baseline` y `cast` en el reni para un proyecto Maven | hecho |
| kalku de Java: `kalku init` para proyectos Maven y Gradle, incluido en el release | hecho |
| kalku de Java: `abort`, terminando la JVM donde corren los tests | hecho |
| kalku de Java: `reload`, compilando un fuente editado con su módulo y los módulos que lo usan, para que un watch conserve su kalku | hecho |
| kalku de Java: cobertura por test, contada por JaCoCo y retenida donde no se pueda confiar en ella | hecho |
| kalku de Java: proyectos Maven de varios módulos; un site se juzga con los tests de cada módulo que usa el suyo | hecho |
| kalku de Java: builds Gradle, consultados al ejecutarlos con un script agregado desde fuera del proyecto | hecho |
| kalku de Java: proyectos que prueban con JUnit 4 o con TestNG, a través de sus motores para JUnit Platform | hecho |
| kalku de Java: varios workers, cuyos builds de Maven se turnan frente al único repositorio local que comparten | hecho |
| **kalku de Go** — sites para `arm`, `compare`, `connect`, `negate`, `literal`, `call`, `return` desde `go/parser`; `prepare`, `baseline` y `cast` en el reni a través de `-overlay`, `abort`, `kalku init` para módulos Go, incluido en el release | hecho |
| **kalku de TypeScript** — sites para `arm`, `compare`, `connect`, `negate`, `literal`, `call`, `return` (opcional) desde el parser de TypeScript, en TypeScript y JavaScript; `prepare`, `baseline` y `cast` con el Vitest o Jest del propio proyecto y el wekufe servido en memoria, `abort`, `kalku init` para proyectos con `tsconfig.json`, incluido en el release | hecho |
| **kalku de C y C++** — sites para `arm`, `compare`, `connect`, `negate`, `literal`, `call`, `return` (opcional) desde el parser de Clang, en fuentes y headers de C y de C++; `prepare`, `baseline` y `cast` con el build CMake y el CTest del propio proyecto en el reni, `abort`, `kalku init` para proyectos con `CMakeLists.txt`, distinguiendo C de C++ por lo que le pide a CMake, incluido en el release | hecho, con cobertura por test con Clang y un baseline que corre solo lo que cambió; los proyectos que no se compilan con CMake todavía no |
| **Cobertura por test usada por una corrida** — un wekufe se lanza contra los tests que lo alcanzan | hecho: Elixir, Rust, Python, Java, Go, TypeScript, kaikai |
| **Un baseline que corre solo lo que cambió**: los tests que su kalku identifica, por su huella, como sin cambios se reusan de un almacén que se guarda por repositorio, fuera del proyecto | hecho: Go, Elixir, TypeScript, Python, Rust, kaikai, Java, C y C++ |
| **Resultados que se conservan entre corridas**: un kill se recuerda mientras el test que lo mató no cambie, y un sobreviviente mientras lo juzguen los mismos tests sin cambios, así que una segunda corrida castea solo lo que un cambio puede afectar | hecho: donde el baseline corre solo lo que cambió |
| **Un baseline acotado a los archivos de la corrida**: primero corren los tests que pueden alcanzarlos, y el resto de la suite solo cuando queda un wekufe sin matar o un site sin alcanzar | hecho: Elixir |
| **Workers en paralelo en un proyecto Elixir**: cada uno con su propio build, y con su propia base de datos de test mediante `MIX_TEST_PARTITION` y el alias `test` del proyecto | hecho |
| **Sobrevivientes mostrados apenas se encuentran**: en una terminal, cada uno como lo mostrará el reporte, una vez que nada de lo que queda de la corrida puede cambiarlo | hecho |
| **`--since <ref>`** — mide lo que tocó un cambio, y bloquea por los hoyos que introdujo | hecho |
| **`--sample <n>`** — un puntaje del proyecto completo a partir de una parte, con el rango en que está | hecho |
| **`--tests <archivo>`** — cada wekufe juzgado solo por los tests de algunos archivos, para ver qué atrapa un archivo de tests por sí solo | hecho |
| **`--watch`** — vuelve a correr en cada guardado, hasta que se interrumpe; los kalku siguen calientes entre corridas y recargan lo que cambió cada guardado, y el baseline incremental reduce la suite a lo que el cambio puede alcanzar | hecho |
| **`[score] ratchet`** — el score del proyecto completo no puede bajar de la línea base guardada con `--store-baseline` | listo |
| **`kalku merge`** — los reportes de los jobs con `--shard` combinados en el del proyecto completo, sujeto al umbral y al ratchet, y rechazado si no son todas las partes de un mismo plan | hecho |
| **`--all` y `--shard i/n`** — el proyecto completo, por partes, para una corrida nocturna | listo: un shard dice que lo es y no se le exige el umbral |
| **`kalku_elixir` en Hex** — el kalku de Elixir se instala como cualquier dependencia | hecho |
| **Binarios de release** — `brew install`, o un tarball por plataforma, construidos y con checksum por CI | hecho |
| macOS en Intel, Linux en arm64 (esperando un toolchain de kaikai para ellos) | todavía no |

Ambos kalku se ejercitan de punta a punta con sus propias suites de tests, sobre pipes reales, contra proyectos fixture reales; y kalku mide su propia suite a través del de kaikai (`make self-mutate`).

## En CI

Un pull request se controla por lo que **él** introdujo, no por un puntaje
global que castiga a quien toque un archivo con deuda antigua:

```sh
kalku run --since origin/main
```

Eso mide solo las líneas que tocó el cambio, y sale con `1` cuando introdujo
un hoyo: un wekufe que sobrevivió en una de esas líneas, o código en una de
ellas que ningún test alcanza. La deuda antigua en otra parte del mismo
archivo no lo bloquea. Los códigos de salida separan *"tus tests tienen
hoyos"* (`1`) de *"kalku no pudo medir"* (`2`), y `2` es lo que obtienes
cuando git no puede decir qué cambió: una barrera que leyera eso como *"nada
cambió"* dejaría pasar todo pull request que no pudiera leer.

El cambio se mide desde donde la rama se separó de `origin/main`, y el árbol
de trabajo cuenta, así que un cambio que todavía se está escribiendo se juzga
tal como va a quedar en el commit. Un checkout de CI necesita historia
suficiente para encontrar ese punto (`fetch-depth: 0` para
`actions/checkout`).

Una corrida a la que se le pregunta por un cambio lo lanza completo. Si
pasas `--limit` y eso corta el cambio, un resultado limpio no es una
respuesta, y la corrida sale con `2` en vez de pasar por alto líneas que
nadie miró.

## Documentación

La documentación de referencia está en inglés:

- [`docs/design.md`](docs/design.md): arquitectura, ciclo de vida de una corrida, resultados y puntaje, spells, mutantes equivalentes, CI, distribución.
- [`docs/protocol.md`](docs/protocol.md): los protocolos de kalku y de cliente.
- [`CLAUDE.md`](CLAUDE.md) y [`.claude/rules/`](.claude/rules/): principios y convenciones del proyecto.

## Compilar

Requiere [kaikai](https://kaikai-lang.org/) (la versión de `.kaikai-version`), más [`km`](https://github.com/lnds/kimun) y `jq` para la barrera de calidad.

```sh
make build     # _build/kalku
make test      # kaikai tests, and the Elixir kalku's
make ci        # kaikai side: format check, lint, build, tests, km quality gate
make check     # everything: `make ci` plus the Elixir kalku's tests
```

### Publicar un release

`cz bump` escribe la versión y el tag; empujar el tag es lo que publica.
`.github/workflows/release.yml` construye entonces un tarball en el runner
propio de cada plataforma —nada se compila de forma cruzada—, lo descomprime
y ejecuta el binario antes de publicar, y adjunta al release los tarballs,
sus checksums y la fórmula de Homebrew.

```sh
cz bump
git push --follow-tags && git push origin "v$(cat VERSION)"   # cz tags are lightweight
```

La fórmula la genera `tools/brew-formula.sh` a partir de los checksums de los
archivos que se publican, así que no puede nombrar un tarball que no vio. El
tap en [`lnds/homebrew-kalku`](https://github.com/lnds/homebrew-kalku) la
toma de los assets del release con su propio token, una vez al día, de modo
que la fórmula puede ir hasta un día detrás de un release: aquí no se guarda
ninguna credencial de otro repositorio.

`make dist` construye el mismo tarball localmente, para la plataforma de esta
máquina.

El tag publica las dos mitades: los binarios aquí, y `kalku_elixir` en Hex
con la misma versión (`HEX_API_KEY` como secreto; sin él, el paso lo dice en
vez de fallar). Se instalan por separado, así que una versión que no
comparten es una versión que alguien tiene que reconciliar, y el handshake
rechaza una discrepancia diciendo cuál mitad hay que mover.

### kalku medido por kalku

`make self-mutate` lanza wekufe en el código del propio kalku a través del
kalku de kaikai y reporta lo que su suite no notó:

```
src/kalku/core/shard.kai:30  literal  shard.wrap32/1
  - 4294967296
  + 0
  covered by 189 tests
  No test depends on the exact value `4294967296` in `shard.wrap32/1`.

score 40% · 2 killed · 3 survived · 1 compile error
```

Un módulo a la vez, y lento a propósito: kaikai no tiene un runtime caliente
en el que recargar, así que cada wekufe reconstruye el paquete y corre los
tests que llegan a su línea. `SELF_MODULE`, `SELF_LIMIT`
y `SELF_WORKERS` eligen cuánto medir y con cuánta fuerza. No toques el árbol
de trabajo mientras corre: cada worker copia el proyecto al iniciar, así que
una edición a mitad de corrida termina siendo medida.

El kalku de Python se mide a sí mismo de la misma forma, desde
`adapters/python`, donde se guardan `.kalku.toml` y `.kalku/summon`, con su
propio `.pyz` en el `PATH` (`make adapters/python/dist/kalku-python`):

```sh
cd adapters/python && kalku run --limit 0 src/kalku_python/service.py
```

Tiene un runtime caliente y cobertura por test, así que un módulo toma
minutos. El único wekufe que no puede distinguir del original queda
propuesto en `.kalku/equivalent.proposed`, con su razón, para que una persona
lo acepte.

El kalku de Go se mide a sí mismo desde `adapters/go`, con su propio binario
en el `PATH` (`make adapters/go/bin/kalku-go`):

```sh
cd adapters/go && PATH="$PWD/bin:$PATH" kalku run --limit 0 kalku/source.go
```

Un archivo toma unos minutos, la mayoría en el baseline: la cobertura corre
cada test solo, y los tests que manejan un kalku real por un pipe toman
segundos cada uno. Esos tests arrancan un binario construido desde la copia,
al que un wekufe nunca llega, así que no se les acredita nada de él.

La corrida del lado kaikai ocurre cada noche (`.github/workflows/self-mutate.yml`, que
también se puede iniciar a mano con un módulo y un límite) y su reporte se
adjunta a la corrida. Es informativa: una barrera que bloquea un pull request
tiene que medir las líneas que ese pull request cambió, y eso todavía no
existe.

## Licencia

Licenciado bajo [Apache License, Version 2.0](LICENSE-APACHE) o
[MIT license](LICENSE-MIT), a tu elección —`MIT OR Apache-2.0`, los mismos
términos que kaikai—. Apache-2.0 está porque otorga derechos de patente de
forma explícita, que es lo que pide la revisión de una empresa; MIT está
porque es corta. Salvo que indiques otra cosa, una contribución que envíes
para ser incluida en kalku queda bajo esa doble licencia, sin condiciones
adicionales.

## Contribuir

[`CONTRIBUTING.md`](CONTRIBUTING.md) lo tiene completo. La versión corta:
abre un issue antes de cualquier cosa más grande que un fix, un pull request
hace una sola cosa, cada fix trae un fixture que reproduce el bug, `make ci`
tiene que pasar, y el código y los commits van en inglés con
[Conventional Commits](https://www.conventionalcommits.org/).
