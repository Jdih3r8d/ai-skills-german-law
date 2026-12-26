# Guía rápida

Este repositorio reúne tres partes:

- `plugins/`: la colección [AI-Skills-German-Law](https://github.com/borghei/AI-Skills-German-Law), con 345 guías en 66 áreas.
- `extern/`: cinco paquetes de otros repositorios ([origen y licencias](extern/README.md)).
- `propio/`: guías creadas para este repositorio.

## Qué usar en cada caso

| Situación | Paquete |
|---|---|
| Pagar menos impuestos legalmente con un Einzelunternehmen | `ahorro-fiscal-einzelunternehmen` |
| Día a día del negocio: facturas, gastos, IVA, contratos | `solo-selbststaendige-praxis` |
| Recurrir una liquidación de Hacienda o pedir un aplazamiento | `steuerrecht` |
| Inspección, balance o cuestiones fiscales complejas | `steuerrecht-anwalt-und-berater` |
| Declaración de una persona empleada | `steuer-skill` (no sirve para autónomos) |
| Coche en leasing con defectos, devolución o fin de contrato | `leasingrecht-praxis` |
| Defectos en una compra | `vertragsrecht` |
| Pedir información a un ayuntamiento y discutir las tasas | `informationsfreiheit-presseauskunft` |
| Recurrir una decisión administrativa | `verwaltungsrecht` |

## Instalar en Claude Code

```text
/plugin marketplace add Jdih3r8d/ai-skills-german-law
/plugin install ahorro-fiscal-einzelunternehmen@ai-skills-german-law
```

Instala solo lo que necesites: cada paquete ocupa contexto.

## Consultar leyes y sentencias en vivo (opcional)

[german-legal-mcp](https://github.com/metaneutrons/german-legal-mcp) consulta leyes federales y de los 16
estados, incluido Baden-Württemberg, y sentencias. Es un programa externo con licencia GPL-3.0 y no está
copiado aquí. **Aún no se ha probado con este repositorio.** Necesita Node.js 24 o posterior:

```bash
claude mcp add german-legal -- npx -y @metaneutrons/german-legal-mcp@4.3.4
```

## Actualizar

```bash
git fetch https://github.com/borghei/AI-Skills-German-Law.git main
git merge FETCH_HEAD
```

Las novedades de `extern/` se copian a mano desde su origen.

## Límites

Todo son borradores, no asesoramiento. Comprueba las citas marcadas `[unverifiziert – prüfen]` y no subas
datos personales, contratos ni documentos fiscales a este repositorio: es público.
