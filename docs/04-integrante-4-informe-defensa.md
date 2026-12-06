# Guía del Integrante 4: Integración, Informe Avance-01 y Defensa (Expo. — Análisis del Sistema)

> **Proyecto base (editable):** Sistema de Gestión Integral para la **Licorería "El Barril Dorado" C.A.**  
> **Metodología:** RUP (*Rational Unified Process*) — **Fase de Inicio**  
> **Horizonte de entrega:** 5 días (entrega y defensa este jueves).

---

## 1. Objetivo del Integrante 4 y Plan de Coordinación (Días 1–4)

### 1.1. Rol y Responsabilidad Principal
Como **Integrante 4**, eres el **Líder de Integración, Redacción del Informe Avance-01 y Coordinador de la Defensa (Expo. — Análisis del Sistema)**. Tu trabajo convierte los insumos separados del equipo en un único entregable coherente, con nivel académico UDO, y asegura que la presentación oral sea clara, fluida y sin contradicciones.

Tu responsabilidad **no es esperar al Día 4** para recibir todo: desde el Día 1 preparas la plantilla maestra del informe y de las diapositivas, estableces los estándares de nombres y realizas cortes de control con los Integrantes 1, 2 y 3.

### 1.2. Línea Base Obligatoria del Equipo (Estándar de Nombres)
Antes de integrar cualquier sección, verifica que **todos los integrantes** usen exactamente estos nombres:

- **Empresa (editable):** Licorería "El Barril Dorado" C.A.
- **Roles / Actores estándar (exactos):**
  1. `Administrador / Gerente`
  2. `Cajero`
  3. `Encargado de Almacén`
  4. `Vendedor / Despachador`
- **Módulos del sistema propuesto:**
  1. Autenticación / Usuarios
  2. Inventario / Productos
  3. Compras / Proveedores
  4. Punto de Venta (POS) / Caja
  5. Reportes Gerenciales

### 1.3. Cronograma de Coordinación y Recolección (Días 1–4)

| Día | Tu foco como Integrante 4 | Qué recolectas / verificas con el equipo | Entregable parcial |
| :--- | :--- | :--- | :--- |
| **Día 1** | Crear el documento base del **Informe Avance-01** (Portada, Introducción, Metodología RUP y títulos de capítulos) y la plantilla de diapositivas. | Confirmar con **Int. 1, 2 y 3** el nombre definitivo de la licorería y la lista exacta de los 4 actores y 5 módulos. | Plantilla del informe + índice listo en Word/Google Docs/Markdown. |
| **Día 2** | Redactar Introducción, Metodología (RUP — Fase de Inicio) y estructura de Conclusiones. | **Corte 1:** Recibir borrador del **Int. 1** (Contexto, organigrama, problemática) y lista preliminar de módulos/RF del **Int. 2**. | Capítulos I y II en borrador (a falta del Modelo de Dominio). |
| **Día 3** | Integrar Capítulos II, III y IV; aplicar la **Matriz de Coherencia** y pedir correcciones puntuales. | **Corte 2 (definitivo):** Recibir **RF, RNF y H.U.** cerrados del **Int. 2** y **Modelo de Dominio + Casos de Uso** (en PNG/SVG nítidos) del **Int. 3**. | Borrador completo del Informe Avance-01 + lista de ajustes de coherencia. |
| **Día 4** | Cierre editorial del Informe (exportar a PDF), armado final de las **diapositivas** y **ensayo general** cronometrado. | **Validación final:** Todo el equipo revisa sus bloques de exposición y practica respuestas a preguntas del jurado. | **Informe Avance-01 (PDF)** + **Presentación (PPTX/PDF)** listos para el Día 5 (jueves). |

> **Regla práctica de coordinación:** Pide a los Integrantes 1, 2 y 3 que te entreguen sus textos en formato plano o Google Docs compartido (sin estilos rotos) y los diagramas del Integrante 3 en **PNG de alta resolución (mínimo 300 DPI o exportación 2x)** o **SVG**, con letra legible.

---

## 2. Estructura Maestra del Informe Avance-01

Esta tabla de contenido está lista para copiarse directamente en **Word, Google Docs o Markdown** y rellenarse con los insumos del equipo.

### 2.1. Portada (Datos Académicos UDO — Editable)

```text
REPÚBLICA BOLIVARIANA DE VENEZUELA
UNIVERSIDAD DE ORIENTE
NÚCLEO [ANZOÁTEGUI / SUCRE / MONAGAS / BOLÍVAR / NUEVA ESPARTA]
ESCUELA DE [INGENIERÍA Y CIENCIAS APLICADAS / CIENCIAS]
DEPARTAMENTO DE [COMPUTACIÓN Y SISTEMAS / INFORMÁTICA]
ASIGNATURA: [Nombre de la asignatura, ej. Ingeniería de Software / Análisis y Diseño de Sistemas]

SISTEMA DE GESTIÓN INTEGRAL PARA LA LICORERÍA "EL BARRIL DORADO" C.A.
INFORME DE AVANCE 01 — FASE DE INICIO (METODOLOGÍA RUP)

Profesor(a):
[Nombre del Docente]

Integrantes:
- [Nombre y Apellido — C.I.] (Integrante 1: Contexto y Análisis Actual)
- [Nombre y Apellido — C.I.] (Integrante 2: Requerimientos e Historias de Usuario)
- [Nombre y Apellido — C.I.] (Integrante 3: Modelado UML y Dominio)
- [Nombre y Apellido — C.I.] (Integrante 4: Integración, Informe y Defensa)

[Ciudad], [Mes] de [Año]
```

### 2.2. Tabla de Contenido Maestra

1. **Introducción y Metodología** *(Redacta: Integrante 4)*
   - **1.1. Introducción:** Propósito del proyecto, relevancia de automatizar la operación de la Licorería "El Barril Dorado" C.A. y objetivo general del Informe Avance-01.
   - **1.2. Metodología RUP — Fase de Inicio:** Explicación breve del *Rational Unified Process* (iterativo, incremental, centrado en la arquitectura y guiado por casos de uso) y por qué este avance corresponde a la **Fase de Inicio (*Inception*)**:
     - Comprender el negocio y delimitar el alcance del sistema.
     - Identificar los actores clave y los requerimientos iniciales (RF, RNF e Historias de Usuario).
     - Construir el Modelo de Dominio y el Modelo de Casos de Uso principal.
     - Evaluar la viabilidad del proyecto antes de pasar a la Fase de Elaboración.

2. **Capítulo I: Contexto de la Organización** *(Insumo: Integrante 1)*
   - **2.1. Reseña de la Organización:** Razón social (Licorería "El Barril Dorado" C.A.), actividad comercial (venta al detal y al mayor de licores, bebidas y afines), ubicación y tamaño operativo.
   - **2.2. Misión, Visión y Objetivos Organizacionales.**
   - **2.3. Estructura Organizativa (Organigrama):** Diagrama organizacional alineado con los 4 roles definidos.
   - **2.4. Descripción de Roles y Actores del Negocio:** Funciones concretas de `Administrador / Gerente`, `Cajero`, `Encargado de Almacén` y `Vendedor / Despachador`.

3. **Capítulo II: Análisis del Sistema Actual y Problemática** *(Insumo: Integrante 1 + Modelo de Dominio del Integrante 3)*
   - **3.1. Descripción de los Procesos Actuales (As-Is):** Cómo se ejecutan hoy las ventas en caja, el control de inventario/botellas y cajas, la recepción de proveedores y el cuadre diario.
   - **3.2. Planteamiento del Problema y Cuellos de Botella:** Fallas detectadas (descuadres de inventario, demoras en facturación, pérdida de control de proveedores/compras, ausencia de reportes gerenciales oportunos, riesgo de errores manuales).
   - **3.3. Justificación del Proyecto:** Beneficios operativos, de control y de toma de decisiones.
   - **3.4. Modelo de Dominio del Negocio** *(Insumo: Integrante 3)*: Diagrama de clases conceptuales (sin detalles técnicos de base de datos) que representa las entidades clave del negocio (Producto, Lote/Stock, Proveedor, Compra, Venta, Caja, Usuario, etc.) y sus relaciones reales.

4. **Capítulo III: Sistema Propuesto e Ingeniería de Requerimientos** *(Insumo: Integrante 2)*
   - **4.1. Descripción General y Alcance del Sistema Propuesto (To-Be):** Qué hará el sistema y qué queda fuera de esta primera versión.
   - **4.2. Arquitectura Funcional por Módulos:** Resumen de los 5 módulos:
     1. Autenticación / Usuarios
     2. Inventario / Productos
     3. Compras / Proveedores
     4. Punto de Venta (POS) / Caja
     5. Reportes Gerenciales
   - **4.3. Requerimientos Funcionales (RF):** Tabla numerada (`RF-01`, `RF-02`, …) agrupada por módulo, indicando actor responsable y prioridad.
   - **4.4. Requerimientos No Funcionales (RNF):** Seguridad/roles, usabilidad, rendimiento en caja, disponibilidad, respaldos y auditoría.
   - **4.5. Historias de Usuario (H.U.):** Tarjetas o tabla en formato *"Como [Actor], quiero [funcionalidad], para [beneficio]"* con criterios de aceptación verificables.

5. **Capítulo IV: Modelado de Casos de Uso Principal** *(Insumo: Integrante 3)*
   - **5.1. Catálogo de Actores del Sistema:** Correspondencia exacta con los roles del Capítulo I (`Administrador / Gerente`, `Cajero`, `Encargado de Almacén`, `Vendedor / Despachador`).
   - **5.2. Diagrama General de Casos de Uso:** Vista global agrupada por módulos, mostrando relaciones `<<include>>` y `<<extend>>` donde aplique.
   - **5.3. Especificación de Casos de Uso Principales:** Plantillas detalladas de los flujos críticos (ej. Registrar Venta en POS, Registrar Entrada de Compra, Ajustar Inventario, Generar Reporte Gerencial) con precondiciones, flujo normal, flujos alternos y postcondiciones.

6. **Conclusiones y Próximos Pasos (Transición a Fase de Elaboración RUP)** *(Redacta: Integrante 4)*
   - **6.1. Conclusiones de la Fase de Inicio:** Síntesis del diagnóstico, del alcance acordado y de la viabilidad del sistema propuesto.
   - **6.2. Próximos Pasos — Fase de Elaboración (RUP):**
     - Refinar los casos de uso de mayor riesgo técnico (especialmente POS/Caja e Inventario concurrente).
     - Definir la arquitectura de software, el stack tecnológico y el modelo de datos (Diagrama Entidad-Relación / Tablas).
     - Elaborar diagramas de secuencia, diseño de interfaces (mockups/wireframes) y prototipo ejecutable de arquitectura base.

### 2.3. Reglas Rápidas de Formato y Presentación del Informe
- **Tipografía y márgenes:** Arial o Calibri 11–12 pt, interlineado 1.15 o 1.5, texto justificado, páginas numeradas.
- **Títulos y numeración:** Usa estilos de título (Título 1, Título 2) para generar el índice automáticamente sin errores de paginación.
- **Tablas y figuras:** Toda tabla y diagrama debe llevar numeración y pie explicativo (ej. *Figura 2.1. Modelo de Dominio de la Licorería "El Barril Dorado" C.A.*).
- **Entrega final:** Exportar siempre a **PDF** y verificar en pantalla que ningún diagrama quede cortado o borroso.

---

## 3. Matriz de Coherencia (Control de Calidad antes de Entregar)

Antes de cerrar el Informe Avance-01 y las diapositivas (Día 3 noche / Día 4 mañana), ejecuta esta auditoría. **Ningún entregable sale sin marcar todo en ✅.**

### 3.1. Tabla de Trazabilidad Cruzada (Roles = Actores = Módulos)

Verifica fila por fila que exista coincidencia exacta entre los 3 insumos:

| Rol (Cap. I — Int. 1) | Actor en RF y H.U. (Cap. III — Int. 2) | Actor en Casos de Uso UML (Cap. IV — Int. 3) | Módulos principales asociados | ¿Coincide 100%? |
| :--- | :--- | :--- | :--- | :---: |
| `Administrador / Gerente` | `Administrador / Gerente` | `Administrador / Gerente` | Autenticación/Usuarios, Compras/Proveedores, Reportes Gerenciales, supervisión general | [ ] |
| `Cajero` | `Cajero` | `Cajero` | Punto de Venta (POS)/Caja, Autenticación/Usuarios | [ ] |
| `Encargado de Almacén` | `Encargado de Almacén` | `Encargado de Almacén` | Inventario/Productos, Compras/Proveedores (recepción), Autenticación/Usuarios | [ ] |
| `Vendedor / Despachador` | `Vendedor / Despachador` | `Vendedor / Despachador` | Punto de Venta (POS)/Caja (preventa/despacho), consulta de Inventario/Productos | [ ] |

> **Alerta típica de error:** Si en el Capítulo I aparece *"Gerente"*, en los RF aparece *"Admin"* y en el UML aparece *"Dueño"*, **corrígelo de inmediato** para que en los tres lugares diga exactamente `Administrador / Gerente`.

### 3.2. Checklist de Control de Calidad y Puntos de la Pizarra

**A. Coherencia de Contenidos**
- [ ] **Nombre de la empresa consistente:** En portada, redacción, tablas y diagramas figura el mismo nombre (ej. Licorería "El Barril Dorado" C.A.).
- [ ] **Problema → Solución:** Cada problema listado en el Capítulo II tiene al menos un módulo y un conjunto de RF que lo resuelve en el Capítulo III.
- [ ] **Módulos completos:** Los 5 módulos (`Autenticación/Usuarios`, `Inventario/Productos`, `Compras/Proveedores`, `Punto de Venta (POS)/Caja`, `Reportes Gerenciales`) tienen RF, H.U. y Casos de Uso asociados.
- [ ] **Trazabilidad RF ↔ Casos de Uso:** No existen casos de uso "huérfanos" sin requerimiento que los respalde, ni RF críticos sin caso de uso.
- [ ] **Modelo de Dominio limpio:** El diagrama del Capítulo II representa conceptos del negocio (sin tablas intermedias SQL, tipos `VARCHAR` ni claves foráneas técnicas).

**B. Cobertura de Puntos de la Pizarra (Avance-01)**
- [ ] Contexto de la organización y organigrama incluidos.
- [ ] Análisis del sistema actual y problemática claramente descritos.
- [ ] Modelo de Dominio incluido y explicado.
- [ ] Requerimientos Funcionales (RF) numerados y clasificados por módulo.
- [ ] Requerimientos No Funcionales (RNF) medibles/verificables (no genéricos vacíos).
- [ ] Historias de Usuario (H.U.) con criterios de aceptación.
- [ ] Diagrama de Casos de Uso principal y especificaciones de casos críticos.
- [ ] Metodología RUP — Fase de Inicio justificada y próximos pasos hacia Elaboración definidos.
- [ ] Informe Avance-01 maquetado, sin errores ortográficos, con índice actualizado y en PDF.
- [ ] Diapositivas de Defensa alineadas con los mismos diagramas y cifras del informe.

---

## 4. Guía y Estructura de Diapositivas para la Defensa (Expo. — Análisis del Sistema)

### 4.1. Estructura Recomendada (12 Diapositivas)

Diseña diapositivas limpias: **máximo 4–5 viñetas cortas por lámina**, letra grande (mínimo 18–20 pt) y protagonismo visual para diagramas y tablas resumidas. **Las diapositivas son apoyo visual, no texto para leer.**

| # | Título de la Diapositiva | Contenido Clave | Visual Recomendado | Presenta |
| :---: | :--- | :--- | :--- | :---: |
| **1** | **Portada** | Nombre del proyecto, Licorería "El Barril Dorado" C.A., Avance-01 (RUP — Fase de Inicio), UDO, nombres de los 4 integrantes y fecha. | Logo UDO + ícono sobrio de gestión comercial. | Int. 4 |
| **2** | **Agenda y Metodología RUP (Fase de Inicio)** | Qué veremos hoy (4 bloques) y qué objetivos cumple la Fase de Inicio en RUP (alcance, negocio, requerimientos, casos de uso, viabilidad). | Línea de tiempo horizontal de las 4 fases RUP destacando **Inicio**. | Int. 4 |
| **3** | **Contexto de la Licorería** | Giro del negocio, misión/visión resumida y operación diaria de "El Barril Dorado" C.A. | Tarjeta de perfil de la empresa + 3 métricas/datos clave de operación. | Int. 1 |
| **4** | **Estructura Organizativa y Roles** | Presentación exacta de los 4 roles: `Administrador / Gerente`, `Cajero`, `Encargado de Almacén`, `Vendedor / Despachador`. | Organigrama limpio con íconos por rol y 1 responsabilidad clave cada uno. | Int. 1 |
| **5** | **Sistema Actual y Problemática** | Cómo operan hoy y los 4–5 dolores principales (descuadre de stock, cobro lento, falta de control de compras, cero reportes oportunos). | Esquema de causa-efecto o matriz "Proceso actual vs. Problema detectado". | Int. 1 |
| **6** | **Propuesta de Solución y Alcance (5 Módulos)** | Visión del sistema propuesto y qué resuelve cada uno de los 5 módulos (`Autenticación/Usuarios`, `Inventario/Productos`, `Compras/Proveedores`, `POS/Caja`, `Reportes Gerenciales`). | Mapa visual de 5 bloques/módulos conectados al centro del sistema. | Int. 2 |
| **7** | **Requerimientos Funcionales (RF) y No Funcionales (RNF)** | Resumen de RF clave por módulo (los más representativos, no una lista gigante) + RNF críticos (seguridad por roles, velocidad de cobro, respaldos). | Tabla comparativa de 2 columnas (RF clave por módulo / RNF prioritarios). | Int. 2 |
| **8** | **Historias de Usuario (H.U.)** | Mostrar 2 o 3 Historias de Usuario estrella (ej. venta en POS y recepción de mercancía) con sus criterios de aceptación. | Tarjetas visuales tipo *User Story* ("Como / Quiero / Para" + checklist). | Int. 2 |
| **9** | **Modelo de Dominio del Negocio** | Explicación de las entidades principales del negocio y cómo se relacionan (sin tecnicismos de BD). | Diagrama de Modelo de Dominio en alta resolución (zoom limpio). | Int. 3 |
| **10** | **Diagrama General de Casos de Uso** | Vista integral de los 4 actores interactuando con los 5 módulos del sistema. | Diagrama UML de Casos de Uso legible, con bloques o colores suaves por módulo. | Int. 3 |
| **11** | **Casos de Uso Críticos (Flujo Principal)** | Resumen del flujo de 1 o 2 casos de uso medulares (ej. *Registrar Venta en POS* y *Registrar Compra / Entrada a Almacén*) y relaciones `<<include>>`/`<<extend>>`. | Mini-diagrama enfocado + tabla resumida (Actor, Precondición, Flujo, Postcondición). | Int. 3 |
| **12** | **Conclusiones y Transición a Fase de Elaboración** | Logros del Avance-01 (alcance validado y trazabilidad completa) + hoja de ruta de la Fase de Elaboración (arquitectura, BD, prototipo). | Hoja de ruta visual en 3–4 hitos + cierre "Gracias / Preguntas". | Int. 4 |

### 4.2. Reparto Sugerido de Tiempo y Guion de Transiciones (Base: 16 minutos)

> Si el profesor asigna 12 minutos, recorta 1 minuto por bloque; si asigna 20 minutos, añade 1 minuto para profundizar en H.U. y Casos de Uso.

| Bloque | Responsable | Diapositivas | Tiempo | Objetivo del bloque y frase de transición |
| :--- | :--- | :---: | :---: | :--- |
| **Apertura** | **Integrante 4** | 1 – 2 | **2 min** | Presentar al equipo, el proyecto y ubicar al jurado en la **Fase de Inicio de RUP**. *Transición:* *"Para entender el negocio que estamos modelando, los dejo con [Int. 1]."* |
| **Bloque 1: Negocio y Problema** | **Integrante 1** | 3 – 5 | **4 min** | Explicar la licorería, los 4 roles y los problemas concretos que justifican el sistema. *Transición:* *"Frente a estos cuellos de botella, [Int. 2] explicará el sistema propuesto y sus requerimientos."* |
| **Bloque 2: Requerimientos y H.U.** | **Integrante 2** | 6 – 8 | **4 min** | Presentar los 5 módulos, RF/RNF clave y ejemplos de Historias de Usuario. *Transición:* *"A continuación, [Int. 3] mostrará cómo tradujimos este negocio y sus requerimientos a modelos UML."* |
| **Bloque 3: Modelado UML** | **Integrante 3** | 9 – 11 | **4 min** | Recorrer el Modelo de Dominio y los Casos de Uso destacando la coherencia con los 4 actores. *Transición:* *"Para cerrar y mostrar los siguientes pasos en RUP, continúa [Int. 4]."* |
| **Cierre** | **Integrante 4** | 12 | **2 min** | Sintetizar valor del Avance-01, explicar la transición a **Fase de Elaboración** y abrir sesión de preguntas. |

**Tips para el ensayo del Día 4:**
- Cada integrante debe saber responder preguntas básicas sobre las partes de los demás (especialmente los 4 actores y los 5 módulos), porque el profesor suele preguntar a cualquier miembro.
- El Integrante 4 controla el cronómetro en el ensayo y evita que alguien se extienda leyendo tablas completas.

---

### 4.3. Banco de Posibles Preguntas del Profesor / Jurado (RUP — Fase de Inicio)

| Pregunta frecuente del jurado | Cómo responder bien (tip corto y directo) |
| :--- | :--- |
| **1. ¿Por qué no incluyeron aún el diseño de la base de datos o pantallas finales?** | *"Porque seguimos RUP y este Avance-01 corresponde a la **Fase de Inicio**, cuyo objetivo es delimitar el alcance, entender el dominio, levantar requerimientos y definir los casos de uso principales. El diseño de BD, arquitectura y prototipos pertenecen a la **Fase de Elaboración**."* |
| **2. ¿Cuál es la diferencia entre el Modelo de Dominio y un Diagrama de Clases de Diseño / BD?** | *"El Modelo de Dominio representa conceptos reales del negocio (Producto, Venta, Proveedor) y sus relaciones en lenguaje del cliente, sin tipos de datos, llaves foráneas ni decisiones de implementación técnica."* |
| **3. ¿Por qué separaron `Cajero` y `Vendedor / Despachador` (o `Encargado de Almacén`)?** | *"Para garantizar segregación de funciones y control interno: quien despacha o maneja inventario físico no necesariamente cierra caja ni aprueba compras, reduciendo descuadres y errores operativos."* |
| **4. ¿Cómo garantizan que sus Requerimientos Funcionales coinciden con los Casos de Uso?** | *"Aplicamos una matriz de trazabilidad donde cada actor del Capítulo I coincide exactamente con los RF/H.U. del Capítulo III y los Casos de Uso del Capítulo IV, cubriendo los 5 módulos sin elementos huérfanos."* |
| **5. ¿Cuál es la diferencia entre un RF y un RNF en su licorería? Den un ejemplo.** | *"Un RF define qué hace el sistema (ej. registrar una venta en el POS y descontar stock). Un RNF define con qué calidad u restricción lo hace (ej. el registro de venta debe responder en menos de 2 segundos y solo usuarios autenticados con rol `Cajero` pueden cobrar)."* |
| **6. ¿Cómo manejan la venta por unidad (botella) y por caja en el inventario?** | *"En el Modelo de Dominio e Inventario contemplamos presentaciones o equivalencias de unidades por producto, de modo que una compra en cajas pueda descontarse correctamente al vender por unidad o caja; el detalle de tablas se formalizará en Elaboración."* |
| **7. ¿Cuál consideran que es el módulo o caso de uso de mayor riesgo para la siguiente fase?** | *"La integración entre **Punto de Venta (POS)/Caja** e **Inventario/Productos**, porque exige consistencia inmediata del stock, manejo de anulaciones/devoluciones y cierre de caja exacto; por eso será prioridad en la Fase de Elaboración."* |
| **8. ¿Qué criterio determina que terminaron bien la Fase de Inicio (Hito LCO)?** | *"El hito de Objetivos del Ciclo de Vida (LCO): tenemos acuerdo sobre el alcance del sistema, actores identificados, requerimientos base, casos de uso principales y viabilidad clara para pasar a Elaboración."* |
