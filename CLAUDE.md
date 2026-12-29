# Framework de automatización web

## Herramienta
- Playwright con TypeScript.

## Estructura
- `tests/`: tests
- `pages/`: Page Objects
- `data/`: datos de prueba

## Selectores
- Usa selectores por rol (`getByRole`) o por `data-testid` (`getByTestId`).
- Evita XPath y CSS frágiles.

## Esperas
- Nunca uses esperas fijas (`waitForTimeout`); usa las esperas automáticas de Playwright.

## Tests
- Cada test debe ser independiente.
- Cada test debe tener al menos una aserción que verifique un resultado real.
- Los nombres de los tests describen el comportamiento esperado, en español.

## Flujo de trabajo
- Antes de escribir un test, usa el MCP de Playwright para abrir la página y obtener los selectores reales.
