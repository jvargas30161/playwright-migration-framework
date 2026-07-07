# Decisiones del Framework

## DEC-001

Los tests se ejecutarán inicialmente en Chromium.

Motivo:

- Es el navegador más utilizado.
- Reduce el tiempo de ejecución durante el desarrollo.

Impacto:

- Firefox y WebKit se ejecutarán únicamente en CI.

Cada decisión tendrá un identificador (DEC-001, DEC-002, etc.).


## DEC-002

Se utilizará el patrón **Page Object Model (POM)** con una clase base (`BasePage`).

### Motivo

- Evitar duplicación de código.
- Centralizar funcionalidades comunes.
- Facilitar el mantenimiento.
- Mejorar la escalabilidad del framework.

### Impacto

Todas las páginas heredarán de `BasePage`, reutilizando métodos comunes como navegación, esperas, capturas de pantalla y validaciones.

## DEC-003

La clase `BasePage` será la clase padre de todos los Page Objects.

### Motivo

Centralizar funcionalidades comunes para evitar duplicación de código y facilitar el mantenimiento.

### Impacto

Todas las páginas del framework heredarán de `BasePage` y dispondrán del objeto `Page` de Playwright mediante herencia.

## DEC-004

Los métodos reutilizables de navegación, sincronización y captura de evidencias se implementarán en `BasePage`.

### Motivo

Evitar duplicar lógica común en todos los Page Objects y mantener una única implementación para funcionalidades compartidas.

### Impacto

Cualquier nueva página heredará automáticamente estos métodos, reduciendo código repetido y facilitando el mantenimiento del framework.