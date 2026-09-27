# Trabajo-Practico-GSWC

Trabajo práctico de **Gestión de la Configuración de Software**. El repositorio contiene una aplicación Java de consola mínima y, sobre todo, sirve para practicar el flujo de trabajo con Git y GitHub: ramas, Pull Requests, revisiones, versionado y CI.

Versión actual: **1.0.1**

---

## Índice

1. [Descripción del código](#1-descripción-del-código)
2. [Estructura del repositorio](#2-estructura-del-repositorio)
3. [Requisitos](#3-requisitos)
4. [Cómo compilar y ejecutar](#4-cómo-compilar-y-ejecutar)
5. [Modelo de ramas (Git Flow)](#5-modelo-de-ramas-git-flow)
6. [Versionado y releases](#6-versionado-y-releases)
7. [Revisión de código e integración continua](#7-revisión-de-código-e-integración-continua)
8. [Cómo contribuir](#8-cómo-contribuir)
9. [Equipo](#9-equipo)
10. [Pregunta 1: ¿Qué documentaríamos en el README?](#10-pregunta-1-qué-documentaríamos-en-el-readme)
11. [Pregunta 2: Pull Requests de personas externas al equipo](#11-pregunta-2-pull-requests-de-personas-externas-al-equipo)

---

## 1. Descripción del código

| Archivo | Responsabilidad |
|---|---|
| `Main.java` | Punto de entrada. Imprime `Hello World` y luego el resultado de `ProductOperator.product(3, 5)`. |
| `ProductOperator.java` | Clase utilitaria con el método estático `product(int a, int b)`, que devuelve el producto de dos enteros. |

Salida esperada:

```text
Hello World
15
```

> Nota: `product` trabaja con `int`, así que si el resultado supera `Integer.MAX_VALUE` (2.147.483.647) se desborda sin avisar. Para este TP alcanza; si se amplía el uso, conviene pasar a `long` o usar `Math.multiplyExact`.

## 2. Estructura del repositorio

```text
.
├── .github/
│   ├── CODEOWNERS                  # Revisores obligatorios de los PR
│   ├── pull_request_template.md    # Plantilla que completa quien abre un PR
│   └── workflows/
│       └── ci.yml                  # Pipeline de integración continua (pendiente)
├── .gitignore                      # Excluye configuración de IDE (.idea/, .vscode/)
├── Main.java
├── ProductOperator.java
└── README.md
```

## 3. Requisitos

- **JDK 8 o superior** (probado con OpenJDK 21). El código no usa dependencias externas ni herramientas de build (Maven/Gradle).
- Git, para clonar el repositorio.

## 4. Cómo compilar y ejecutar

```bash
git clone https://github.com/mateopozzo/Trabajo-Practico-GSWC.git
cd Trabajo-Practico-GSWC

# Compilar (deja los .class en la carpeta out/)
javac -d out Main.java ProductOperator.java

# Ejecutar
java -cp out Main
```

La carpeta `out/` es un artefacto de compilación y no debe commitearse.

## 5. Modelo de ramas (Git Flow)

El equipo trabaja con **Git Flow**. Así se ve en el historial:

| Rama | Propósito | Se crea desde | Se integra en |
|---|---|---|---|
| `main` | Código productivo. Cada merge corresponde a una versión. | — | — |
| `develop` | Integración de funcionalidades para la próxima versión. | `main` | `release/*` |
| `feature/<nombre>` | Una funcionalidad o requisito (p. ej. `feature/ProductOperator`, `feature/main`). | `develop` | `develop` |
| `release/<versión>` | Estabilización de una versión (p. ej. `release/1.0.0`). | `develop` | `main` y `develop` |
| `hotfix/<versión>` | Corrección urgente sobre producción (p. ej. `hotfix/1.0.1`). | `main` | `main` y `develop` |

Reglas:

- No se hacen commits directos a `main` ni a `develop`: todo entra por **Pull Request**.
- Después de un `release` o un `hotfix`, hay que volver a mergear en `develop` para que no quede desactualizada.
  *Pendiente:* `hotfix/1.0.1` todavía no se integró en `develop`.

## 6. Versionado y releases

Se usa **Versionado Semántico** (`MAYOR.MENOR.PARCHE`):

| Versión | Tipo | Cambio |
|---|---|---|
| `1.0.0` | Release | Primera versión: `Main` con "Hello World" y la clase `ProductOperator`. |
| `1.0.1` | Hotfix | `Main` pasa a invocar a `ProductOperator.product(3, 5)`. |

Cuando se cierra una versión en `main`, se recomienda crear el tag (`git tag v1.0.1`) y publicar la Release en GitHub con sus notas.

## 7. Revisión de código e integración continua

- **CODEOWNERS** (`.github/CODEOWNERS`): `@aspai1` y `@mateopozzo` son dueños de todo el repositorio (`*`), así que GitHub los pide automáticamente como revisores en cada PR.
- **CI** (`.github/workflows/ci.yml`): el archivo existe pero está **vacío**. El siguiente paso es un workflow de GitHub Actions que, en cada PR, compile con `javac` y ejecute el programa, para que un PR que no compila no pueda mergearse.

## 8. Cómo contribuir

1. Hacer un *fork* (si sos externo al equipo) o crear una rama desde `develop` siguiendo la convención `feature/<nombre>`.
2. Hacer commits pequeños con mensajes descriptivos (p. ej. `feat: ...`, `fix: ...`, `docs: ...`).
3. Verificar localmente que compila y ejecuta (sección 4).
4. Abrir un Pull Request hacia `develop` y **completar la plantilla** (ver sección 11).
5. Esperar la aprobación de un Code Owner y que pase la CI antes del merge.

## 9. Equipo

| Integrante (GitHub) | Rol |
|---|---|
| [@mateopozzo](https://github.com/mateopozzo) | Mantenedor / Code Owner |
| [@aspai1](https://github.com/aspai1) | Code Owner |
| Alag7 | Desarrollo |
| alvaroprono (Alvarito845) | Desarrollo |

---

## 10. Pregunta 1: ¿Qué documentaríamos en el README?

El README es lo primero que ve cualquiera que entra al repositorio (GitHub lo muestra en la portada). Tiene que responder rápido **qué es, cómo se usa y cómo se trabaja en el proyecto**. Documentaríamos lo siguiente:

| Sección | Qué contiene | Por qué |
|---|---|---|
| **Descripción del proyecto** | Qué hace el código, para qué existe y qué hace cada componente. | Quien llega por primera vez entiende el propósito sin tener que leer el código. |
| **Estructura del repositorio** | Árbol de carpetas y archivos con una línea por elemento. | Muestra dónde está cada cosa y qué archivos son de configuración (CI, CODEOWNERS, .gitignore). |
| **Requisitos** | Versión de JDK y herramientas necesarias. | Evita el clásico "en mi máquina funciona": el entorno queda definido como parte de la configuración. |
| **Compilación y ejecución** | Comandos exactos y salida esperada. | Cualquiera puede reproducir el build y comprobar que funciona. En GCS, un build reproducible es un requisito básico. |
| **Modelo de ramas** | Git Flow: qué rama se usa para qué y hacia dónde se mergea. | Sin una estrategia escrita cada uno trabaja a su manera y aparecen conflictos y commits en ramas equivocadas. |
| **Versionado** | Esquema SemVer e historial de versiones (1.0.0, 1.0.1). | Permite identificar las *líneas base* del producto y saber qué cambió entre versiones. |
| **Revisión e integración continua** | CODEOWNERS, protección de ramas, estado de la CI. | Explica los controles de calidad que tiene que pasar un cambio antes de integrarse. |
| **Guía de contribución** | Pasos para proponer un cambio y convención de commits. | Baja la barrera de entrada para externos y hace que los aportes sean homogéneos. |
| **Equipo / responsables** | Quién mantiene y revisa. | Indica a quién consultar y quién aprueba los cambios. |

Lo que **no** va en el README: detalles de implementación que ya están en el código, credenciales o secretos, y documentación extensa que conviene tener aparte (`CONTRIBUTING.md`, Wiki).

Además, el README se **versiona junto con el código**, en el mismo repositorio y por el mismo flujo de PR. Así la documentación de cada versión coincide con el código de esa versión y sus cambios también se revisan.

---

## 11. Pregunta 2: Pull Requests de personas externas al equipo

### 11.1 El problema

Una persona externa no conoce las convenciones del equipo, el contexto del código ni las decisiones anteriores, y el equipo tampoco sabe *por qué* propone el cambio. Si el PR llega solo con un título como "cambios" o "fix", el revisor tiene que adivinar la intención leyendo el diff. Eso lleva tiempo, se presta a errores y a veces termina con cambios no deseados en `main`.

Por eso le pedimos que documente el cambio de forma **estructurada**, siempre con los mismos campos, para que la revisión sea rápida y el historial quede trazable.

### 11.2 Datos que le pediríamos que complete

| Dato | Qué le pedimos | Por qué lo pedimos |
|---|---|---|
| **Título descriptivo** | Resumen en una línea con prefijo de tipo (`feat:`, `fix:`, `docs:`, `refactor:`). | Se ve en listados, notificaciones y en el historial de merges. Clasifica el cambio de un vistazo. |
| **Descripción del cambio** | *Qué* se modificó y *por qué* (motivación, problema que resuelve). | El diff muestra el *qué*, pero no el *por qué*. Sin la motivación no se puede evaluar si el cambio conviene. |
| **Issue relacionado** | Referencia al issue (`Closes #12`). | Da **trazabilidad** entre requisito, cambio y versión. Además GitHub cierra el issue solo al mergear. |
| **Tipo de cambio** | Nueva funcionalidad / corrección / documentación / refactor / *breaking change*. | Define qué número de versión SemVer se incrementa y si hace falta avisar a los usuarios. |
| **Rama destino** | Confirmar que apunta a `develop` (o a `main` solo si es un hotfix). | Evita que un cambio saltee el flujo de Git Flow y llegue a producción sin pasar por integración. |
| **Cómo se probó** | Pasos para reproducir, comandos ejecutados, salida obtenida y entorno (versión de JDK, SO). | El revisor puede verificar el cambio en lugar de confiar a ciegas, y queda registrado con qué configuración se probó. |
| **Impacto / riesgos** | Qué otras partes pueden afectarse; si cambia firmas públicas (p. ej. `ProductOperator.product`). | Permite anticipar regresiones en código que depende de lo modificado. |
| **Evidencia** | Capturas o salida de consola, si aplica. | Muestra el resultado sin tener que ejecutarlo. |
| **Checklist** | Compila, se probó localmente, se actualizó el README, sigue las convenciones, sin archivos de IDE. | Recuerda al autor los mínimos de calidad antes de pedir revisión. |
| **Datos de contacto / autoría** | Usuario de GitHub (lo pone GitHub) y aceptación de las condiciones de contribución si las hubiera. | Se sabe a quién consultar y quién es el autor del aporte. |

### 11.3 Qué nos ofrece GitHub para esto

| Herramienta de GitHub | Qué hace | Cómo nos ayuda |
|---|---|---|
| **Plantilla de Pull Request** (`.github/pull_request_template.md`) | Carga un texto predefinido en la descripción de todo PR nuevo. | Es la forma directa de *pedir los datos de 11.2*: el externo ve los campos a completar y no tiene que adivinar. **Ya la agregamos en este repositorio.** |
| **Plantillas de Issues / Issue Forms** (`.github/ISSUE_TEMPLATE/`) | Formularios con campos obligatorios para reportar bugs o pedir funcionalidades. | La discusión arranca en un issue antes del código y el PR lo referencia. |
| **CONTRIBUTING.md** | GitHub muestra un enlace a este archivo al abrir un issue o un PR. | Deja escritas las reglas de contribución (ramas, commits, estilo). |
| **CODEOWNERS** | Asigna revisores automáticamente según los archivos tocados. | Todo PR externo pasa por `@aspai1` o `@mateopozzo`, que conocen el código. **Ya está configurado.** |
| **Branch protection rules / Rulesets** | Exigen PR, N aprobaciones, revisión de Code Owner, checks en verde y conversaciones resueltas antes del merge. | Nadie, ni externo ni interno, puede integrar en `main`/`develop` sin cumplir los controles. |
| **GitHub Actions (CI)** | Ejecuta workflows (compilar, testear) en cada PR y muestra el resultado como *status check*. | Verifica automáticamente que el cambio compila y funciona antes de que un humano lo revise. Para PRs desde forks, GitHub pide aprobación antes de ejecutar los workflows, lo que evita correr código no confiable. |
| **Vista "Files changed" y comentarios por línea** | Diff lado a lado, comentarios en líneas específicas y *suggested changes* que el autor acepta con un clic. | La revisión y la discusión quedan asociadas al código concreto y al PR, y son trazables. |
| **Reviews: Approve / Request changes / Comment** | Estados formales de revisión. | Queda registrado quién aprobó cada cambio, lo que sirve como auditoría del control de cambios. |
| **Draft Pull Requests** | Marca el PR como "en progreso". | El externo puede mostrar su trabajo temprano sin que se mergee por error. |
| **Keywords de vinculación** (`Closes #n`, `Fixes #n`) | Enlazan PR e issue y cierran el issue al mergear. | Trazabilidad requisito ↔ cambio automática. |
| **Labels, Assignees, Milestones y Projects** | Clasifican el PR (bug, enhancement), asignan responsables y lo ubican en una versión o tablero. | Ordenan el trabajo y muestran qué entra en cada release. |
| **Release notes automáticas** | Generan las notas de una Release a partir de los PR mergeados (agrupables por label). | Si los PR están bien titulados y etiquetados, el changelog de cada versión sale solo. |
| **Checks de seguridad** (Dependabot, code scanning) | Analizan el código y las dependencias del PR. | Detectan vulnerabilidades que un aporte externo pudiera introducir. |

### 11.4 Conclusión

Un PR es la **solicitud de cambio** del proceso de Gestión de la Configuración: alguien propone modificar una línea base, el cambio se evalúa, se aprueba o rechaza y queda registrado. Pedirle al externo que complete una plantilla estructurada da **contexto** (qué y por qué), **verificabilidad** (cómo se probó) y **trazabilidad** (issue, versión, autor, aprobador). Las herramientas de GitHub hacen que esto no dependa de la buena voluntad de cada uno: la plantilla pide los datos, CODEOWNERS asigna revisores, la CI verifica y las reglas de protección impiden integrar algo que no pasó por el proceso.
