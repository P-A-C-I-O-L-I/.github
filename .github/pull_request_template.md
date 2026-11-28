## Qué cambia

<!-- Resumen del cambio en una o dos frases. -->

## Por qué

<!-- Problema o tarea que resuelve. Usa "Closes #N" si el PR completa el issue, o "Refs #N" si solo lo avanza. -->

## Cómo se probó

<!-- Tests agregados o ejecutados y su resultado. -->

## Checklist

- [ ] Cumple los criterios de aceptación del issue
- [ ] Tests en los niveles que corresponden, todos en verde
- [ ] Ruff y mypy sin errores; umbrales de cobertura cumplidos
- [ ] Sin datos reales ni credenciales
- [ ] Documentación afectada actualizada (README, contratos, ADRs)
- [ ] Si toca datos de tenants: cubierto por la suite de aislamiento
- [ ] Si cambia un contrato: actualizado en el repositorio de contratos
- [ ] Commits firmados (Verified)

### Flujo con agentes (ADR-0016) — solo si el PR cambia comportamiento

- [ ] Los tests se escribieron con test-designer **antes** del código, y la salida de pytest en rojo está pegada abajo.
- [ ] El código se escribió con implementer, sin modificar los tests diseñados.
- [ ] Se ejecutaron contract-reviewer, security-reviewer y quality-reviewer; sus hallazgos BLOQUEANTES están resueltos.
- [ ] Los hallazgos no aplicados están listados con su razón.

<details><summary>Evidencia: tests en rojo antes de implementar</summary>

```
(pegar salida de uv run pytest)
```

</details>
