# Arquitectura del Framework

## Objetivo

Este proyecto implementa un framework de automatización End-to-End utilizando Playwright y TypeScript.

El objetivo principal es validar una migración entre una aplicación Legacy y una aplicación Modern garantizando que ambas mantienen el mismo comportamiento funcional.

---

## Objetivos específicos

- Automatizar pruebas E2E.
- Comparar resultados entre Legacy y Modern.
- Generar evidencias automáticas.
- Facilitar el mantenimiento mediante Page Object Model.
- Integrar la ejecución con GitHub Actions.
- Preparar el framework para integraciones con Jira mediante API.

---

## Principios de diseño

- Separación de responsabilidades.
- Reutilización de código.
- Escalabilidad.
- Legibilidad.
- Bajo acoplamiento.
- Alta cohesión.

---

## Patrones utilizados

- Page Object Model (POM)
- DRY (Don't Repeat Yourself)
- Single Responsibility Principle
- Configuración centralizada