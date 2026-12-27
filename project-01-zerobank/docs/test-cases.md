# Casos de prueba – ZeroBank

## Información general

- **Proyecto:** ZeroBank
- **Tipo de pruebas:** Pruebas funcionales y automatizadas
- **Herramienta:** Cypress
- **Aplicación:** http://zero.webappsecurity.com

## TC-001 – Validar página de inicio

- **Objetivo:** Verificar que la página principal se visualice correctamente.
- **Precondiciones:** La aplicación está disponible.
- **Pasos:**
  1. Acceder a la URL de ZeroBank.
  2. Verificar que el banner principal esté visible.
  3. Verificar el texto "Online Banking".
- **Resultado esperado:** La página principal carga correctamente y muestra sus elementos principales.
- **Estado:** Pendiente de ejecución.

## TC-002 – Inicio de sesión

- **Objetivo:** Validar el acceso a la aplicación con credenciales de prueba.
- **Precondiciones:** La aplicación permite acceder al formulario de inicio de sesión.
- **Pasos:**
  1. Seleccionar Sign in.
  2. Introducir el usuario de prueba.
  3. Introducir la contraseña de prueba.
  4. Enviar el formulario.
- **Resultado esperado:** El usuario accede correctamente a su cuenta.
- **Estado:** Pendiente de ejecución.

## TC-003 – Transferencia de fondos

- **Objetivo:** Validar el flujo de transferencia entre cuentas.
- **Precondiciones:** El usuario inició sesión y tiene acceso a la sección de transferencias.
- **Pasos:**
  1. Acceder a Transfer Funds.
  2. Seleccionar la cuenta de origen.
  3. Seleccionar la cuenta de destino.
  4. Introducir el monto.
  5. Introducir una descripción.
  6. Enviar la transferencia.
- **Resultado esperado:** La aplicación confirma el envío de la transacción.
- **Estado:** Pendiente de ejecución.

## TC-004 – Actualización del gráfico

- **Objetivo:** Verificar la interacción con el gráfico de información financiera.
- **Precondiciones:** El usuario inició sesión.
- **Pasos:**
  1. Acceder a la sección My Money Map.
  2. Verificar que el gráfico esté visible.
  3. Seleccionar uno de sus elementos.
- **Resultado esperado:** El gráfico se visualiza y permite interactuar con sus elementos.
- **Estado:** Pendiente de ejecución.

---

**Nota:** Los estados se actualizarán según los resultados reales de ejecución.
