# Guía de Trabajo — Integrante 2: Sistema Propuesto, Requisitos (RF/RNF) e Historias de Usuario (H.U.)

> **Proyecto:** Sistema de Gestión Integral para la Licorería **"El Barril Dorado" C.A.** *(nombre ficticio editable según decisión final del equipo)*  
> **Metodología:** Proceso Unificado de Rational (**RUP**) — **Fase de Inicio**  
> **Plazo total del equipo:** 5 días (entrega este jueves)  
> **Plazo sugerido para el Integrante 2:** **Días 1 al 3** (entrega del catálogo de RF/Actores al Integrante 3 a más tardar el **Día 2 en la noche** para no bloquear los Casos de Uso).

---

## 1. Objetivo, Alcance en la Pizarra y Dependencias

### 1.1 Objetivo del Integrante 2
Definir con claridad **qué hará el sistema propuesto** y **bajo qué restricciones operará**, traduciendo las necesidades detectadas en la licorería en especificaciones verificables que sirvan de contrato técnico para el modelado UML y el documento final de la Fase de Inicio.

### 1.2 Secciones de la pizarra asignadas
Tu trabajo cubre tres bloques fundamentales anotados en la pizarra de clase:
1. **Sistema Propuesto:** visión general, alcance y módulos del software.
2. **Requisitos Funcionales (RF) y Requisitos No Funcionales (RNF):** catálogo formal iniciando con `RF-01: Iniciar Sesión` (con *Descripción*, *Actor* y *Criterio de Aceptación*).
3. **Historias de Usuario (`H.U.`):** representación centrada en cada rol del negocio vinculada a los RF principales.

### 1.3 Mapa de dependencias con el equipo
| Relación | Integrante | Qué necesitas recibir / Qué debes entregar | Cuándo |
| :--- | :--- | :--- | :--- |
| **Entrada (dependencia)** | **Integrante 1** | Contexto del negocio, problemas actuales y confirmación de los **roles/actores oficiales** del organigrama. | Día 1 |
| **Salida crítica** | **Integrante 3** | Lista congelada de **Actores estándar** y catálogo numerado de **RF (`RF-01` a `RF-15`)** para construir los Diagramas y Especificaciones de Casos de Uso. | Día 2 (noche) |
| **Salida de integración** | **Integrante 4** | Documento limpio con Sistema Propuesto, RF, RNF y H.U. para integrar en el informe final, matriz de trazabilidad y presentación. | Día 3 |

> **Regla de oro de consistencia:** Usa **exactamente** los cuatro nombres de actores estándar acordados por el equipo en todos los RF, H.U. y tablas:
> - `Administrador / Gerente`
> - `Cajero`
> - `Encargado de Almacén`
> - `Vendedor / Despachador`

---

## 2. Definición Base del Sistema Propuesto

### 2.1 Descripción general
Se propone desarrollar una **aplicación web de gestión operativa y administrativa** para la **Licorería "El Barril Dorado" C.A.**, diseñada para centralizar el control de inventario (botellas, cajas, lotes y envases retornables), agilizar el proceso de ventas en mostrador (POS), formalizar las compras a proveedores y generar reportes gerenciales confiables en tiempo real. El sistema sustituye los registros manuales en cuadernos y hojas de cálculo dispersas por una plataforma unificada con control de acceso por roles.

### 2.2 Alcance del sistema (Fase de Inicio — Versión 1.0)

**Qué INCLUYE el sistema:**
- Autenticación de usuarios y control de permisos por rol (`Administrador / Gerente`, `Cajero`, `Encargado de Almacén`, `Vendedor / Despachador`).
- Gestión completa de productos (licores, cervezas, bebidas no alcohólicas, hielo, combos), categorías, marcas, presentaciones y precios.
- Control de inventario por unidades y cajas, registro de lotes/fechas de vencimiento, gestión de envases retornables, alertas de stock mínimo y registro de mermas/roturas.
- Gestión de proveedores, emisión de órdenes de compra y recepción de mercancía con actualización automática de stock.
- Módulo de Punto de Venta (POS) con apertura/cierre de caja, registro de ventas, cálculo de impuestos, emisión de comprobante/factura, verificación obligatoria de mayoría de edad y manejo de devoluciones/anulaciones autorizadas.
- Reportes gerenciales filtrables por fecha (ventas, arqueo de caja, inventario valorizado, rotación de productos y compras) con exportación a PDF/Excel.

**Qué QUEDA FUERA en esta fase (exclusiones explícitas):**
- Tienda en línea (e-commerce) para compras directas del cliente final por internet.
- Aplicación móvil nativa para repartidores o seguimiento GPS de entregas a domicilio (delivery).
- Integración directa por hardware con impresoras fiscales homologadas o puntos de venta bancarios (en esta versión se registran referencias de pago y se emiten comprobantes digitales/imprimibles estándar).
- Módulo de nómina, contabilidad fiscal completa o declaración automática ante entes tributarios.

### 2.3 Resumen de los 5 módulos del sistema
| # | Módulo | Propósito principal | Actores principales |
| :---: | :--- | :--- | :--- |
| **1** | **Autenticación y Usuarios** | Controlar el ingreso seguro al sistema, administrar cuentas y asignar permisos según el cargo. | Todos los roles (gestión exclusiva de `Administrador / Gerente`) |
| **2** | **Inventario y Productos** | Administrar el catálogo de bebidas, controlar existencias, lotes, envases retornables, mermas y alertas de reposición. | `Encargado de Almacén`, `Administrador / Gerente`, `Vendedor / Despachador` (consulta) |
| **3** | **Compras y Proveedores** | Gestionar distribuidoras/proveedores, generar órdenes de compra y registrar la entrada de mercancía al almacén. | `Administrador / Gerente`, `Encargado de Almacén` |
| **4** | **Punto de Venta (POS) y Caja** | Operar la caja diaria, facturar ventas rápidas en mostrador, validar mayoría de edad y controlar devoluciones. | `Cajero`, `Vendedor / Despachador`, `Administrador / Gerente` |
| **5** | **Reportes Gerenciales** | Consolidar indicadores de ventas, cierres de caja, compras y movimientos de inventario para la toma de decisiones. | `Administrador / Gerente` |

---

## 3. Requisitos Funcionales (RF)

> **Formato de la pizarra:** Cada requisito funcional debe incluir obligatoriamente su código y nombre (iniciando por `RF-01: Iniciar Sesión`), **Descripción**, **Actor** y **Criterio de Aceptación**.

### Módulo 1: Autenticación y Usuarios

#### RF-01: Iniciar Sesión
- **Descripción:** El sistema debe permitir a los usuarios registrados autenticarse mediante su nombre de usuario (o correo electrónico) y contraseña para acceder únicamente a los módulos autorizados según su rol.
- **Actor:** `Administrador / Gerente`, `Cajero`, `Encargado de Almacén`, `Vendedor / Despachador`.
- **Criterio de Aceptación:**
  - Si las credenciales son válidas y el usuario está activo, el sistema redirige al panel principal correspondiente a su rol en menos de 3 segundos.
  - Si las credenciales son incorrectas o el usuario está inactivo, el sistema bloquea el acceso y muestra un mensaje claro de error sin revelar qué campo falló.
  - Tras 5 intentos fallidos consecutivos, la cuenta se bloquea temporalmente por 15 minutos y se registra el evento.

#### RF-02: Gestionar Usuarios y Roles
- **Descripción:** El sistema debe permitir crear, consultar, editar y desactivar cuentas de usuario, asignando uno de los cuatro roles oficiales del negocio (`Administrador / Gerente`, `Cajero`, `Encargado de Almacén`, `Vendedor / Despachador`).
- **Actor:** `Administrador / Gerente`.
- **Criterio de Aceptación:**
  - No se permite registrar dos usuarios con el mismo nombre de usuario o correo electrónico.
  - Al desactivar un usuario, sus registros históricos (ventas, compras, movimientos) se conservan intactos, pero no puede volver a iniciar sesión.
  - Los cambios de rol surten efecto de forma inmediata en la siguiente acción o inicio de sesión del usuario afectado.

#### RF-03: Cerrar Sesión y Restablecer Contraseña
- **Descripción:** El sistema debe permitir a cualquier usuario autenticado cerrar su sesión de forma segura y solicitar o ejecutar el cambio de contraseña (o restablecimiento asistido por el administrador).
- **Actor:** `Administrador / Gerente`, `Cajero`, `Encargado de Almacén`, `Vendedor / Despachador`.
- **Criterio de Aceptación:**
  - Al cerrar sesión, el token o sesión activa se invalida y el botón "Atrás" del navegador no permite visualizar pantallas protegidas.
  - La nueva contraseña debe cumplir la política mínima de seguridad (al menos 8 caracteres, incluyendo letras y números) y no puede ser igual a la anterior.

---

### Módulo 2: Inventario y Productos

#### RF-04: Gestionar Catálogo de Productos, Categorías y Marcas
- **Descripción:** El sistema debe permitir registrar, modificar, consultar y deshabilitar productos de la licorería, clasificándolos por categoría (ron, whisky, cerveza, vino, refrescos, hielo, combos), marca, presentación/volumen (ml/L), código de barras/SKU, precio de compra, precio de venta y unidad de medida (botella, lata, caja).
- **Actor:** `Administrador / Gerente`, `Encargado de Almacén`.
- **Criterio de Aceptación:**
  - Cada producto debe tener un código SKU o código de barras único y un precio de venta mayor que cero.
  - El sistema permite buscar productos por nombre, código de barras, categoría o marca en menos de 2 segundos.
  - Los productos con historial de ventas o compras no se eliminan físicamente, sino que pasan a estado "Inactivo".

#### RF-05: Controlar Stock, Lotes y Fechas de Vencimiento
- **Descripción:** El sistema debe mantener actualizado en tiempo real el inventario disponible por producto, registrando lotes y fechas de vencimiento para bebidas perecederas (como cervezas, vinos espumosos, mezcladores y refrescos) bajo criterio FEFO (primero en vencer, primero en salir).
- **Actor:** `Encargado de Almacén`, `Vendedor / Despachador` (solo consulta).
- **Criterio de Aceptación:**
  - Toda entrada por compra incrementa el stock y toda salida por venta o merma lo descuenta automáticamente.
  - El sistema muestra una alerta visual para los lotes próximos a vencer en los siguientes 30 días.
  - El `Vendedor / Despachador` puede consultar existencias disponibles en tiempo real pero no puede modificar cantidades manualmente.

#### RF-06: Controlar Envases Retornables y Cajas
- **Descripción:** El sistema debe registrar el inventario separado de envases y gaveras/cajas retornables (llenos y vacíos), vinculándolos tanto a las ventas con depósito/canje como a la reposición con proveedores de cerveza y refrescos.
- **Actor:** `Encargado de Almacén`, `Cajero`, `Vendedor / Despachador`.
- **Criterio de Aceptación:**
  - Al vender una caja retornable, el sistema permite indicar si el cliente entrega envase vacío (canje) o paga el depósito correspondiente.
  - El inventario refleja por separado las unidades de envases llenos, envases vacíos en depósito y cajas prestadas/en tránsito.

#### RF-07: Generar Alertas de Stock Mínimo
- **Descripción:** El sistema debe permitir configurar un umbral de stock mínimo por producto y generar alertas automáticas cuando la existencia actual sea igual o inferior a dicho umbral.
- **Actor:** `Encargado de Almacén`, `Administrador / Gerente`.
- **Criterio de Aceptación:**
  - Apenas una venta o ajuste reduzca el stock por debajo del mínimo configurado, el producto aparece destacado en el panel de alertas de reposición.
  - El listado de alertas muestra stock actual, stock mínimo, cantidad sugerida a comprar y proveedor habitual.

#### RF-08: Registrar Mermas, Roturas y Ajustes de Inventario
- **Descripción:** El sistema debe permitir registrar salidas o ajustes de inventario fuera de venta (botellas rotas, productos vencidos, degustaciones o diferencias de conteo físico), exigiendo un motivo obligatorio y trazabilidad del responsable.
- **Actor:** `Encargado de Almacén`, `Administrador / Gerente`.
- **Criterio de Aceptación:**
  - No se puede guardar un ajuste o merma sin seleccionar una causa válida y escribir una observación justificativa.
  - Todo ajuste queda registrado en la bitácora de movimientos con fecha, hora, usuario, cantidad anterior y cantidad nueva.
  - Los ajustes superiores a un monto o cantidad configurable requieren aprobación del `Administrador / Gerente`.

---

### Módulo 3: Compras y Proveedores

#### RF-09: Gestionar Proveedores
- **Descripción:** El sistema debe permitir registrar, editar, consultar y desactivar proveedores y distribuidoras de licores, almacenando RIF/identificación fiscal, razón social, persona de contacto, teléfono, correo electrónico, dirección y productos suministrados.
- **Actor:** `Administrador / Gerente`, `Encargado de Almacén`.
- **Criterio de Aceptación:**
  - El sistema valida que el RIF/identificación fiscal sea único y tenga formato válido.
  - Se puede consultar el historial de órdenes de compra asociadas a cada proveedor desde su ficha.

#### RF-10: Registrar Órdenes y Recepción de Compras
- **Descripción:** El sistema debe permitir crear órdenes de compra dirigidas a un proveedor y posteriormente registrar la recepción total o parcial de la mercancía, verificando cantidades, costos unitarios y lotes recibidos.
- **Actor:** `Administrador / Gerente` (emite/aprueba), `Encargado de Almacén` (registra recepción).
- **Criterio de Aceptación:**
  - Una orden de compra pasa por los estados `Borrador`, `Emitida`, `Recibida Parcial`, `Recibida Total` o `Anulada`.
  - Al confirmar la recepción de mercancía, el sistema actualiza automáticamente el stock disponible, registra los lotes/vencimientos y actualiza el costo de compra del producto.
  - El sistema permite registrar discrepancias entre lo pedido y lo recibido sin bloquear el ingreso de lo que sí llegó.

---

### Módulo 4: Punto de Venta (POS) y Caja

#### RF-11: Gestionar Apertura y Cierre de Caja
- **Descripción:** El sistema debe exigir la apertura formal de caja con monto inicial (fondo de caja) antes de realizar ventas y permitir el cierre de caja al finalizar el turno, comparando el efectivo/pagos esperados contra el conteo físico (arqueo).
- **Actor:** `Cajero`, `Administrador / Gerente` (supervisión).
- **Criterio de Aceptación:**
  - El módulo de ventas permanece bloqueado si el `Cajero` no tiene una sesión de caja abierta.
  - Al cerrar caja, el sistema calcula automáticamente el total esperado por método de pago (efectivo, punto de venta, pago móvil/transferencia, divisas) y muestra si existe sobrante o faltante.
  - Una vez cerrada la caja, no se pueden registrar ni modificar ventas asociadas a ese turno.

#### RF-12: Registrar Ventas y Emitir Comprobante/Factura
- **Descripción:** El sistema debe permitir registrar ventas en mostrador seleccionando productos (por búsqueda o escaneo de código de barras), aplicando precios/combos vigentes, registrando uno o varios métodos de pago, verificando la mayoría de edad del comprador y emitiendo el comprobante o factura de venta.
- **Actor:** `Cajero`, `Vendedor / Despachador` (preparación de pedido/preventa).
- **Criterio de Aceptación:**
  - El sistema impide vender una cantidad mayor al stock disponible del producto.
  - Cuando el carrito contiene bebidas alcohólicas, el sistema exige marcar la confirmación de verificación de mayoría de edad (+18 años) antes de finalizar el cobro.
  - Al confirmar el pago, el sistema descuenta el stock en tiempo real, registra la venta en el turno de caja activo y genera un comprobante numerado listo para imprimir o visualizar.

#### RF-13: Gestionar Devoluciones y Anulaciones de Venta
- **Descripción:** El sistema debe permitir anular una venta o registrar la devolución total o parcial de productos (por error de facturación o producto defectuoso), reintegrando el stock cuando corresponda y dejando rastro del motivo y autorización.
- **Actor:** `Cajero` (solicita), `Administrador / Gerente` (autoriza).
- **Criterio de Aceptación:**
  - Toda anulación o devolución requiere confirmación de credenciales del `Administrador / Gerente` y un motivo obligatorio.
  - El sistema indica si el producto devuelto reingresa al stock vendible o se envía al registro de mermas (si está dañado/abierto).
  - El monto devuelto se refleja como egreso o ajuste en el arqueo de caja del turno correspondiente.

---

### Módulo 5: Reportes Gerenciales

#### RF-14: Generar Reportes de Ventas y Arqueo de Caja
- **Descripción:** El sistema debe generar reportes detallados y resumidos de ventas por rango de fechas, turno de caja, cajero, producto, categoría y método de pago, así como el historial de cierres y diferencias de caja.
- **Actor:** `Administrador / Gerente`.
- **Criterio de Aceptación:**
  - Los reportes permiten filtrar por fecha inicio/fin, cajero y categoría de producto, mostrando totales exactos que coinciden con las ventas registradas.
  - Cada reporte puede visualizarse en pantalla y exportarse a formato **PDF** y **Excel/CSV**.

#### RF-15: Generar Reportes de Inventario, Rotación y Compras
- **Descripción:** El sistema debe generar reportes del inventario actual valorizado (costo vs. precio de venta), productos más y menos vendidos (rotación), mermas acumuladas, productos próximos a vencer y compras realizadas por proveedor.
- **Actor:** `Administrador / Gerente`, `Encargado de Almacén` (solo reportes de inventario/rotación).
- **Criterio de Aceptación:**
  - El reporte de inventario valorizado calcula correctamente `stock actual × costo unitario` y `stock actual × precio de venta`.
  - El reporte de compras permite comparar gastos por proveedor en un período determinado y exportarse a **PDF** y **Excel/CSV**.

---

### Tabla Resumen para el Integrante 3 (Trazabilidad Módulo → RF → Actores)

| Código | Nombre del Requisito | Módulo | Actores Involucrados |
| :--- | :--- | :--- | :--- |
| `RF-01` | Iniciar Sesión | Autenticación/Usuarios | Todos los roles |
| `RF-02` | Gestionar Usuarios y Roles | Autenticación/Usuarios | `Administrador / Gerente` |
| `RF-03` | Cerrar Sesión y Restablecer Contraseña | Autenticación/Usuarios | Todos los roles |
| `RF-04` | Gestionar Catálogo de Productos, Categorías y Marcas | Inventario/Productos | `Administrador / Gerente`, `Encargado de Almacén` |
| `RF-05` | Controlar Stock, Lotes y Fechas de Vencimiento | Inventario/Productos | `Encargado de Almacén`, `Vendedor / Despachador` |
| `RF-06` | Controlar Envases Retornables y Cajas | Inventario/Productos | `Encargado de Almacén`, `Cajero`, `Vendedor / Despachador` |
| `RF-07` | Generar Alertas de Stock Mínimo | Inventario/Productos | `Encargado de Almacén`, `Administrador / Gerente` |
| `RF-08` | Registrar Mermas, Roturas y Ajustes de Inventario | Inventario/Productos | `Encargado de Almacén`, `Administrador / Gerente` |
| `RF-09` | Gestionar Proveedores | Compras/Proveedores | `Administrador / Gerente`, `Encargado de Almacén` |
| `RF-10` | Registrar Órdenes y Recepción de Compras | Compras/Proveedores | `Administrador / Gerente`, `Encargado de Almacén` |
| `RF-11` | Gestionar Apertura y Cierre de Caja | POS/Caja | `Cajero`, `Administrador / Gerente` |
| `RF-12` | Registrar Ventas y Emitir Comprobante/Factura | POS/Caja | `Cajero`, `Vendedor / Despachador` |
| `RF-13` | Gestionar Devoluciones y Anulaciones de Venta | POS/Caja | `Cajero`, `Administrador / Gerente` |
| `RF-14` | Generar Reportes de Ventas y Arqueo de Caja | Reportes Gerenciales | `Administrador / Gerente` |
| `RF-15` | Generar Reportes de Inventario, Rotación y Compras | Reportes Gerenciales | `Administrador / Gerente`, `Encargado de Almacén` |

---

## 4. Requisitos No Funcionales (RNF)

| Código | Categoría | Descripción del Requisito | Métrica / Criterio de Verificación |
| :--- | :--- | :--- | :--- |
| **RNF-01** | **Seguridad (Acceso y Cifrado)** | Las contraseñas deben almacenarse cifradas (hash seguro como bcrypt/Argon2) y el acceso a rutas y acciones debe restringirse estrictamente según el rol asignado (RBAC). Toda comunicación cliente-servidor debe viajar sobre HTTPS. | 0 contraseñas en texto plano en la base de datos; un usuario sin permiso recibe error HTTP `403 Forbidden` al intentar acceder a rutas restringidas. |
| **RNF-02** | **Seguridad (Auditoría)** | Todas las operaciones críticas (anulaciones de venta, ajustes de inventario, cierres de caja y cambios de precio) deben quedar registradas en una bitácora inmutable con usuario, fecha, hora y detalle. | 100 % de las operaciones críticas registran log de auditoría consultable únicamente por el `Administrador / Gerente`. |
| **RNF-03** | **Rendimiento** | El módulo de Punto de Venta (POS) y las búsquedas de productos deben responder con rapidez para evitar filas en horas pico (fines de semana y feriados). | Tiempo de respuesta ≤ 2 segundos en búsqueda/escaneo de productos y ≤ 3 segundos en confirmación de venta con al menos 10 usuarios concurrentes. |
| **RNF-04** | **Usabilidad** | La interfaz debe ser clara, en español, con diseño ergonómico orientado a mostrador (atajos de teclado y soporte para lector de código de barras) y mensajes de error comprensibles. | Un nuevo `Cajero` debe poder completar una venta estándar en menos de 2 minutos tras una capacitación máxima de 30 minutos. |
| **RNF-05** | **Disponibilidad y Respaldos** | El sistema debe garantizar alta disponibilidad durante el horario comercial de la licorería y realizar respaldos automáticos diarios de la base de datos. | Disponibilidad ≥ 99 % en horario operativo; respaldo automático cada 24 horas con capacidad de restauración verificada en menos de 1 hora. |
| **RNF-06** | **Portabilidad / Web** | La aplicación debe ser responsive y funcionar correctamente en navegadores web modernos (Google Chrome, Microsoft Edge, Mozilla Firefox) sin requerir instalación de software adicional en el equipo cliente. | Visualización y operación sin errores de maquetación en pantallas de escritorio (1366×768 o superior) y tabletas (almacén). |
| **RNF-07** | **Restricción Legal (Mayoría de Edad)** | En cumplimiento de la normativa legal venezolana sobre expendio de bebidas alcohólicas, el sistema debe incorporar un control obligatorio de verificación de mayoría de edad (+18 años) en toda venta de licores. | El sistema bloquea la emisión del comprobante si el carrito incluye bebidas alcohólicas y no se confirma la verificación de mayoría de edad. |
| **RNF-08** | **Restricción de Negocio (Integridad Financiera)** | Todos los cálculos monetarios (subtotales, impuestos/IVA, tasas de cambio referenciales y vueltos) deben manejar precisión decimal exacta para evitar errores de redondeo en caja. | Precisión mínima de 2 decimales en moneda local/divisa con validación automática de cuadre (`subtotal + impuesto = total`). |

---

## 5. Historias de Usuario (H.U.)

### 5.1 Relación con la llave `H.U.` de la pizarra
En la pizarra de clase aparece la anotación **`H.U.`** junto a los requisitos. Mientras que los **Requisitos Funcionales (RF)** describen *qué debe hacer el sistema* desde un punto de vista técnico y formal (entrada principal para los Casos de Uso de RUP), las **Historias de Usuario (H.U.)** expresan esos mismos requisitos desde la **perspectiva de valor para cada actor** usando el formato estándar:

> **Como** `[Actor]`, **quiero** `[acción o funcionalidad]`, **para** `[beneficio de negocio]`.

Cada H.U. incluye sus **Criterios de Aceptación** en formato `Dado / Cuando / Entonces` y se mapea directamente con su `RF` correspondiente para mantener 100 % de trazabilidad.

### 5.2 Catálogo de Historias de Usuario

#### HU-01 — Acceso seguro por rol (`RF-01`, `RF-03`)
- **Historia:** **Como** usuario del sistema (`Administrador / Gerente`, `Cajero`, `Encargado de Almacén` o `Vendedor / Despachador`), **quiero** iniciar y cerrar sesión con mis credenciales personales, **para** acceder de forma segura únicamente a las funciones de mi puesto.
- **Criterios de Aceptación:**
  - **Dado** que tengo una cuenta activa, **cuando** ingreso mi usuario y contraseña correctos, **entonces** el sistema me muestra el menú correspondiente a mi rol.
  - **Dado** que fallé mi contraseña 5 veces seguidas, **cuando** intento iniciar sesión nuevamente, **entonces** el sistema bloquea el acceso temporalmente y muestra un aviso de seguridad.

#### HU-02 — Administración de cuentas del personal (`RF-02`)
- **Historia:** **Como** `Administrador / Gerente`, **quiero** crear, editar y desactivar usuarios asignándoles su rol específico, **para** mantener el control de quién opera el sistema cuando ingresa o sale personal.
- **Criterios de Aceptación:**
  - **Dado** que estoy en el módulo de usuarios, **cuando** desactivo la cuenta de un empleado que dejó la licorería, **entonces** no podrá volver a iniciar sesión pero su historial de operaciones permanecerá intacto.

#### HU-03 — Mantenimiento del catálogo de bebidas (`RF-04`)
- **Historia:** **Como** `Encargado de Almacén`, **quiero** registrar y actualizar productos con su categoría, marca, presentación, código de barras y precios, **para** mantener el catálogo ordenado y listo para la venta en mostrador.
- **Criterios de Aceptación:**
  - **Dado** que registro un producto nuevo con un código de barras ya existente, **cuando** intento guardarlo, **entonces** el sistema rechaza el duplicado e indica el producto conflictivo.

#### HU-04 — Control de lotes y fechas de vencimiento (`RF-05`)
- **Historia:** **Como** `Encargado de Almacén`, **quiero** controlar las existencias por lote y fecha de vencimiento, **para** despachar primero la mercancía más próxima a vencer y evitar pérdidas por caducidad.
- **Criterios de Aceptación:**
  - **Dado** que existen cervezas o refrescos con vencimiento menor a 30 días, **cuando** consulto el panel de inventario, **entonces** el sistema resalta esos lotes con una alerta visible.

#### HU-05 — Gestión de envases retornables (`RF-06`)
- **Historia:** **Como** `Cajero`, **quiero** registrar si el cliente entrega o no los envases vacíos al comprar cajas retornables, **para** cobrar correctamente el depósito cuando aplique y mantener cuadrado el stock de envases.
- **Criterios de Aceptación:**
  - **Dado** que facturo una caja de cerveza retornable sin entrega de envase vacío, **cuando** marco la opción de depósito, **entonces** el sistema suma el monto del envase al total y descuenta la caja retornable del depósito.

#### HU-06 — Alertas de reposición de stock (`RF-07`)
- **Historia:** **Como** `Encargado de Almacén`, **quiero** recibir alertas automáticas cuando un producto llegue a su stock mínimo, **para** solicitar reposición a tiempo y evitar quiebres de inventario en días de alta demanda.
- **Criterios de Aceptación:**
  - **Dado** que un licor tiene stock mínimo de 12 unidades y quedan 11 tras una venta, **cuando** accedo al panel principal, **entonces** el producto aparece en la lista de alertas de reposición con su proveedor habitual.

#### HU-07 — Registro de mermas y roturas (`RF-08`)
- **Historia:** **Como** `Encargado de Almacén`, **quiero** registrar botellas rotas o mercancía vencida con su motivo, **para** mantener el inventario físico cuadrado con el sistema y justificar pérdidas ante la gerencia.
- **Criterios de Aceptación:**
  - **Dado** que se rompe una botella en depósito, **cuando** registro la merma indicando el motivo, **entonces** el sistema descuenta la unidad del stock y guarda el registro en la bitácora con mi usuario y fecha.

#### HU-08 — Registro de proveedores y recepción de compras (`RF-09`, `RF-10`)
- **Historia:** **Como** `Encargado de Almacén`, **quiero** registrar la recepción de mercancía contra una orden de compra de un proveedor, **para** actualizar automáticamente el inventario y validar que llegó lo solicitado.
- **Criterios de Aceptación:**
  - **Dado** que existe una orden de compra en estado `Emitida`, **cuando** confirmo las cantidades y lotes recibidos, **entonces** el stock se incrementa automáticamente y la orden pasa a `Recibida Total` o `Recibida Parcial`.

#### HU-09 — Apertura y cierre de turno de caja (`RF-11`)
- **Historia:** **Como** `Cajero`, **quiero** abrir mi caja con el fondo inicial y realizar el cierre al final del turno, **para** cuadrar el efectivo y los pagos electrónicos recibidos durante mi jornada.
- **Criterios de Aceptación:**
  - **Dado** que no he abierto caja, **cuando** intento registrar una venta, **entonces** el sistema me impide cobrar hasta registrar el monto de apertura.
  - **Dado** que finalizo mi turno, **cuando** ingreso el conteo físico por método de pago, **entonces** el sistema calcula automáticamente si existe sobrante o faltante.

#### HU-10 — Venta rápida en mostrador con verificación legal (`RF-12`)
- **Historia:** **Como** `Cajero`, **quiero** escanear productos, confirmar la mayoría de edad del cliente, registrar el método de pago y emitir el comprobante, **para** atender rápido al público cumpliendo la ley y actualizando el stock al instante.
- **Criterios de Aceptación:**
  - **Dado** que el pedido contiene bebidas alcohólicas, **cuando** intento finalizar la venta sin marcar la verificación de mayoría de edad (+18), **entonces** el sistema bloquea el cobro y solicita confirmar dicho requisito.
  - **Dado** que la venta se completa con éxito, **cuando** se emite el comprobante, **entonces** el stock de cada producto vendido se descuenta automáticamente.

#### HU-11 — Consulta de stock y preparación de pedido (`RF-05`, `RF-12`)
- **Historia:** **Como** `Vendedor / Despachador`, **quiero** consultar rápidamente la disponibilidad y precio de las bebidas en mostrador, **para** orientar al cliente y preparar su pedido antes de que pase por caja.
- **Criterios de Aceptación:**
  - **Dado** que un cliente pregunta por una marca específica, **cuando** busco el producto en mi interfaz, **entonces** visualizo el precio y la cantidad disponible en menos de 2 segundos sin poder alterar el inventario.

#### HU-12 — Autorización de devoluciones y anulaciones (`RF-13`)
- **Historia:** **Como** `Administrador / Gerente`, **quiero** aprobar mediante mis credenciales cualquier anulación o devolución solicitada en caja, **para** evitar fraudes y controlar si el producto regresa al inventario o a merma.
- **Criterios de Aceptación:**
  - **Dado** que un `Cajero` solicita anular una factura, **cuando** ingreso mi autorización y motivo, **entonces** la venta queda anulada, se ajusta el arqueo de caja y se registra el evento en auditoría.

#### HU-13 — Reportes gerenciales de ventas e inventario (`RF-14`, `RF-15`)
- **Historia:** **Como** `Administrador / Gerente`, **quiero** generar y exportar reportes de ventas, arqueos de caja, inventario valorizado y compras por período, **para** evaluar la rentabilidad del negocio y tomar decisiones informadas.
- **Criterios de Aceptación:**
  - **Dado** que selecciono un rango de fechas en el módulo de reportes, **cuando** genero el informe de ventas o inventario, **entonces** el sistema muestra totales consistentes con la base de datos y permite descargarlos en PDF y Excel.

---

## 6. Checklist de Entrega para el Integrante 2

Antes de marcar tu parte como finalizada y pasarla al Integrante 3 e Integrante 4, verifica cada punto:

- [ ] **Alineación con Integrante 1:** El nombre de la licorería (*Licorería "El Barril Dorado" C.A.*) y los 4 actores estándar (`Administrador / Gerente`, `Cajero`, `Encargado de Almacén`, `Vendedor / Despachador`) coinciden letra por letra con la sección de contexto organizacional.
- [ ] **Sistema Propuesto completo:** Incluye descripción general, alcance explícito (qué entra y qué queda fuera en la Fase de Inicio) y resumen de los 5 módulos.
- [ ] **Formato de pizarra en RF:** El catálogo inicia obligatoriamente con `RF-01: Iniciar Sesión` y **todos** los requisitos (`RF-01` a `RF-15`) contienen **Descripción**, **Actor** y **Criterio de Aceptación** verificable.
- [ ] **Cobertura de los 5 módulos:** Están cubiertos Autenticación/Usuarios, Inventario/Productos (incluyendo lotes, envases retornables, stock mínimo y mermas), Compras/Proveedores, POS/Caja y Reportes Gerenciales.
- [ ] **RNF medibles:** Los 8 Requisitos No Funcionales incluyen categorías clave (Seguridad, Rendimiento, Usabilidad, Disponibilidad/Respaldos, Portabilidad/Web y Restricciones Legales/Negocio) con métricas claras.
- [ ] **Historias de Usuario trazables:** Las H.U. usan el formato `Como / quiero / para`, tienen criterios `Dado / Cuando / Entonces` y referencian explícitamente sus `RF-XX`.
- [ ] **Traspaso a tiempo al Integrante 3:** Se entregó la tabla de Actores + Lista de `RF-01` a `RF-15` a más tardar el **Día 2** para que construya los Diagramas y Especificaciones de Casos de Uso sin retrasos.
- [ ] **Revisión final con Integrante 4:** El documento está en español correcto, sin contradicciones y listo para integrarse en el informe final de la Fase de Inicio RUP.
