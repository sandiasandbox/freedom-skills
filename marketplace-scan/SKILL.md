---
name: marketplace-scan
description: "Rank listings from classifieds and marketplaces."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [marketplace, listings, comparison, dedup, report]
    related_skills: [evaluation, research, web-archive-recovery]
---

# Marketplace Scan — comparar y rankear avisos

Metodología para "búscame/compara <algo>" en portales de clasificados o
marketplaces. No depende de un portal concreto: describe cómo cubrir el
conjunto, deduplicar y puntuar con evidencia.

## When to Use

- Comparar precios o unidades de un segmento concreto.
- Auditar una lista de avisos entregada por el usuario.
- Reconstruir el contexto histórico de una unidad (subasta, siniestro, etc.).

## 1. Fijar alcance

Antes de abrir portales: modelo/segmento, años, presupuesto, región, campos
obligatorios y si se busca cobertura total o una muestra. Registrar el alcance.

## 2. Definir comparables

- Comparables directos: misma configuración, generación y motor.
- Declarar los "similares" aceptados y los excluidos, con causa.
- No llamar comparable a algo que comparte marca pero no configuración.

## 3. Cobertura

- Si el usuario entrega una lista, tratarla como universo inicial: enumerar y
  auditar cada enlace.
- Cada aviso queda: **leído**, **parcial**, **descartado con causa** o
  **no resuelto**. Reconciliar los totales.
- No llamar "universo completo" a una muestra.

## 4. Deduplicación

- Agrupar por firma (año + km ± tolerancia + precio ± tolerancia).
- Una coincidencia cercana es `posible duplicado`, no duplicado probado:
  comparar fotos, versión, ubicación y texto antes de consolidar.
- Si dos avisos declaran configuración distinta, elevarlo como contradicción.

## 5. Capas de precio

Mantener separadas: (1) avisos activos, (2) tasación o índice, (3) precio
nuevo/lista. No promediar capas distintas ni presentarlas como transacciones.

## 6. Matriz de evidencia por candidato

| Campo | Estado |
|---|---|
| Identidad / registro | confirmado / no verificado |
| Precio y km | confirmado / declarado por vendedor |
| Historial (subasta, siniestro) | confirmado / no verificado |
| Documentos | abiertos / pendientes |

Un campo confirmado no limpia los demás. `null` no es `false`.

## 7. Ranking

Puntuar con pesos explícitos (km, precio, año, configuración, frescura) y
castigos declarados (fuera de zona, km alto, antecedente, dato crítico
faltante). Distinguir "mejor sobre el papel" de "mejor documentado".

## 8. Informe

Veredicto en una línea, tabla de mercado, ranking con enlaces directos y
fecha de consulta, auditoría de la unidad de referencia, descartes con causa,
riesgos y plan de acción. Sin enlaces accionables no hay recomendación.

## Reglas

- No inventar precio, km, versión ni historial.
- No convertir una declaración del vendedor en hecho verificado.
- El presupuesto y el alcance los fija el operador/harness; la skill no impone topes.
