# Plan Maestro de División de Entregables — Fase de Inicio (RUP)

> **Para:** Co-líder del equipo  
> **Proyecto:** Sistema de Gestión para Licorería (Metodología RUP — Fase de Inicio, UDO)  
> **Plazo:** 5 días (entrega del Informe Avance-01 y defensa este jueves)  
> **Objetivo de este documento:** Presentarte la propuesta de división de trabajo para los 4 integrantes del equipo, validar si requiere algún ajuste y asignar el nombre de cada compañero a su rol correspondiente durante la reunión de arranque (30 minutos).

---

## 1. Línea Base Ficticia Propuesta (Editable)

Para evitar bloqueos mientras redactamos los artefactos de la Fase de Inicio, partimos de un escenario empresarial ficticio coherente y completo. **Todos estos datos pueden modificarse antes de comenzar el Día 2** si el equipo prefiere otro nombre o alcance:

- **Nombre de la organización:** Licorería **"El Barril Dorado" C.A.**
- **Giro comercial:** Venta al detal y al mayor de bebidas alcohólicas, refrescos, hielo y pasapalos; gestión de compras a proveedores, control de stock en almacén y facturación en punto de venta.
- **Roles operativos estándar (4 actores principales):**
  1. **Administrador / Gerente:** Supervisa la operación general, gestiona usuarios y permisos, aprueba órdenes de compra y consulta reportes gerenciales.
  2. **Cajero:** Registra ventas, procesa pagos (efectivo, punto de venta, pago móvil/transferencia), emite comprobantes y realiza apertura/cierre de caja.
  3. **Encargado de Almacén:** Controla entradas y salidas de mercancía, registra recepciones de proveedores, verifica stock mínimo y gestiona mermas/ajustes.
  4. **Vendedor / Despachador:** Atiende al cliente en mostrador, verifica disponibilidad de productos, arma pedidos y apoya el despacho.
- **Módulos principales del sistema propuesto (5 módulos):**
  1. **Autenticación y Usuarios** (inicio de sesión, roles, permisos, auditoría básica).
  2. **Inventario y Productos** (catálogo, categorías, precios, stock mínimo, ajustes).
  3. **Compras y Proveedores** (directorio de proveedores, órdenes de compra, recepción de mercancía).
  4. **Punto de Venta y Caja** (registro de ventas, métodos de pago, facturación, cierre de caja).
  5. **Reportes y Consultas** (ventas diarias, productos más vendidos, alertas de bajo inventario, cuadre de caja).

---

## 2. Cobertura de Requerimientos de la Pizarra

Esta división garantiza que cada punto anotado en la pizarra de clase tenga un único responsable claro:

- **Lado izquierdo (Fase de Inicio — Cliente / Contexto):** Información de la Organización (Misión, Visión), Estructura Organizativa, Funciones (técnica Post-it), Personal / Departamentos / Roles, Sedes (Ubicación), Actividades Comerciales (Negocio) y Modelo de Dominio (UML).
- **Lado derecho (Actividades — RUP):** Informe Avance-01, Defensa (Exposición — Análisis del Sistema), Sistema Propuesto (Requisitos Funcionales y No Funcionales con formato `RF-01 Iniciar Sesión`, Descripción, Actor, Criterio de Aceptación, agrupados como Historias de Usuario H.U.) y Casos de Uso Principal (UML).

---

## 3. División de Trabajo por Integrante (4 Roles)

### Integrante 1: Contexto Organizacional y Negocio (Lado izquierdo de la pizarra)

- **Entregable:** Documento completo de caracterización de la organización y del negocio de la licorería.
- **Contenido exacto:**
  - Información de la Organización: reseña, Misión, Visión y objetivos del negocio.
  - Estructura Organizativa: organigrama formal de la licorería.
  - Funciones mediante la **técnica Post-it**: tarjetas visuales/estructuradas de actividades por puesto o área.
  - Personal, Departamentos y Roles: tabla detallada de cargos, responsabilidades y relación con los 4 roles del sistema.
  - Sedes y Ubicación: dirección ficticia, distribución física (área de ventas, caja, depósito/almacén) y horarios.
  - Actividades Comerciales (Negocio): descripción de los procesos clave (compra a proveedores, reposición, venta en mostrador, control de caja) y problemas actuales que justifican el sistema.
- **Por qué va solo:** No depende de otros entregables técnicos para arrancar; puede completarse desde el Día 1 y sirve como base de contexto para el resto del equipo (especialmente para el Modelo de Dominio y los actores de los requisitos).
- **Guía detallada:** [01-integrante-1-contexto-organizacion.md](01-integrante-1-contexto-organizacion.md)

---

### Integrante 2: Ingeniería de Requerimientos (Sistema Propuesto + H.U.)

- **Entregable:** Especificación del Sistema Propuesto con Requisitos Funcionales (RF), Requisitos No Funcionales (RNF) e Historias de Usuario (H.U.).
- **Contenido exacto:**
  - Descripción general del Sistema Propuesto y alcance de los 5 módulos principales.
  - Catálogo de **Requisitos Funcionales (RF)** siguiendo estrictamente el formato exigido en pizarra: Código y nombre (ejemplo: `RF-01 Iniciar Sesión`), Descripción, Actor y Criterio de Aceptación.
  - Agrupación y redacción en formato de **Historias de Usuario (H.U.)** ("Como [rol], quiero [funcionalidad], para [beneficio]") trazadas con sus RF y criterios de aceptación.
  - Catálogo de **Requisitos No Funcionales (RNF)**: seguridad, usabilidad, rendimiento, disponibilidad, respaldo y compatibilidad.
- **Dependencia:** Toma como insumos base los 4 roles y las actividades comerciales definidas por el **Integrante 1** (validados en la reunión del Día 1). A su vez, su lista final de RF/H.U. es el insumo directo para que el **Integrante 3** cierre el diagrama de Casos de Uso.
- **Guía detallada:** [02-integrante-2-requisitos-hu.md](02-integrante-2-requisitos-hu.md)

---

### Integrante 3: Modelado UML (Dominio + Casos de Uso)

- **Entregable:** Paquete de diagramas UML de la Fase de Inicio con sus fichas descriptivas y diccionarios de soporte.
- **Contenido exacto:**
  - **Modelo de Dominio (UML):** diagrama de clases conceptuales del negocio (Cliente, Producto, Categoría, Inventario, Proveedor, Compra, Venta, DetalleVenta, Caja, Usuario/Rol, Sede) con atributos clave, asociaciones y multiplicidades.
  - **Diagrama de Casos de Uso Principal (UML):** actores (los 4 roles estándar), frontera del sistema, casos de uso agrupados por los 5 módulos y relaciones (`<<include>>`, `<<extend>>`).
  - Breve explicación/narrativa de ambos diagramas para insertar directamente en el informe y en la presentación de defensa.
- **Dependencia:** Depende de las entidades del negocio definidas por el **Integrante 1** (para el Modelo de Dominio) y de la lista validada de Requisitos Funcionales / H.U. del **Integrante 2** (para garantizar trazabilidad 1 a 1 con el Diagrama de Casos de Uso Principal).
- **Guía detallada:** [03-integrante-3-modelado-uml.md](03-integrante-3-modelado-uml.md)

---

### Integrante 4: Líder de Integración, Informe Final y Defensa (Expo.)

- **Entregable:** **Informe Avance-01** consolidado (formato académico UDO listo para entregar) y **Presentación de Defensa** (Exposición — Análisis del Sistema) con guion y distribución de tiempos.
- **Contenido exacto:**
  - Estructura del Informe Avance-01: portada institucional UDO, índice, introducción, planteamiento/justificación, integración coherente de los aportes de los Integrantes 1, 2 y 3, conclusiones y control de calidad (coherencia de nombres, roles, códigos RF y diagramas).
  - Diseño de diapositivas para la Defensa (Expo. — Análisis del Sistema): láminas claras, visuales y sin sobrecarga de texto cubriendo Contexto, Requisitos/H.U. y UML.
  - Guion de exposición, reparto de minutos por integrante y banco de posibles preguntas del profesor durante la defensa.
- **Por qué es clave:** Evita el típico problema de "copiar y pegar" a última hora con terminología contradictoria. Desde el Día 1 prepara la plantilla del informe y la estructura de las láminas para ir integrando los avances apenas estén listos, asegurando una entrega limpia y una defensa sólida el jueves.
- **Guía detallada:** [04-integrante-4-informe-defensa.md](04-integrante-4-informe-defensa.md)

---

## 4. Tabla de Asignación de Participantes

> *Para completar entre el líder y el co-líder al aprobar este plan:*

| Integrante | Nombre del estudiante | Rol / Entregable | Estado |
| :--- | :--- | :--- | :--- |
| **Integrante 1** | `[Por asignar]` | Contexto Organizacional y Negocio (Lado izquierdo) | Pendiente |
| **Integrante 2** | `[Por asignar]` | Ingeniería de Requerimientos (Sistema Propuesto + RF/RNF + H.U.) | Pendiente |
| **Integrante 3** | `[Por asignar]` | Modelado UML (Modelo de Dominio + Casos de Uso Principal) | Pendiente |
| **Integrante 4** | `[Por asignar]` | Líder de Integración, Informe Avance-01 y Defensa (Expo.) | Pendiente |

---

## 5. Cronograma de 5 Días (Hasta el Jueves)

| Día | Foco principal | Actividades por integrante | Hito / Control de salida |
| :--- | :--- | :--- | :--- |
| **Día 1** *(Hoy)* | Arranque y alineación | Reunión de 30 min para aprobar línea base y asignar roles. **Int. 1** redacta borrador de contexto y roles. **Int. 2** define listado base de RF/H.U. **Int. 3** esboza entidades del Modelo de Dominio. **Int. 4** crea plantilla del Informe Avance-01 y estructura de diapositivas. | Línea base congelada (nombre, 4 roles, 5 módulos) y nombres asignados en la tabla. |
| **Día 2** | Producción pesada (Fase 1) | **Int. 1** finaliza Misión/Visión, organigrama, técnica Post-it, sedes y actividades comerciales. **Int. 2** completa todos los RF (con Descripción, Actor, Criterio de Aceptación), RNF y H.U. **Int. 3** construye versión 1 del Modelo de Dominio. **Int. 4** redacta portada, introducción y secciones marco del informe. | Entrega interna del **Int. 1** (100%) y lista cerrada de RF/H.U. del **Int. 2**. |
| **Día 3** | Modelado UML e integración | **Int. 3** completa Diagrama de Casos de Uso Principal trazado con los RF del Int. 2 y refina el Modelo de Dominio. **Int. 1 y 2** aplican correcciones menores. **Int. 4** integra los aportes de Int. 1, 2 y 3 en el Informe Avance-01 y arma las diapositivas base. | Borrador completo del Informe Avance-01 y diagramas UML listos en alta resolución. |
| **Día 4** *(Miércoles)* | Revisión, cierre y ensayo | **Todo el equipo** revisa coherencia cruzada (mismos roles, mismos nombres de módulos y RF en texto y UML). **Int. 4** genera versión final (PDF/DOCX) del Informe Avance-01 y cierra la presentación. **Ensayo general** cronometrado de la exposición y repaso de preguntas clave. | Informe Avance-01 finalizado y presentación aprobada. Ensayo completado. |
| **Día 5** *(Jueves)* | Entrega y Defensa | Verificación final de archivos (respaldo en nube y pendrive/correo). Entrega formal del **Informe Avance-01** y realización de la **Defensa (Expo. — Análisis del Sistema)** ante el docente. | Proyecto entregado y defendido con éxito. |

---

## 6. Checklist Rápido de Validación para el Co-líder (Reunión de 30 min — Día 1)

Usa estas preguntas rápidas para cerrar la reunión de arranque sin dejar cabos sueltos:

- [ ] **¿Aprobamos la línea base ficticia?** ¿Mantenemos *Licorería "El Barril Dorado" C.A.*, los 4 roles estándar y los 5 módulos, o cambiamos algún detalle antes de empezar?
- [ ] **¿Quedaron asignados los 4 nombres?** ¿Cada integrante confirmó en la tabla qué número de entregable asume y leyó su guía correspondiente?
- [ ] **¿Están claros los cortes de dependencia?** ¿Confirmaron el Integrante 1 y el Integrante 2 que entregan sus borradores clave a más tardar el Día 2 para no retrasar al Integrante 3 (UML) ni al Integrante 4 (Informe/Defensa)?
- [ ] **¿Definimos herramienta estándar para UML y documentos?** ¿Qué herramienta usará el Integrante 3 (ej. StarUML, Lucidchart, Draw.io, PlantUML) y dónde centralizará los archivos el Integrante 4 (ej. Google Drive / GitHub / WhatsApp)?
- [ ] **¿Fijamos hora de revisión del Día 3 y ensayo del Día 4?** ¿A qué hora exacta nos conectamos el miércoles para el ensayo general previo a la defensa del jueves?
