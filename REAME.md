# Berry ERP — Requerimientos del MVP
### Sistema de Gestión Interna para Negocio de Compra y Venta de Fruta (Berries)

---

## 1. OBJETIVO DEL MVP

Desarrollar una aplicación web responsiva (optimizada para tablet y smartphone) que reemplace el control manual en Google Sheets, eliminando errores humanos y permitiendo al propietario y operadores tener **visibilidad en tiempo real** de:

- Existencias de materiales de empaque por tipo de fruta.
- Saldos pendientes de clientes y proveedores.
- Movimientos de compra y venta de fruta con trazabilidad de lotes.

**Métricas de éxito del MVP:**
- Reducción a cero del tiempo dedicado a contar manualmente el inventario antes de cada pedido.
- Visibilidad inmediata de cuánto debe cada cliente y cuánto se le debe a cada proveedor.
- Alertas proactivas de pagos a proveedores con 1–2 días de anticipación.

---

## 2. HISTORIAS DE USUARIO (User Stories)

### Módulo A — Inventario de Empaque

---

**US-01: Ver existencias actuales de empaque**

> *Como operador, quiero ver de un vistazo cuántos Clams y Cartons tengo disponibles por tipo de fruta, para saber si puedo surtir un pedido sin contar físicamente.*

**Criterios de Aceptación:**
- La pantalla principal muestra una tabla/tarjeta por tipo de fruta (Zarzamora, Frambuesa, etc.).
- Por cada tipo se muestran: Inventario Inicial ("Hay") + Entradas ("Nuevo viaje") = **Total disponible**.
- Los totales se actualizan en tiempo real sin necesidad de recargar la página.
- Si un material baja de un umbral configurable (ej. < 50 Clams), la celda se resalta en color de alerta.

---

**US-02: Registrar inventario inicial**

> *Como operador, quiero registrar el inventario inicial al comenzar el día o al recibir una entrega, para que el sistema tenga la base correcta de existencias.*

**Criterios de Aceptación:**
- Formulario con selector de: Tipo de fruta | Tipo de empaque (Clam / Carton) | Cantidad.
- Al guardar, el sistema actualiza el campo "Hay" del inventario correspondiente.
- Se registra la fecha y el usuario que realizó el movimiento (trazabilidad).
- El sistema confirma visualmente que el registro fue guardado.

---

**US-03: Registrar nueva entrada de empaque ("Nuevo viaje")**

> *Como operador, quiero registrar cuando llega un nuevo lote de material de empaque, para que se sume automáticamente al inventario disponible.*

**Criterios de Aceptación:**
- Formulario con: Tipo de fruta | Tipo de empaque | Cantidad | Fecha | Notas opcionales.
- El campo "Nuevo viaje" del inventario se incrementa automáticamente.
- El Total disponible se recalcula en el momento del guardado.
- El historial de entradas es consultable.

---

**US-04: Descuento automático de empaque al registrar una venta**

> *Como sistema, quiero descontar automáticamente los Clams y Cartons del inventario cada vez que se registra una venta, para que el inventario siempre refleje la realidad sin intervención manual.*

**Criterios de Aceptación:**
- Al registrar una venta de fruta, el formulario solicita la cantidad de Clams y Cartons utilizados.
- Al confirmar la venta, el sistema descuenta esas cantidades del inventario del tipo de fruta correspondiente.
- Si el inventario disponible es insuficiente, el sistema muestra una advertencia antes de confirmar (pero permite continuar con confirmación del operador).
- El descuento queda registrado como un movimiento de salida vinculado a la venta.

---

### Módulo B — Compra y Venta de Fruta

---

**US-05: Registrar compra de fruta a proveedor**

> *Como operador, quiero registrar cada compra de fruta indicando proveedor, tipo, cantidad y condiciones de pago, para tener trazabilidad de lotes y saber qué se debe.*

**Criterios de Aceptación:**
- Formulario con: Proveedor | Tipo de fruta | Cantidad (kg o cajas) | Fecha | Precio unitario | Monto total | Condición de pago (Contado / Crédito) | Días de crédito.
- Si la condición es "Crédito", se genera automáticamente un registro de saldo pendiente con el proveedor.
- Si es "Contado", se registra el pago inmediato.
- El sistema calcula y muestra la fecha límite de pago.

---

**US-06: Registrar venta de fruta a cliente**

> *Como operador, quiero registrar cada venta indicando cliente, producto y forma de pago, para controlar ingresos y cuentas por cobrar.*

**Criterios de Aceptación:**
- Formulario con: Cliente | Tipo de fruta | Cantidad | Precio | Fecha | Condición de pago (Contado / Crédito) | Clams y Cartons utilizados.
- Si la condición es "Crédito", se genera un saldo pendiente para el cliente.
- El sistema descuenta automáticamente el empaque utilizado (ver US-04).
- Se puede vincular la venta a un lote de compra específico (trazabilidad).

---

### Módulo C — Contabilidad / Cuentas por Cobrar y Pagar

---

**US-07: Ver saldos pendientes de clientes**

> *Como administrador, quiero ver cuánto debe cada cliente en un solo pantallazo, para cobrar con información precisa sin buscar en hojas de cálculo.*

**Criterios de Aceptación:**
- Pantalla con lista de clientes con saldo > $0, ordenados por monto de mayor a menor.
- Por cada cliente: nombre, monto total pendiente, antigüedad del saldo más viejo, número de facturas/ventas pendientes.
- Botón para marcar un pago parcial o total del cliente, con captura del monto recibido.
- Al registrar un pago, el saldo se actualiza en tiempo real.
- Solo el rol Administrador puede ver esta sección.

---

**US-08: Ver saldos pendientes con proveedores**

> *Como administrador, quiero ver cuánto le debo a cada proveedor y cuándo vence cada pago, para nunca perder crédito por un pago olvidado.*

**Criterios de Aceptación:**
- Lista de proveedores con saldo pendiente, ordenados por fecha de vencimiento (los más urgentes primero).
- Por cada proveedor: nombre, monto pendiente, fecha límite de pago, días restantes.
- Los pagos que vencen en **≤ 2 días** se resaltan en color ámbar.
- Los pagos que vencen **hoy o están vencidos** se resaltan en rojo con ícono de alerta.
- El sistema envía una notificación visual (badge en el menú) cuando hay pagos urgentes.
- Botón para registrar el pago y cerrar la deuda con el proveedor.

---

**US-09: Ver panel de resumen financiero (solo Admin)**

> *Como administrador, quiero ver un resumen de la posición financiera del día — cuánto me deben vs. cuánto debo — para tomar decisiones rápidas aunque esté fuera del negocio.*

**Criterios de Aceptación:**
- Panel con 4 métricas clave: Total por cobrar | Total por pagar | Ventas del día | Compras del día.
- Accesible desde el smartphone con la misma información que en la tablet.
- Los datos se reflejan en tiempo real con cada movimiento registrado.

---

## 3. REQUERIMIENTOS FUNCIONALES DETALLADOS

### RF-01: Gestión de Catálogos

| ID | Descripción |
|----|-------------|
| RF-01.1 | CRUD de Tipos de Fruta (Zarzamora, Frambuesa, Arándano, etc.) |
| RF-01.2 | CRUD de Tipos de Empaque (Clam, Carton, con configuración de capacidad) |
| RF-01.3 | CRUD de Clientes (nombre, teléfono, condición de crédito habitual) |
| RF-01.4 | CRUD de Proveedores (nombre, teléfono, días de crédito habitual, alertas configurables) |
| RF-01.5 | Configuración de umbrales de alerta de inventario por tipo de fruta y empaque |

### RF-02: Inventario de Empaque

| ID | Descripción |
|----|-------------|
| RF-02.1 | Registro de inventario inicial ("Hay") por tipo de fruta y tipo de empaque |
| RF-02.2 | Registro de entradas ("Nuevo viaje") con fecha y trazabilidad de usuario |
| RF-02.3 | Cálculo automático: Total = Inventario Inicial + Entradas - Salidas por ventas |
| RF-02.4 | Descuento automático de empaque al confirmar una venta |
| RF-02.5 | Historial de movimientos de inventario filtrable por fecha, tipo de fruta y tipo de empaque |
| RF-02.6 | Alertas visuales cuando el stock baja del umbral configurado |

### RF-03: Módulo de Compras de Fruta

| ID | Descripción |
|----|-------------|
| RF-03.1 | Registro de compra: proveedor, tipo de fruta, cantidad, precio, fecha, condición de pago |
| RF-03.2 | Cálculo automático del monto total (cantidad × precio unitario) |
| RF-03.3 | Generación automática de cuenta por pagar si la condición es "Crédito" |
| RF-03.4 | Cálculo y display de fecha límite de pago según días de crédito |
| RF-03.5 | Historial de compras filtrable por proveedor, fecha y tipo de fruta |

### RF-04: Módulo de Ventas de Fruta

| ID | Descripción |
|----|-------------|
| RF-04.1 | Registro de venta: cliente, tipo de fruta, cantidad, precio, fecha, condición de pago |
| RF-04.2 | Captura de empaque utilizado (Clams y Cartons) en el mismo formulario |
| RF-04.3 | Generación automática de cuenta por cobrar si la condición es "Crédito" |
| RF-04.4 | Descuento simultáneo del inventario de empaque correspondiente |
| RF-04.5 | Historial de ventas filtrable por cliente, fecha y tipo de fruta |

### RF-05: Contabilidad

| ID | Descripción |
|----|-------------|
| RF-05.1 | Dashboard de cuentas por cobrar (clientes deudores) visible solo para Administrador |
| RF-05.2 | Dashboard de cuentas por pagar (proveedores) visible solo para Administrador |
| RF-05.3 | Registro de pagos parciales o totales de clientes |
| RF-05.4 | Registro de pagos a proveedores |
| RF-05.5 | Alerta automática: resaltado ámbar para pagos a proveedores con ≤ 2 días para vencer |
| RF-05.6 | Alerta automática: resaltado rojo para pagos vencidos o que vencen hoy |
| RF-05.7 | Badge de alerta en el menú cuando existen pagos urgentes |
| RF-05.8 | Historial de pagos registrados (cobros y pagos a proveedores) |

### RF-06: Usuarios y Seguridad

| ID | Descripción |
|----|-------------|
| RF-06.1 | Dos roles: **Administrador** (acceso total) y **Operador** (sin acceso a contabilidad/finanzas) |
| RF-06.2 | Inicio de sesión con usuario y contraseña |
| RF-06.3 | Sesiones con expiración configurable (sugerido: 8 horas en tablet, 4 horas en móvil) |
| RF-06.4 | Registro de auditoría: cada movimiento guarda usuario, fecha y hora |
| RF-06.5 | El Administrador puede crear, desactivar y editar usuarios Operadores |

---

## 4. REQUERIMIENTOS NO FUNCIONALES

### RNF-01: Usabilidad y Diseño Responsivo

- La interfaz debe ser **tablet-first** (pantallas de 768–1024px) pero completamente funcional en smartphones (375px+).
- Los formularios de registro de movimientos (venta, compra, entrada de empaque) deben completarse en **máximo 4 taps/clics** en tablet.
- Los campos de cantidad deben permitir entrada numérica directa con teclado numérico en dispositivos táctiles.
- Los botones de acción principal deben tener un tamaño mínimo de 44×44px (estándar de accesibilidad táctil).
- La vista de inventario debe ser legible de un vistazo, sin necesidad de hacer scroll horizontal.

### RNF-02: Rendimiento

- Las pantallas principales (inventario, saldos) deben cargar en **menos de 2 segundos** en una conexión 4G estándar.
- Los formularios de registro deben confirmarse y actualizarse en **menos de 1 segundo** tras el envío.

### RNF-03: Seguridad

- Contraseñas almacenadas con hashing seguro (bcrypt o similar).
- Comunicación cifrada mediante HTTPS.
- Acceso a rutas de contabilidad con validación de rol en el servidor (no solo en el cliente).
- Tokens de sesión con expiración y renovación automática mientras haya actividad.

### RNF-04: Confiabilidad

- Disponibilidad objetivo: 99.5% (tolerancia de ~3.6 horas de inactividad/mes).
- Los formularios deben prevenir el envío doble (doble-click) para evitar registros duplicados.
- Respaldo automático de base de datos diario.

### RNF-05: Escalabilidad futura (post-MVP)

- La arquitectura debe permitir agregar tipos de fruta y empaque sin cambios de código.
- Preparado para agregar notificaciones push (WhatsApp o SMS) en una segunda fase.
- Base de datos diseñada para soportar multi-sucursal en el futuro.

---

## 5. PROPUESTA DE INTERFAZ Y FLUJO

### Vista principal (Tablet — Rol Operador)

```
┌─────────────────────────────────────────────────────┐
│  🍇 Berry ERP                     [👤 Operador]     │
├─────────┬───────────┬─────────────┬─────────────────┤
│ Inventario │  Compras  │   Ventas   │   [+ Registrar] │
├─────────────────────────────────────────────────────┤
│ INVENTARIO DE EMPAQUE                               │
│ ┌──────────────┬────────┬──────────┬──────────────┐ │
│ │ Fruta        │  Clams │  Cartons │    Total     │ │
│ ├──────────────┼────────┼──────────┼──────────────┤ │
│ │ 🫐 Zarzamora │  240   │    48    │   ✅ OK      │ │
│ │ 🍓 Frambuesa │   80   │  ⚠️ 12  │ ⚠️ BAJO     │ │
│ │ 🫐 Arándano  │  150   │    30    │   ✅ OK      │ │
│ └──────────────┴────────┴──────────┴──────────────┘ │
│                      [+ Registrar entrada]          │
└─────────────────────────────────────────────────────┘
```

**Flujo de registro de venta (máximo 4 pasos):**

```
Paso 1: Seleccionar cliente       →  Dropdown buscable
Paso 2: Seleccionar tipo de fruta →  Botones visuales (íconos grandes)
Paso 3: Cantidad + Precio         →  Teclado numérico
Paso 4: Empaque utilizado         →  Clams: [___]  Cartons: [___]
                                  →  [Confirmar venta]

✅ El sistema descuenta empaque y genera la cuenta por cobrar automáticamente.
```

### Vista de contabilidad (Solo Admin)

```
┌─────────────────────────────────────────────────────┐
│  🍇 Berry ERP          [⚠️ 2 pagos urgentes] [Admin]│
├──────────────┬──────────────┬────────────┬──────────┤
│ Por cobrar   │  Por pagar   │  Hoy       │ Historial│
│  $12,400     │   $8,200     │            │          │
├─────────────────────────────────────────────────────┤
│ 🔴 URGENTE: Proveedor Ramírez   $3,400   Vence HOY  │
│ 🟡 PRONTO:  Proveedor Gómez     $2,800   2 días     │
│ ✅ Normal:  Proveedor López     $2,000   5 días     │
│                                                     │
│ [Registrar pago Ramírez]   [Ver historial]          │
└─────────────────────────────────────────────────────┘
```

### Simplificación del Excel actual → Formularios digitales

| Excel actual | Formulario digital |
|---|---|
| Columnas "Hay" editadas manualmente | Campo calculado automáticamente (no editable) |
| "Nuevo viaje" escrito en celda libre | Formulario con validación de tipo y cantidad |
| Suma manual de totales | Calculado en tiempo real por el servidor |
| Deudores en pestaña separada | Módulo dedicado con alertas visuales automáticas |
| Sin roles ni permisos | Dos roles con restricciones reales en el servidor |
| Sin historial de cambios | Registro de auditoría completo con usuario y hora |

---

## 6. ESTIMACIONES DE TIEMPO POR FEATURE

> Estimaciones en días de desarrollo para un equipo de 1 desarrollador full-stack (o 1 backend + 1 frontend).  
> Incluye diseño, desarrollo, pruebas básicas y ajustes de QA.

| # | Feature / Módulo | Complejidad | Días estimados |
|---|---|---|---|
| 1 | Setup inicial: proyecto, base de datos, autenticación, roles | Media | 4 |
| 2 | Catálogos: Frutas, Empaques, Clientes, Proveedores (CRUD) | Baja | 3 |
| 3 | Inventario de empaque: vista + registro inicial ("Hay") | Baja | 2 |
| 4 | Inventario: registro de entradas ("Nuevo viaje") + recálculo | Baja | 2 |
| 5 | Módulo de Ventas: formulario + descuento automático de empaque | Alta | 5 |
| 6 | Módulo de Compras: formulario + generación de cuenta por pagar | Media | 4 |
| 7 | Contabilidad: cuentas por cobrar (clientes deudores) | Media | 3 |
| 8 | Contabilidad: cuentas por pagar + alertas de vencimiento | Media | 4 |
| 9 | Dashboard resumen financiero (Admin) | Media | 2 |
| 10 | Alertas visuales: badges, colores de urgencia, umbrales de inventario | Baja | 2 |
| 11 | Historial de movimientos (inventario, ventas, compras, pagos) | Baja | 2 |
| 12 | Diseño responsivo: optimización tablet + smartphone | Media | 3 |
| 13 | QA final, correcciones y despliegue en producción | — | 4 |
| | **TOTAL ESTIMADO MVP** | | **~40 días hábiles** |

> 📌 **Nota:** 40 días hábiles ≈ **8–9 semanas** con 1 desarrollador full-stack trabajando en el proyecto. Con un equipo de 2 personas (backend + frontend en paralelo), puede reducirse a **5–6 semanas**.

### Fases sugeridas de entrega

| Fase | Contenido | Entrega estimada |
|---|---|---|
| **Fase 1 — Core** | Setup + Catálogos + Inventario completo + Ventas | Semana 4 |
| **Fase 2 — Financiero** | Compras + Contabilidad + Alertas + Dashboard | Semana 7 |
| **Fase 3 — Pulido** | Historial + Responsivo + QA + Despliegue | Semana 9 |

---

*Documento elaborado para: MVP Berry ERP — Versión 1.0*  
*Enfoque: Tablet y Smartphone · Roles: Administrador y Operador*
