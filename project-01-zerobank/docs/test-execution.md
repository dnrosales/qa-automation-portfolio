# Ejecución de pruebas – ZeroBank

## Información de ejecución

- **Proyecto:** ZeroBank
- **Herramienta:** Cypress
- **Versión de Cypress:** 16.7.0
- **Navegador:** Google Chrome
- **Tipo de ejecución:** Automatizada

## Resumen de resultados

| ID | Caso de prueba | Resultado |
|---|---|---|
| TC-001 | Validar página de inicio | Bloqueado |
| TC-002 | Inicio de sesión | Bloqueado |
| TC-003 | Transferencia de fondos | Bloqueado |
| TC-004 | Actualización del gráfico | Bloqueado |

## Incidencias encontradas

Durante la carga inicial de ZeroBank se identificaron errores HTTP 404 en recursos CSS y JavaScript.

También se observaron las siguientes excepciones:

- `Placeholders is not defined`
- `$ is not defined`

Estos errores se reprodujeron tanto en Google Chrome como durante la ejecución con Cypress.

## Observaciones

Las excepciones de JavaScript impidieron que Cypress continuara con la ejecución de los casos de prueba.

Se documentó el hallazgo en el reporte BUG-001.

## Estado general

Ejecución bloqueada por incidencias detectadas durante la carga inicial de la aplicación.

**Nota:** Los resultados se actualizarán cuando se pueda completar una nueva ejecución.
