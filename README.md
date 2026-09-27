# Trabajo-Practico-GSWC

Trabajo práctico de Gestión de la Configuración de Software. Es un programa Java simple que imprime "Hello World" y el producto de dos números usando la clase `ProductOperator`.

## Archivos

- `Main.java`: punto de entrada del programa.
- `ProductOperator.java`: tiene el método `product(a, b)`, que multiplica dos enteros.
- `.github/CODEOWNERS`: define quiénes revisan los Pull Requests.
- `.github/pull_request_template.md`: plantilla que se completa al abrir un PR.

## Cómo ejecutarlo

Se necesita Java (JDK 8 o superior).

```bash
javac Main.java ProductOperator.java
java Main
```

Salida:

```text
Hello World
15
```

## Ramas

Usamos Git Flow: `main` (producción), `develop` (integración), `feature/*`, `release/*` y `hotfix/*`. Los cambios entran siempre por Pull Request.

Versión actual: **1.0.1**

---

## ¿Qué documentaríamos en el README?

- **Qué es el proyecto**, para que cualquiera lo entienda sin leer el código.
- **Cómo ejecutarlo**, para que se pueda probar en cualquier máquina.
- **Cómo se trabaja** (ramas, versiones, PRs), para que todos sigan las mismas reglas.

El README se versiona en el repositorio junto con el código, así la documentación siempre coincide con la versión.

## ¿Qué le pediríamos a un externo que abre un Pull Request?

Alguien de afuera no conoce el proyecto, y nosotros no sabemos por qué hizo el cambio. Por eso le pediríamos:

- **Qué cambió y por qué**: el código muestra el qué, pero no el motivo.
- **Issue relacionado**: para saber qué problema o pedido resuelve.
- **Cómo lo probó**: para poder verificar que funciona.
- **Qué puede afectar**: para evitar romper otras partes.

GitHub nos ayuda con:

- **Plantilla de PR**: le muestra al externo los campos a completar. Ya está en este repo.
- **CODEOWNERS**: asigna revisores automáticamente.
- **Reviews y comentarios en el código**: permiten aprobar o pedir cambios línea por línea.
- **Protección de ramas**: impide mergear sin aprobación.
- **GitHub Actions**: compila y prueba el código automáticamente en cada PR.
