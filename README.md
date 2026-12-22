[![CI](https://github.com/matsdah/StoryScript/actions/workflows/pipeline.yaml/badge.svg?branch=development)](https://github.com/matsdah/StoryScript/actions/workflows/pipeline.yaml)

# StoryScript

Un lenguaje para escribir **novelas visuales**, con un compilador que revisa tu historia y un reproductor que la ejecuta.

![El reproductor de StoryScript ofrece tres opciones al lector](docs/player.png)

```story
character "Aria" as aria color #FF5733;

scene "Inicio" {
    aria "El camino se divide.";
    choice {
        "Ir por lo seguro"  { goto "Pueblo"; }
        "Entrar a la cueva" { goto "Cueva"; }
    }
}

scene "Pueblo" { aria "Una sabia elección."; end; }
scene "Cueva"  { aria "Valiente, pero arriesgado."; end; }
```

- **Escribí** historias con caminos alternativos, personajes, decisiones, variables, condiciones, imágenes y sonido.
- **Compilalas** con Flex y Bison. El análisis semántico detecta errores como saltar a una escena que no existe.
- **Jugalas** en un reproductor hecho con Raylib, que lee el JSON generado.

Trabajo Práctico Especial de Teoría de Lenguajes y Autómatas, [ITBA](https://www.itba.edu.ar/) (Instituto Tecnológico de Buenos Aires).

---

## Contenido

- [Inicio rápido](#inicio-rápido)
- [Referencia del lenguaje](#referencia-del-lenguaje)
- [Arquitectura del proyecto](#arquitectura-del-proyecto)
- [Compilar y ejecutar](#compilar-y-ejecutar)
- [Tests](#tests)
- [Esquema del JSON de salida](#esquema-del-json-de-salida)
- [Entorno de desarrollo con Docker](#entorno-de-desarrollo-con-docker)
- [Integración continua](#integración-continua)
- [Problemas frecuentes](#problemas-frecuentes)

---

## Inicio rápido

Tres comandos para pasar del código a una novela visual jugable:

```bash
# 1. Compilar el compilador y el reproductor
src/main/bash/build.sh

# 2. Compilar una historia a .build/story.json
src/main/bash/run.sh examples/demo.story

# 3. Jugar la historia compilada
src/main/bash/play.sh
```

El archivo `examples/demo.story` usa **todas las construcciones del lenguaje**: personajes, recursos, escenas, diálogos, decisiones, condiciones, aritmética, `goto` y comandos multimedia.

---

## Referencia del lenguaje

### Declaraciones

Todas las declaraciones son globales y deben ir antes de las escenas.

#### Personaje

```story
character "Nombre visible" as id color #RRGGBB;
```

Ejemplo:

```story
character "Aria" as aria color #FF5733;
```

#### Recurso

```story
asset id = "ruta/al/archivo";
```

Las rutas de los recursos son **relativas a `.build/story.json`**, es decir, a la carpeta `.build/`. Para usar archivos de la raíz del repositorio, anteponé `../`:

```story
asset bg = "../src/test/assets/img/background.png";
asset bgm = "../src/test/assets/audio/music.wav";
```

#### Variable global

```story
set id = expresion;
set id += expresion;
set id -= expresion;
```

Ejemplo:

```story
set score = 0;
set score += 10;
set score -= 5;
```

### Escenas

La historia se ejecuta dentro de escenas. La primera que se declara es el punto de entrada.

```story
scene "NombreDeEscena" {
    // sentencias...
}
```

### Sentencias

Todas las sentencias ejecutables van dentro de un bloque `scene`.

#### Diálogo

```story
idPersonaje "Texto a mostrar.";
```

Ejemplo:

```story
aria "Te damos la bienvenida.";
```

#### Mostrar y ocultar imágenes

```story
show background assetId;
show sprite assetId;
hide background assetId;
hide sprite assetId;
```

Ejemplo:

```story
show background bg_forest;
show sprite char_hero;
hide sprite char_hero;
```

#### Reproducir y detener audio

```story
play music assetId;
play sound assetId;
stop music assetId;
stop sound assetId;
```

Ejemplo:

```story
play music bgm_theme;
play sound sfx_click;
stop sound sfx_click;
stop music bgm_theme;
```

#### Decisión

```story
choice {
    "Texto de la opción" {
        // sentencias de esta rama
    }
    "Otra opción" {
        // sentencias de esta rama
    }
}
```

Ejemplo:

```story
choice {
    "Ir por lo seguro" {
        aria "Una sabia elección.";
        goto "Final_Seguro";
    }
    "Entrar a la cueva" {
        aria "Valiente, pero arriesgado.";
        goto "Final_Oscuro";
    }
}
```

#### If / Else

```story
if (expresion operador expresion) {
    // si se cumple
} else {
    // si no se cumple (opcional)
}
```

Operadores de comparación: `<`, `<=`, `>`, `>=`, `==`, `!=`.

Ejemplo:

```story
if (score > 5) {
    aria "¡Gran puntaje!";
} else {
    aria "A seguir intentando.";
}
```

#### Set (dentro de una escena)

Tiene la misma sintaxis que el `set` global, pero va dentro de una escena:

```story
set lives -= 1;
set total = (points * 2) + bonus;
```

#### Goto

Salta a otra escena, sin condiciones:

```story
goto "EscenaDestino";
```

La escena de destino tiene que existir; lo verifica el analizador semántico.

#### End

Termina la ejecución:

```story
end;
```

### Expresiones

Las expresiones trabajan solo con enteros y admiten:

- Literales enteros: `42`, `0`, `-3`
- Identificadores (variables): `score`, `bonus`
- Paréntesis para agrupar: `(a + b) * 2`
- Operadores aritméticos (`* /` tienen precedencia sobre `+ -`):
  - `+` suma
  - `-` resta
  - `*` multiplicación
  - `/` división

Ejemplo:

```story
set result = (score + bonus) * 2 - 5;
```

### Comentarios

```story
// Comentario de una línea

/*
 * Comentario de varias líneas
 */
```

### Cargar otros archivos (avanzado)

```story
load "otro_archivo.story";
```

El analizador léxico apila el archivo cargado como entrada e incorpora sus declaraciones y escenas en ese punto.

---

## Arquitectura del proyecto

### Etapas del compilador

| Etapa | Herramienta o módulo | Responsabilidad |
|-------|---------------|----------------|
| **Análisis léxico** | Flex (`FlexPatterns.l`) | Reconoce palabras clave, identificadores, cadenas, operadores, colores y comentarios. Admite `load "archivo"` para incluir otros archivos. |
| **Análisis sintáctico** | Bison (`BisonGrammar.y`) | Arma el AST a partir de los tokens. Usa un push parser, interfaz pura y reglas `%destructor` para liberar memoria. |
| **Análisis semántico** | `SemanticAnalyzer.c` | Detecta personajes, recursos o escenas sin declarar, declaraciones duplicadas, tipos incompatibles y destinos de `goto` inválidos. |
| **Generación de código** | `Generator.c` | Recorre el AST y genera `.build/story.json`. |

### Reproductor

| Módulo | Archivo | Responsabilidad |
|--------|------|----------------|
| **Punto de entrada** | `player/PlayerEntryPoint.c` | Inicia la ventana y el audio de Raylib, dibuja, atiende la entrada y cierra todo en el orden correcto. |
| **Cargador** | `player/runtime/StoryLoader.c` | Convierte `story.json` en un modelo en memoria (`Story`, `Scene`, `Statement`, etc.). |
| **Evaluador de expresiones** | `player/runtime/ExpressionEvaluator.c` | Evalúa expresiones enteras y condiciones con los valores actuales de las variables. |
| **Motor** | `player/runtime/Engine.c` | Avanza la historia con una máquina de estados y una pila de contextos. Resuelve diálogos, decisiones, `if/else`, `goto`, `set` y los comandos multimedia. |
| **Parser de JSON** | `player/vendor/cJSON.c` | Biblioteca con licencia MIT incluida en el repositorio, sin descargas externas. |

### Carpetas principales

```
src/main/c/
  EntryPoint.c                    # Punto de entrada del compilador
  frontend/
    lexical-analysis/             # Scanner de Flex y sus acciones
    syntactic-analysis/           # Gramática de Bison y construcción del AST
    semantic-analysis/            # Validador semántico
  backend/
    code-generation/              # Generador de JSON
  player/
    PlayerEntryPoint.c            # Punto de entrada del reproductor
    runtime/
      StoryLoader.c               # JSON → modelo en memoria
      ExpressionEvaluator.c       # Evaluador de expresiones y condiciones
      Engine.c                    # Máquina de estados de la historia
    vendor/
      cJSON.c / cJSON.h           # Parser de JSON incluido

src/test/
  c/accept/                       # Tests de integración que deben compilar
  c/reject/                       # Tests de integración que deben fallar
  assets/                         # Imágenes y audios generados para los tests

examples/
  demo.story                      # Historia de demostración completa
```

---

## Compilar y ejecutar

### Requisitos

- **Docker** (recomendado, para compilar siempre en el mismo entorno)
- O bien, sin Docker: `gcc`, `g++`, `bison`, `flex`, `cmake`, `make`, `git`
- Solo funciona en **Linux, WSL o Docker** (Raylib, GCC y AddressSanitizer)

### Compilar el proyecto

```bash
# Compilación limpia: borra las fuentes generadas, las regenera y compila
src/main/bash/build.sh
```

- Siempre borra `FlexScanner.*` y `BisonParser.*` antes de llamar a CMake.
- CMake ejecuta **Bison antes que Flex**, porque Flex se invoca con `--bison-bridge --bison-locations`.
- Raylib se descarga sola con `FetchContent` (tag `5.5`) y se enlaza a los dos binarios.

### Compilar una historia

```bash
src/main/bash/run.sh <archivo>
```

Genera `.build/story.json` y lo sobrescribe en cada ejecución.

### Jugar una historia

```bash
src/main/bash/play.sh [.build/story.json]
```

- El script detecta si no hay pantalla: cuando falta `DISPLAY` y `xvfb-run` está disponible, lo usa automáticamente.
- Las rutas de los recursos en `story.json` son relativas a `.build/`.

---

## Tests

Todos son **tests de integración**; no se usa un framework de tests unitarios para C.

```bash
# Correr todos los tests
src/main/bash/test.sh
```

Qué verifican:

- **Casos válidos:** los programas de `src/test/c/accept/` deben compilar y terminar con `0`.
- **Casos inválidos:** los programas de `src/test/c/reject/` deben terminar con un código distinto de cero, por errores sintácticos o semánticos.
- **Generación de JSON:** después de compilar `01-linear-scene`, `.build/story.json` no puede quedar vacío.
- **Prueba del reproductor:** compila `06-graphics` y abre el reproductor, con `xvfb-run` si no hay pantalla, para comprobar que no falle.

### Correr un solo test

```bash
cat src/test/c/accept/01-linear-scene | .build/Flex-Bison-Compiler src/test/c/accept/01-linear-scene
```

---

## Esquema del JSON de salida

Cuando la compilación termina bien, `.build/story.json` tiene esta forma:

```json
{
  "meta": {
    "version": "1.0",
    "source": "path/to/input.story"
  },
  "actors": [
    { "id": "aria", "name": "Aria", "color": "#FF5733" }
  ],
  "assets": [
    { "id": "bg_forest", "path": "assets/img/forest.png" }
  ],
  "declarations": [
    { "kind": "set", "identifier": "score", "op": "=", "expression": { ... } }
  ],
  "scenes": [
    {
      "name": "Intro",
      "statements": [
        { "kind": "show", "target": "background", "resourceId": "bg_forest" },
        { "kind": "dialogue", "actorId": "aria", "text": "Hello!" },
        { "kind": "choice", "options": [
          { "text": "Yes", "statements": [ ... ] },
          { "text": "No",  "statements": [ ... ] }
        ]},
        { "kind": "if", "condition": { ... }, "then": [ ... ], "else": [ ... ] },
        { "kind": "goto", "scene": "NextScene" },
        { "kind": "end" }
      ]
    }
  ]
}
```

### Codificación de expresiones

| Tipo | Campos |
|------|--------|
| entero | `{"kind":"integer","value":42}` |
| identificador | `{"kind":"identifier","name":"score"}` |
| binaria | `{"kind":"binary","op":"+","left":{...},"right":{...}}` |

### Codificación de condiciones

| Tipo | Campos |
|------|--------|
| comparación | `{"kind":"comparison","op":">","left":{...},"right":{...}}` |

---

## Entorno de desarrollo con Docker

```bash
# Iniciar un contenedor temporal
docker compose run --rm compiler

# Dentro del contenedor, compilar y probar como siempre
src/main/bash/build.sh
src/main/bash/test.sh

# Al terminar, fuera del contenedor
docker compose down
```

- Archivo de Compose: `compose.yaml`
- Dockerfile: `src/main/docker/compiler/Dockerfile` (Ubuntu 24.04, herramientas de compilación y headers de X11 y OpenGL para Raylib)
- Admite un archivo `.env` opcional para `ENVIRONMENT`, `LOG_IGNORED_LEXEMES` y `LOGGING_LEVEL`.

---

## Integración continua

Workflow de GitHub Actions: `.github/workflows/pipeline.yaml`

Se ejecuta en cada `push` y cuando un pull request se cierra o se reabre.

Pasos:

1. Instala las dependencias: `bison cmake flex gcc g++ git make xvfb`
2. Instala los paquetes de X11 y OpenGL que necesita Raylib
3. Da permisos de ejecución a los scripts
4. Corre `build.sh`
5. Corre `test.sh`
6. Prueba el reproductor sin pantalla, en un paso aparte (**Player test**)

---

## Problemas frecuentes

### «Story JSON not found»

Corré `src/main/bash/run.sh <archivo>` antes de `play.sh`. El compilador es el que genera `.build/story.json`.

### «Cannot open asset file», pantalla negra o sin audio

Las rutas de los recursos son **relativas a la carpeta `.build/`**. Si tus archivos están en la raíz del repositorio, anteponé `../`:

```story
asset bg = "../src/test/assets/img/background.png";
```

### Errores de pantalla o audio en Docker, CI o sin pantalla

Raylib necesita una pantalla para funcionar. Si no hay una:

- `play.sh` **detecta** que falta `DISPLAY` y usa `xvfb-run --auto-servernum`.
- Si ejecutás el reproductor directamente, usá: `xvfb-run --auto-servernum ./.build/Flex-Bison-Player .build/story.json`
- En contenedores sin placa de sonido puede no haber audio. El reproductor contempla ese caso.

### AddressSanitizer informa fugas al salir

El orden de cierre importa: `Engine_destroy` **debe** ejecutarse antes que `CloseAudioDevice()` y `CloseWindow()`. `PlayerEntryPoint.c` ya lo respeta, así que no cambies el orden de esas llamadas.

### Advertencias «Clock skew detected» al compilar

Se deben a diferencias de hora en el sistema de archivos de Docker o WSL. Se pueden ignorar.

### Agregar un archivo `.c`

Hay que sumarlo a la lista `add_executable` de `CMakeLists.txt`, porque las fuentes nuevas **no** se detectan solas. El compilador y el reproductor tienen bloques separados.

---

## Autores

Mateo Andrioli, Antonio Valentinuzzi y [colaboradores](https://github.com/matsdah/StoryScript/graphs/contributors).

## Licencia

[MIT](LICENSE.md). Basado en [Flex-Bison-Compiler](https://github.com/Alpha-Theta-Gamma-Mu/Flex-Bison-Compiler), de Agustín Golmar.
