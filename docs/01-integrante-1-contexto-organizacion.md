# Guía del Integrante 1: Contexto de la Organización y Negocio (Fase de Inicio - RUP)

> **Proyecto:** Sistema de Gestión Integral para Licorería **"El Barril Dorado" C.A.** *(nombre ficticio editable)*  
> **Metodología:** Proceso Unificado de Rational (RUP) — **Fase de Inicio**  
> **Entregable del equipo:** Informe Avance-01 (plazo total: 5 días — entrega este jueves)  
> **Rol en el equipo:** Integrante 1 — Levantamiento de Información de la Organización, Roles, Sedes y Procesos de Negocio

---

## 1. Objetivo, Alcance y Coordinación con el Equipo

### 1.1 Objetivo del Integrante 1
Construir la base contextual del negocio (**Bloque "Cliente / Contexto Organizacional"** de la pizarra de Fase de Inicio). Tu trabajo explica **quién es la empresa, cómo está organizada, qué hace cada persona hoy y qué problemas operativos enfrenta**, de modo que toda la solución informática propuesta por el equipo tenga justificación real y trazabilidad.

### 1.2 Qué parte de la pizarra cubres
- **Información de la Organización:** Reseña institucional, Misión y Visión.
- **Estructura Organizativa:** Organigrama de departamentos y cargos.
- **Personal / Departamentos / Roles:** Relación de cargos, dotación estimada y mapeo a los actores del sistema.
- **Funciones (Dinámica Post-it):** Levantamiento estructurado de las tareas diarias actuales por cargo.
- **Sedes (Ubicación):** Sede principal, horarios y distribución operativa de áreas.
- **Actividades Comerciales (Negocio) y Problemática Actual:** Descripción de cómo opera hoy la licorería y los dolores críticos que justifican el sistema.

### 1.3 Plazo sugerido (Días 1 a 3)
| Día | Meta recomendada |
| :--- | :--- |
| **Día 1** | Definir/ajustar datos generales de la licorería (nombre, reseña, Misión, Visión, sede) y validar el organigrama con el equipo. |
| **Día 2** | Completar la tabla de Personal/Roles y redactar las funciones actuales mediante la dinámica de Post-it. |
| **Día 3 (mañana)** | Finalizar la descripción de Actividades Comerciales y Problemática Actual, revisar el checklist y entregar insumos al resto del equipo. |

### 1.4 Cómo entregas tus insumos a los demás integrantes
Tu sección alimenta directamente el trabajo del resto del grupo. Para evitar retrabajos, **respeta exactamente** los nombres estándar de los **4 roles/actores** y los **5 módulos del sistema**:

- **Roles/Actores estándar:**
  1. `Administrador / Gerente`
  2. `Cajero`
  3. `Encargado de Almacén`
  4. `Vendedor / Despachador`
- **Módulos del sistema propuesto:**
  1. Autenticación/Usuarios
  2. Inventario/Productos
  3. Compras/Proveedores
  4. Punto de Venta (POS)/Caja
  5. Reportes Gerenciales

**Handoff (entrega de insumos):**
- **Al Integrante 2 (Visión, Alcance y Requisitos):** Entrega la **Problemática Actual** y las **Actividades Comerciales** para que derive los objetivos del sistema, el documento de visión y los requisitos funcionales/no funcionales vinculados a cada módulo.
- **Al Integrante 3 (Modelado de Negocio / Casos de Uso):** Entrega la tabla de **Personal/Roles** y las **Funciones (Post-it)** para que los 4 roles se conviertan directamente en los **Actores** de los diagramas de Casos de Uso y sus funciones actuales sirvan de base para los flujos.
- **Al Integrante 4 (Integración, Arquitectura Inicial y Formato del Informe Avance-01):** Entrega tu sección redactada y revisada (en texto limpio y con el diagrama del organigrama listo) para ensamblar el documento final el Día 4 y realizar la revisión general antes del jueves.

---

## 2. Guía Paso a Paso y Plantilla Editable para el Informe Avance-01

> **Instrucciones de uso:** Los textos dentro de cada subsección constituyen un **borrador completo y listo para usar**. Los datos entre corchetes `[...]` pueden adaptarse libremente si el equipo decide personalizar la ubicación, horarios o cifras.

---

### Paso 1: Información de la Organización (Reseña, Misión y Visión)

**Cómo hacerlo:**
1. Redacta un párrafo breve de presentación (actividad económica, tipo de clientes, antigüedad ficticia y forma jurídica).
2. Formula la **Misión** respondiendo: *¿qué vendemos, a quién, cómo lo hacemos y qué valor entregamos?*
3. Formula la **Visión** respondiendo: *¿dónde quiere estar la licorería en 3 a 5 años?*

#### Borrador editable:

**Reseña de la Organización**  
**Licorería "El Barril Dorado" C.A.** *(RIF referencial: J-00000000-0)* es una empresa comercial dedicada a la distribución y venta al detal y al mayor de bebidas alcohólicas nacionales e importadas (cervezas, rones, whiskies, vinos, licores artesanales), bebidas no alcohólicas (refrescos, agua mineral, hielo) y artículos complementarios para eventos y consumo doméstico. Constituida hace `[5 años]` en `[Ciudad / Municipio, Estado]`, la organización atiende tanto a consumidores finales como a pequeños comercios, tascas y organizadores de eventos de la localidad, destacándose por la variedad de su catálogo, la conservación en frío de sus productos y la atención directa en mostrador.

**Misión**  
Ofrecer a nuestros clientes una amplia variedad de bebidas nacionales e importadas de calidad garantizada, a precios competitivos y con una atención ágil, cordial y responsable, cumpliendo estrictamente con la normativa legal vigente sobre expendio de licores y fomentando el consumo responsable en nuestra comunidad.

**Visión**  
Consolidarnos en los próximos cinco años como la licorería de referencia en `[la región / ciudad]`, reconocidos por la eficiencia de nuestro servicio, la precisión en el control de inventario y la modernización tecnológica de nuestros procesos comerciales y administrativos, logrando un crecimiento sostenible y la fidelización de nuestros clientes al detal y al mayor.

---

### Paso 2: Estructura Organizativa (Organigrama)

**Cómo hacerlo:**
1. Agrupa los cargos en departamentos funcionales claros que correspondan con las áreas físicas y operativas del negocio.
2. Verifica que los 4 roles estándar aparezcan explícitamente en el organigrama.
3. Incluye el diagrama en el informe (puedes renderizar el bloque Mermaid o exportarlo como imagen para Word/Google Docs).

#### Borrador editable (Mermaid):

```mermaid
flowchart TD
    GER["Gerencia General\n(Administrador / Gerente)"]
    ADM["Departamento de Administración y Finanzas"]
    COM["Departamento de Ventas y Atención al Cliente"]
    LOG["Departamento de Almacén e Inventario"]

    CAJ["Área de Caja y Facturación\n(Cajero)"]
    VEN["Área de Piso de Venta y Despacho\n(Vendedor / Despachador)"]
    ALM["Área de Depósito y Recepción\n(Encargado de Almacén)"]

    GER --> ADM
    GER --> COM
    GER --> LOG

    ADM --> CAJ
    COM --> VEN
    LOG --> ALM
```

#### Versión alternativa en texto estructurado (útil si el informe se arma rápido en procesador de texto):

```text
Licorería "El Barril Dorado" C.A.
└── Gerencia General [Administrador / Gerente]
    ├── Departamento de Administración y Finanzas
    │   └── Área de Caja y Facturación [Cajero]
    ├── Departamento de Ventas y Atención al Cliente
    │   └── Área de Piso de Venta y Despacho [Vendedor / Despachador]
    └── Departamento de Almacén e Inventario
        └── Área de Depósito y Recepción [Encargado de Almacén]
```

---

### Paso 3: Personal, Departamentos y Roles

**Cómo hacerlo:**
1. Lista cada departamento del organigrama, el cargo exacto, la cantidad estimada de trabajadores por turno/plantilla y su correspondencia con el **Rol en el Sistema**.
2. Agrega una columna de los **módulos del sistema** con los que interactuará cada rol para facilitar la trazabilidad hacia el Integrante 2 y el Integrante 3.

#### Borrador editable:

| Departamento | Cargo en la Organización | Cantidad Estimada | Rol en el Sistema (Actor) | Módulos del Sistema con los que Interactúa |
| :--- | :--- | :---: | :--- | :--- |
| Gerencia General | Gerente / Propietario | 1 | `Administrador / Gerente` | Autenticación/Usuarios, Inventario/Productos, Compras/Proveedores, Punto de Venta (POS)/Caja, Reportes Gerenciales |
| Administración y Finanzas | Cajero de Turno | 2 *(1 por turno)* | `Cajero` | Autenticación/Usuarios, Punto de Venta (POS)/Caja |
| Almacén e Inventario | Jefe / Auxiliar de Depósito | 2 | `Encargado de Almacén` | Autenticación/Usuarios, Inventario/Productos, Compras/Proveedores |
| Ventas y Atención al Cliente | Vendedor de Mostrador y Despachador | 3 | `Vendedor / Despachador` | Autenticación/Usuarios, Inventario/Productos *(consulta)*, Punto de Venta (POS)/Caja *(pre-orden/despacho)* |
| **Total estimado** | **4 cargos operativos** | **8 personas** | **4 actores estándar** | **5 módulos del sistema** |

---

### Paso 4: Funciones por Cargo (Dinámica Post-it)

**Cómo hacerlo (explicación breve de la dinámica Post-it):**
La dinámica Post-it es una técnica ágil de levantamiento de requisitos en la Fase de Inicio de RUP. Para aplicarla en equipo (presencialmente con notas adhesivas o en pizarra virtual como Miro/Jamboard/FigJam):
1. **Asigna un color por rol** (ejemplo: Amarillo = `Administrador / Gerente`, Azul = `Cajero`, Verde = `Encargado de Almacén`, Naranja = `Vendedor / Despachador`).
2. **Escribe una sola función por tarjeta**, usando la estructura **Verbo en infinitivo + Objeto + Frecuencia/Contexto** (ejemplo: *"Registrar facturas de compra de proveedores al recibir mercancía"*).
3. **Agrupa las tarjetas** por cargo y ordénalas cronológicamente (apertura, operación diaria, cierre).
4. **Identifica dolores:** coloca una marca roja (o punto rojo) en las tarjetas que hoy se hacen a mano, toman demasiado tiempo o generan errores frecuentes; esas serán la base directa de la sección de Problemática Actual.

#### Borrador editable — Listado de Funciones Actuales por Rol (Resultado de la Dinámica Post-it):

##### 1. `Administrador / Gerente` *(Post-it Amarillo)*
- Definir precios de venta al detal y al mayor, márgenes de ganancia y promociones temporales.
- Negociar condiciones comerciales con distribuidores y autorizar órdenes de compra de mercancía.
- Revisar y aprobar los cierres de caja diarios (efectivo, punto de venta, transferencias y pago móvil).
- Autorizar devoluciones, anulaciones de ventas, descuentos especiales y ajustes de inventario por merma o rotura.
- Supervisar el cumplimiento de turnos del personal y gestionar permisos/accesos administrativos.
- Consolidar manualmente reportes semanales y mensuales de ventas, compras, utilidades y productos más vendidos.

##### 2. `Cajero` *(Post-it Azul)*
- Realizar la apertura de caja verificando el fondo inicial de efectivo en moneda local y divisas.
- Registrar los productos solicitados por el cliente o remitidos desde mostrador, calcular el total y emitir el comprobante o factura.
- Procesar cobros en múltiples métodos de pago (efectivo, tarjeta de débito/crédito, pago móvil, transferencia) y entregar el vuelto correspondiente.
- Registrar el cobro o devolución de depósitos por envases retornables (cajas y botellas vacías).
- Emitir el comprobante de despacho para que el cliente retire su mercancía en el área correspondiente.
- Ejecutar el arqueo y cierre de caja al final del turno, cuadrando ingresos contra comprobantes físicos y entregando el reporte al gerente.

##### 3. `Encargado de Almacén` *(Post-it Verde)*
- Recibir los camiones de proveedores y verificar físicamente cantidades, presentaciones, fechas de vencimiento y estado de las cajas contra la factura de compra.
- Registrar las entradas de mercancía en cuadernos o planillas de control y ubicar los lotes en el depósito (aplicando criterio PEPS: primero en entrar, primero en salir).
- Abastecer las cavas refrigeradas, estanterías de exhibición y zona de mostrador según la rotación diaria.
- Controlar el inventario de envases retornables (gaveras y botellas vacías) para su posterior intercambio con las cervecerías y distribuidores.
- Registrar mermas por botellas rotas, productos vencidos o averiados y reportar niveles de stock mínimo al gerente para reponer pedidos.
- Realizar conteos físicos periódicos de inventario para detectar faltantes o sobrantes.

##### 4. `Vendedor / Despachador` *(Post-it Naranja)*
- Recibir y atender a los clientes en el área de exhibición y mostrador, orientándolos sobre disponibilidad, precios y marcas.
- Verificar la mayoría de edad del comprador cuando existan dudas, cumpliendo la normativa de expendio de licores.
- Armar pedidos al detal (unidades, combos, hielo) y al mayor (cajas/gaveras), verificando la existencia física en cavas o depósito.
- Indicar los productos seleccionados al cajero para su facturación o recibir el comprobante pagado para proceder con la entrega.
- Despachar la mercancía empaquetada al cliente (o cargarla hasta su vehículo en ventas al mayor) y recibir los envases retornables que entregue el comprador.
- Mantener el orden, limpieza, reposición visual de estantes y correcta temperatura de las cavas de exhibición.

---

### Paso 5: Sedes (Ubicación e Infraestructura Operativa)

**Cómo hacerlo:**
Describe la sede principal (dirección referencial editable), el horario de operación y las áreas físicas que intervienen en el flujo del negocio.

#### Borrador editable:

- **Nombre de la Sede:** Sede Principal — Licorería "El Barril Dorado" C.A. *(sede única)*.
- **Ubicación referencial:** `[Av. Principal / Calle Comercio, Local N° 14, Sector Centro, Ciudad, Estado]`.
- **Teléfono / Contacto referencial:** `[02XX-0000000 / administracion@elbarrildorado.com]`.
- **Horario de Atención al Público:**
  - Lunes a Jueves: `10:00 a.m. a 8:00 p.m.`
  - Viernes y Sábado: `10:00 a.m. a 10:00 p.m.`
  - Domingos y Feriados: `11:00 a.m. a 6:00 p.m.` *(sujeto a ordenanzas municipales de expendio de licores)*.
- **Distribución Física y Zonas Operativas:**
  1. **Zona de Exhibición y Mostrador (Piso de Venta):** Estanterías abiertas para licores secos y vinos, barra de atención rápida y enfriadores/cavas de exhibición de bebidas frías.
  2. **Zona de Caja y Facturación:** Módulo cerrado/mostrador frontal equipado con caja registradora, punto de venta bancario y espacio para comprobantes.
  3. **Zona de Almacén / Depósito:** Área interna techada para resguardo de cajas al mayor, cuarto frío principal, zona de recepción de proveedores (carga/descarga) y espacio separado para apilamiento de **envases retornables** (gaveras y botellas vacías).
  4. **Oficina Administrativa:** Espacio reducido destinado a la gerencia para archivo de facturas de compra, revisión de cierres de caja y atención a proveedores.

---

### Paso 6: Actividades Comerciales (Negocio) y Problemática Actual

**Cómo hacerlo:**
1. Explica los **4 procesos clave actuales** de forma narrativa y secuencial (cómo ocurren hoy *sin* el sistema).
2. Cierra con una lista clara y contundente de la **Problemática Actual**, agrupada por impacto, conectando cada problema con el módulo del sistema que lo resolverá.

#### Borrador editable — Actividades Comerciales Actuales:

1. **Venta al Detal y al Mayor:**
   - En la **venta al detal**, el cliente solicita los productos al `Vendedor / Despachador`, quien verifica visualmente la existencia en estanterías o cavas, reúne los artículos y dirige al cliente (o traslada el pedido) hacia el `Cajero`. El cajero consulta el precio en una lista impresa o de memoria, calcula el total, cobra según el método de pago y entrega un comprobante manual o ticket simple.
   - En la **venta al mayor** (cajas para eventos o comercios), el vendedor consulta en depósito la disponibilidad con el `Encargado de Almacén`, el `Administrador / Gerente` confirma el precio por volumen o descuento aplicable, el cajero registra el pago y finalmente se despacha la mercancía desde la zona de almacén.

2. **Recepción de Pedidos de Proveedores:**
   - Cuando el personal percibe visualmente que un producto se está agotando, avisa al `Administrador / Gerente`, quien contacta telefónicamente o por mensajería a los distribuidores. Al llegar el despacho, el `Encargado de Almacén` coteja las cajas físicamente contra la factura en papel, anota el ingreso en un cuaderno o hoja de cálculo aislada y entrega la factura a gerencia para su archivo y pago posterior.

3. **Control Manual de Inventario y Envases Retornables:**
   - Las existencias no se descuentan en tiempo real con cada venta; se controlan mediante anotaciones manuales y conteos físicos esporádicos (semanales o quincenales).
   - El préstamo, depósito en garantía y devolución de **envases retornables** (gaveras y botellas de cerveza) se lleva en libretas por fecha o nombre del cliente, lo que dificulta cuadrar cuántas cajas vacías deben devolverse a las distribuidoras y cuántas adeudan los clientes.

4. **Cierre de Caja Diario:**
   - Al finalizar cada turno, el `Cajero` suma manualmente el efectivo recibido (separando bolívares y divisas), los lotes del punto de venta bancario y las capturas de pantalla de pagos móviles/transferencias, comparándolo contra las notas de venta emitidas. Posteriormente, el `Administrador / Gerente` valida los montos en una hoja de cálculo para estimar el ingreso diario.

#### Borrador editable — Problemática Actual (Justificación del Sistema):

Actualmente, la gestión manual y desarticulada de la licorería genera los siguientes problemas críticos:

1. **Desactualización e inconsistencia del inventario (`Inventario/Productos`):** Al no descontar automáticamente cada venta ni centralizar las entradas de almacén, existen diferencias constantes entre el inventario físico y lo registrado en papel, provocando quiebres de stock en días de alta demanda (fines de semana) o sobrecompra de productos de baja rotación.
2. **Pérdidas y descontrol en envases retornables y mermas (`Inventario/Productos`):** El registro informal en libretas impide llevar un control exacto de gaveras/botellas retornables y de pérdidas por roturas o vencimiento, afectando directamente la rentabilidad del negocio.
3. **Lentitud y errores en la facturación y cobro (`Punto de Venta (POS)/Caja`):** Buscar precios en listas impresas, calcular manualmente descuentos al mayor y manejar múltiples métodos de pago genera colas en horas pico, errores de cálculo en vueltos y descuadres al momento del cierre de caja.
4. **Falta de trazabilidad en compras y cuentas con proveedores (`Compras/Proveedores`):** No existe un historial estructurado de costos de compra por proveedor, fechas de reposición ni alertas de stock mínimo, lo que dificulta negociar mejores precios y planificar pedidos a tiempo.
5. **Ausencia de información gerencial oportuna (`Reportes Gerenciales`):** El gerente tarda horas o días en consolidar datos en hojas de cálculo para conocer la utilidad real, los productos más rentables o el desempeño por turno, tomando decisiones comerciales por intuición y no con datos confiables.
6. **Falta de control de accesos y auditoría interna (`Autenticación/Usuarios`):** Al no existir usuarios diferenciados ni registros de quién autoriza un descuento, una anulación o un ajuste de stock, se dificulta determinar responsabilidades ante faltantes de dinero o mercancía.

---

## 3. Checklist de Entrega del Integrante 1 (Antes de Pasar al Integrante 4)

Antes de enviar tu sección al **Integrante 4** (y compartir tus insumos con los **Integrantes 2 y 3**), verifica cada uno de los siguientes puntos:

- [ ] **Nombre y datos base confirmados:** El equipo acordó si se mantiene **Licorería "El Barril Dorado" C.A.** y completó/editó los datos referenciales entre corchetes `[...]`.
- [ ] **Misión y Visión listas:** Ambas están redactadas en tono institucional, sin contradicciones con el alcance del sistema.
- [ ] **Organigrama verificado:** Incluye todos los departamentos y refleja claramente los 4 roles estándar.
- [ ] **Roles exactos (coincidencia 100%):** Se usan exactamente los nombres `Administrador / Gerente`, `Cajero`, `Encargado de Almacén` y `Vendedor / Despachador` en el organigrama, la tabla de personal y las funciones.
- [ ] **Dinámica Post-it documentada:** Se explica brevemente el método y cada uno de los 4 roles cuenta con su lista concreta de funciones actuales.
- [ ] **Sede descrita:** Incluye ubicación referencial, horarios de atención y zonas físicas (exhibición, caja, almacén/envases, oficina).
- [ ] **Actividades y Problemática completas:** Cubren venta al detal/mayor, recepción de proveedores, control manual de inventario/envases retornables y cierre de caja, y cada problema justifica los 5 módulos del sistema (`Autenticación/Usuarios`, `Inventario/Productos`, `Compras/Proveedores`, `Punto de Venta (POS)/Caja`, `Reportes Gerenciales`).
- [ ] **Insumos compartidos a tiempo (Día 3):**
  - [ ] Problemática y procesos enviados al **Integrante 2**.
  - [ ] Roles y funciones (Post-it) enviados al **Integrante 3**.
  - [ ] Sección completa y revisada (sin errores de ortografía ni datos sin reemplazar) entregada al **Integrante 4** para el armado del Informe Avance-01.
