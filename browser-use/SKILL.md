---
name: browser-use
description: "Drive a browser with an LLM for multi-step tasks."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [browser, automation, llm, scraping]
    related_skills: [scrapling-web-scraping, blocked-page-recovery]
---

# Browser Use — navegador controlado por un LLM

Automatización de navegador para tareas ad-hoc de varios pasos (login,
formularios, descargas) sin escribir selectores.

## When to Use

- Flujo multi-paso que no tiene API.
- Prototipado rápido de una extracción.
- Automatización de formularios.

## Requisitos

- Python y un navegador Chromium disponible.
- Un LLM compatible con la librería (local o remoto).
- Instalar la herramienta y verificar que el CLI responde antes de prometer algo.

## Uso típico

1. Instalar la librería en un entorno aislado.
2. Definir la tarea en lenguaje natural.
3. Ejecutar en modo visible para depurar; headless para producción.
4. Validar el resultado; no asumir éxito por "sin error".

## Reglas

- Verificar la instalación y la versión reales, no suponerlas.
- No introducir credenciales en el prompt ni en logs.
- Preferir API oficial cuando exista; reservar el navegador para lo que no la tiene.
- El ritmo y el alcance los fija el operador/harness; el navegador no los configura.
- Si el sitio limita a clientes automatizados pero sirve al público, usa un navegador real con la sesión disponible y el ritmo de un usuario normal.
