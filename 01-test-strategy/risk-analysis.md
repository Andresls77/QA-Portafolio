# Análisis de Riesgos de Calidad (Risk-Based Testing) — SauceDemo

* **Sistema Bajo Prueba:** SauceDemo Web App (`https://www.saucedemo.com/`)
* **Versión del Documento:** 1.0
* **Estándar de Referencia:** ISTQB Certified Tester Foundation Level (CTFL) — Pruebas Basadas en el Riesgo
* **Documentos Relacionados:** [`IEEE-829-test-plan-saucedemo.md`](./IEEE-829-test-plan-saucedemo.md) · [`RTM-saucedemo.md`](./RTM-saucedemo.md)

---

## 1. Propósito y Metodología

El objetivo de este análisis es identificar los riesgos de producto (funcionales, financieros, de seguridad y de interfaz) que podrían afectar la experiencia del usuario o la integridad operativa del flujo de compra en **SauceDemo**, con el fin de **priorizar el diseño y orden de ejecución de los casos de prueba**.

### Escala de Evaluación (Probabilidad × Impacto)

* **Probabilidad de ocurrencia:**
  * **Alta:** Fallo recurrente en flujos principales o perfiles específicos del sistema.
  * **Media:** Fallo condicionado a ciertas combinaciones de datos o transiciones de estado.
  * **Baja:** Fallo poco frecuente, pero crítico si ocurre.
* **Impacto en el negocio / usuario:**
  * **Alto:** Impide completar la compra, compromete el control de acceso o genera cálculos monetarios erróneos.
  * **Medio:** Degrada la usabilidad o requiere pasos adicionales sin bloquear completamente el sistema.
  * **Bajo:** Defecto cosmético menor sin afectación funcional.

| Probabilidad \ Impacto | Bajo | Medio | Alto |
| :--- | :---: | :---: | :---: |
| **Alta** | Medio | **Alto** | **Crítico** |
| **Media** | Bajo | Medio | **Alto** |
| **Baja** | Bajo | Bajo | **Alto** |

---

## 2. Registro y Matriz de Riesgos de Producto

| ID Riesgo | Módulo | Descripción del Riesgo | Tipo de Riesgo | Prob. | Impacto | Nivel de Riesgo | Mitigación y Cobertura (RTM) | Estado / Hallazgo |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **RSK-01** | Checkout | Error en el cálculo del impuesto (`Tax 8%`) o del monto total a pagar sobre el subtotal. | Negocio / Financiero | Media | Alto | **Alto** | Validar precisión aritmética con múltiples combinaciones de productos (`REQ-CHK-02` / `TC-SAUCE-005`). | Mitigado (`PASSED`) |
| **RSK-02** | Autenticación | Acceso indebido de cuentas restringidas (`locked_out_user`) al catálogo protegido. | Seguridad / Acceso | Baja | Alto | **Alto** | Ejecutar pruebas negativas con credenciales bloqueadas y verificar mensaje de denegación (`REQ-AUTH-02` / `TC-SAUCE-002`). | Mitigado (`PASSED`) |
| **RSK-03** | Autenticación | Bloqueo de usuarios legítimos (`standard_user`) por fallos en la validación de sesión. | Funcional | Baja | Alto | **Alto** | Validar inicio de sesión exitoso y redirección al inventario (`REQ-AUTH-01` / `TC-SAUCE-001`). | Mitigado (`PASSED`) |
| **RSK-04** | Carrito | Desincronización del contador del carrito o pérdida de ítems agregados al navegar en el flujo. | Funcional / Estado | Media | Alto | **Alto** | Aplicar BVA (0, 1 y N ítems) y transición de estados (`REQ-CART-01` / `TC-SAUCE-003`). | Mitigado (`PASSED`) |
| **RSK-05** | Checkout | Envío de órdenes incompletas por falta de validación en campos obligatorios (`First Name`, `Last Name`, `Zip Code`). | Integridad de Datos | Media | Alto | **Alto** | Probar combinaciones vacías mediante tabla de decisión y EP (`REQ-CHK-01` / `TC-SAUCE-004`). | Mitigado (`PASSED`) |
| **RSK-06** | Checkout | Incapacidad de editar correctamente el campo `Last Name` (sobrescritura o bloqueo de entrada) impidiendo completar el formulario. | Funcional / UX | Alta | Alto | **Crítico** | Validar edición limpia de todos los campos del comprador (`REQ-CHK-03` / `TC-SAUCE-007`). | **Materializado (`BUG-002`)** |
| **RSK-07** | Catálogo / UI | Renderizado de imágenes rotas o incorrectas por producto, generando desconfianza en el usuario. | UI / Usabilidad | Alta | Medio | **Alto** | Inspeccionar correspondencia visual entre título, descripción e imagen (`REQ-UI-01` / `TC-SAUCE-006`). | **Materializado (`BUG-001`)** |

---

## 3. Estrategia de Priorización y Criterios de Decisión

1. **Orden de Ejecución:** Los casos vinculados a riesgos **Críticos** y **Altos** (`TC-SAUCE-001` a `TC-SAUCE-007`) se ejecutan en la primera ronda de pruebas (*Smoke* y *Sanity*) antes de cualquier prueba exploratoria secundaria.
2. **Retroalimentación Post-Ejecución:** Los riesgos **RSK-06** y **RSK-07** se materializaron durante la ejecución con el perfil `problem_user`, derivando en los reportes de defectos **`BUG-002`** y **`BUG-001`**, respectivamente. Conforme a los criterios de salida del Plan de Pruebas, el release no puede aprobarse hasta corregir ambos defectos y ejecutar una regresión completa.
