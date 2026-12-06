# Guía del Integrante 3 — Modelado UML (Modelo de Dominio y Casos de Uso)

> **Proyecto:** Sistema de Gestión para la Licorería **"El Barril Dorado" C.A.** *(nombre ficticio editable)*  
> **Metodología:** RUP — Fase de Inicio *(entrega en 5 días, este jueves)*  
> **Responsable:** Integrante 3  
> **Plazo sugerido:** **Días 2 y 3**

---

## 1. Objetivo y Alcance del Integrante 3

Tu objetivo es traducir el levantamiento del negocio (Integrante 1) y los requisitos del sistema (Integrante 2) en los dos artefactos visuales clave de la **Fase de Inicio de RUP** que aparecen en la pizarra del equipo:

1. **Modelo de Dominio (UML):** captura los conceptos clave del negocio de la licorería, sus atributos esenciales y cómo se relacionan entre sí.
2. **Diagrama de Casos de Uso Principal (UML) + Especificaciones:** muestra quién interactúa con el sistema y qué funcionalidades principales ofrece en sus 5 módulos.

### 1.1. Insumos que necesitas antes de cerrar tu parte

| Origen | Insumos clave que debes recibir y validar |
| :--- | :--- |
| **Integrante 1** *(Contexto, Negocio y Actores)* | - Descripción operativa de la licorería (sedes, horarios, políticas de venta a mayores de edad, manejo de caja e inventario).<br>- Lista cerrada de los **4 roles/actores estándar** (deben escribirse exactamente igual en todo el documento):<br>  1. `Administrador / Gerente`<br>  2. `Cajero`<br>  3. `Encargado de Almacén`<br>  4. `Vendedor / Despachador` |
| **Integrante 2** *(Requisitos Funcionales y No Funcionales)* | - Catálogo de Requisitos Funcionales (RF) agrupados en los **5 módulos del sistema**:<br>  1. `Autenticación/Usuarios`<br>  2. `Inventario/Productos`<br>  3. `Compras/Proveedores`<br>  4. `Punto de Venta (POS)/Caja`<br>  5. `Reportes Gerenciales`<br>- Reglas de negocio (ej. control de stock mínimo, cierre de caja diario, verificación de mayoría de edad) que nutren los flujos alternos y las multiplicidades. |

### 1.2. Herramientas recomendadas para dibujar los diagramas en limpio

Puedes partir de los bloques **Mermaid** y **PlantUML** incluidos en esta guía y exportarlos o redibujarlos en alta calidad (PNG/SVG) para el informe final:

| Herramienta | Ventaja principal | Ideal para |
| :--- | :--- | :--- |
| **[Draw.io (diagrams.net)](https://app.diagrams.net/)** | Gratuita, web o escritorio, incluye librería UML completa y exportación limpia a PNG/SVG. | Ambos diagramas si prefieres edición visual rápida. |
| **[PlantUML](https://www.plantuml.com/plantuml/)** | Genera diagramas UML estrictos desde texto (con actores *stickman* y óvalos reales). | **Diagrama de Casos de Uso Principal** (usa el código de la sección 3.3). |
| **[StarUML](https://staruml.io/)** | Herramienta académica estándar para UML formal; valida relaciones y multiplicidades. | Entrega formal universitaria con notación UML 2.x estricta. |
| **[Lucidchart](https://www.lucidchart.com/)** | Trabajo colaborativo en tiempo real desde el navegador. | Revisar y ajustar diagramas en vivo con el resto del equipo. |
| **Mermaid** *(Markdown / GitHub / Mermaid Live)* | Vive directamente dentro de los archivos `.md` del repositorio y se versiona con Git. | Borradores rápidos y documentación técnica del repositorio. |

---

## 2. Modelo de Dominio (UML)

### 2.1. ¿Qué es el Modelo de Dominio en RUP (Fase de Inicio)?

En la Fase de Inicio de RUP, el **Modelo de Dominio** es un diagrama de clases conceptuales que representa el **vocabulario del negocio** (las "cosas" reales que existen en la licorería), sus atributos principales y las asociaciones con sus multiplicidades (`1`, `0..1`, `0..*`, `1..*`).

**Reglas clave para no cometer errores típicos:**
- **NO incluyas métodos ni operaciones** (nada de `guardar()`, `calcularSubtotal()`, `getNombre()`). Eso pertenece al diseño en fases posteriores.
- **NO incluyas claves foráneas técnicas** (`id_producto`, `fk_categoria`) ni tipos de datos de SQL/Java. Las relaciones entre clases ya expresan esas conexiones.
- **Incluye multiplicidades en ambos extremos** de cada relación y un verbo corto que explique cómo se lee la asociación (ej. *"pertenece a"*, *"registra"*, *"genera"*).

### 2.2. Diagrama Conceptual Base (Mermaid `classDiagram`)

```mermaid
classDiagram
    direction LR

    class Sede {
        codigoSede
        nombre
        direccion
        telefono
        estado
    }

    class Rol {
        nombreRol
        descripcion
        permisos
    }

    class Usuario {
        nombreCompleto
        nombreUsuario
        correo
        claveHash
        activo
    }

    class Categoria {
        nombre
        descripcion
        requiereMayoriaEdad
    }

    class Marca {
        nombre
        paisOrigen
    }

    class Producto {
        codigoBarra
        nombre
        presentacion
        gradoAlcoholico
        precioVenta
        costoReferencial
        activo
    }

    class Inventario {
        stockActual
        stockMinimo
        ubicacionEstante
        ultimaActualizacion
    }

    class MovimientoInventario {
        fechaHora
        tipoMovimiento
        cantidad
        motivo
        referencia
    }

    class Proveedor {
        rif
        razonSocial
        telefono
        correo
        direccion
    }

    class Compra {
        numeroFactura
        fechaCompra
        subtotal
        impuesto
        total
        estado
    }

    class DetalleCompra {
        cantidad
        costoUnitario
        subtotal
    }

    class Cliente {
        cedulaRif
        nombreCompleto
        fechaNacimiento
        telefono
        correo
    }

    class Caja {
        numeroCaja
        fechaApertura
        fechaCierre
        montoInicial
        montoFinalEsperado
        montoFinalReal
        estado
    }

    class Venta {
        numeroComprobante
        fechaHora
        subtotal
        impuesto
        descuento
        total
        metodoPago
        estado
    }

    class DetalleVenta {
        cantidad
        precioUnitario
        subtotal
    }

    %% Relaciones de estructura y seguridad
    Sede "1" --> "1..*" Usuario : emplea
    Rol "1" --> "0..*" Usuario : asigna_a

    %% Relaciones de catálogo e inventario
    Categoria "1" --> "0..*" Producto : clasifica
    Marca "1" --> "0..*" Producto : fabrica
    Sede "1" --> "0..*" Inventario : mantiene
    Producto "1" --> "0..*" Inventario : tiene_existencia
    Inventario "1" --> "0..*" MovimientoInventario : registra
    Usuario "1" --> "0..*" MovimientoInventario : ejecuta

    %% Relaciones de compras y proveedores
    Proveedor "1" --> "0..*" Compra : suministra
    Sede "1" --> "0..*" Compra : recibe
    Usuario "1" --> "0..*" Compra : registra
    Compra "1" *-- "1..*" DetalleCompra : contiene
    Producto "1" --> "0..*" DetalleCompra : incluido_en

    %% Relaciones de punto de venta y caja
    Sede "1" --> "1..*" Caja : opera
    Usuario "1" --> "0..*" Caja : abre_y_cierra
    Caja "1" --> "0..*" Venta : agrupa
    Usuario "1" --> "0..*" Venta : procesa
    Cliente "0..1" --> "0..*" Venta : realiza
    Venta "1" *-- "1..*" DetalleVenta : se_compone_de
    Producto "1" --> "0..*" DetalleVenta : vendido_en
```

### 2.3. Diccionario de Entidades del Dominio

| Entidad | Descripción en el negocio | Atributos principales |
| :--- | :--- | :--- |
| **Sede** | Sucursal física de la licorería donde operan cajas, empleados e inventario. | `codigoSede`, `nombre`, `direccion`, `telefono`, `estado` |
| **Rol** | Perfil de acceso que define qué módulos y acciones puede ejecutar un usuario (`Administrador / Gerente`, `Cajero`, `Encargado de Almacén`, `Vendedor / Despachador`). | `nombreRol`, `descripcion`, `permisos` |
| **Usuario** | Persona autorizada del personal que inicia sesión y realiza operaciones trazables en el sistema. | `nombreCompleto`, `nombreUsuario`, `correo`, `claveHash`, `activo` |
| **Categoria** | Agrupación comercial de productos (ej. Ron, Whisky, Cerveza, Vinos, Mezcladores, Hielo/Snacks). | `nombre`, `descripcion`, `requiereMayoriaEdad` |
| **Marca** | Fabricante o casa comercial asociada a uno o varios productos. | `nombre`, `paisOrigen` |
| **Producto** | Artículo comercializado en la licorería, identificado por código de barras y presentación (ej. 750 ml, caja 36 unid.). | `codigoBarra`, `nombre`, `presentacion`, `gradoAlcoholico`, `precioVenta`, `costoReferencial`, `activo` |
| **Inventario** | Existencia disponible de un producto específico dentro de una sede determinada. | `stockActual`, `stockMinimo`, `ubicacionEstante`, `ultimaActualizacion` |
| **MovimientoInventario** | Registro histórico (kardex) de cada entrada, salida, ajuste o merma que altera el stock. | `fechaHora`, `tipoMovimiento`, `cantidad`, `motivo`, `referencia` |
| **Proveedor** | Empresa o distribuidor mayorista que abastece mercancía a la licorería. | `rif`, `razonSocial`, `telefono`, `correo`, `direccion` |
| **Compra** | Documento de adquisición de mercancía a un proveedor que incrementa el inventario al recibirse. | `numeroFactura`, `fechaCompra`, `subtotal`, `impuesto`, `total`, `estado` |
| **DetalleCompra** | Línea individual de una compra que indica qué producto se compró, en qué cantidad y a qué costo. | `cantidad`, `costoUnitario`, `subtotal` |
| **Cliente** | Persona natural o jurídica que adquiere productos; opcional en ventas rápidas o requerido para facturación/mayoría de edad. | `cedulaRif`, `nombreCompleto`, `fechaNacimiento`, `telefono`, `correo` |
| **Caja** | Sesión o turno de cobro en un punto de venta, con apertura, arqueo y cierre diario. | `numeroCaja`, `fechaApertura`, `fechaCierre`, `montoInicial`, `montoFinalEsperado`, `montoFinalReal`, `estado` |
| **Venta** | Transacción comercial realizada al cliente en una caja, con método de pago y comprobante asociado. | `numeroComprobante`, `fechaHora`, `subtotal`, `impuesto`, `descuento`, `total`, `metodoPago`, `estado` |
| **DetalleVenta** | Línea individual de una venta con el producto vendido, cantidad y precio aplicado en ese momento. | `cantidad`, `precioUnitario`, `subtotal` |

---

## 3. Diagrama de Casos de Uso Principal (UML)

### 3.1. Cómo llevar el boceto de la pizarra a un diagrama UML limpio

Para que el diagrama coincida con la estructura trabajada en la pizarra y cumpla con el estándar UML 2.x:

1. **Rectángulo del sistema (System Boundary):** dibuja un gran rectángulo central titulado `Sistema de Gestión — Licorería "El Barril Dorado" C.A.`. Todos los casos de uso van **adentro**; los actores siempre van **afuera**.
2. **Ubicación de los 4 actores estándar:**
   - **Lado izquierdo (actores operativos de piso y caja):** `Cajero` y `Vendedor / Despachador`.
   - **Lado derecho (actores de abastecimiento y gestión):** `Encargado de Almacén` y `Administrador / Gerente`.
3. **Casos de uso (óvalos):** cada óvalo lleva un código secuencial (`CU-01`, `CU-02`, ...) y un nombre en **verbo infinitivo + sustantivo** (ej. *Iniciar Sesión*, *Registrar Venta*, *Gestionar Productos*). Agrúpalos visualmente según los 5 módulos.
4. **Relaciones permitidas y cómo leerlas:**
   - **Asociación (`—`):** conecta un actor con los casos de uso que inicia o en los que participa.
   - **`<<include>>` (`- - ->`):** la flecha apunta **desde el caso de uso base hacia el caso incluido**. Significa *"siempre que ocurre A, obligatoriamente se ejecuta B"* (ej. `CU-02: Registrar Venta` incluye `CU-06: Registrar Movimiento de Inventario`).
   - **`<<extend>>` (`- - ->`):** la flecha apunta **desde la extensión hacia el caso de uso base**. Significa *"opcionalmente, bajo cierta condición, B extiende el comportamiento de A"* (ej. `CU-12: Anular Venta` extiende `CU-02: Registrar Venta`).

### 3.2. Representación Visual Base (Mermaid `flowchart LR`)

> *Nota:* Mermaid no posee un tipo nativo de diagrama de casos de uso con figuras *stickman*, por lo que este `flowchart LR` sirve como mapa visual rápido dentro de Markdown. Para la lámina o documento formal, usa el bloque **PlantUML** de la sección 3.3 o dibújalo en Draw.io/StarUML.

```mermaid
flowchart LR
    %% Actores del lado izquierdo
    CAJ(["Cajero"])
    VEN(["Vendedor / Despachador"])

    %% Límite del sistema
    subgraph SYS["Sistema de Gestión — Licorería El Barril Dorado C.A."]
        direction TB

        subgraph M1["Módulo 1: Autenticación / Usuarios"]
            CU01(["CU-01: Iniciar Sesión"])
            CU03(["CU-03: Gestionar Usuarios y Roles"])
        end

        subgraph M2["Módulo 2: Inventario / Productos"]
            CU04(["CU-04: Gestionar Productos, Categorías y Marcas"])
            CU05(["CU-05: Consultar Disponibilidad y Precios"])
            CU06(["CU-06: Registrar Ajuste / Movimiento de Inventario"])
            CU07(["CU-07: Alertar Stock Mínimo"])
        end

        subgraph M3["Módulo 3: Compras / Proveedores"]
            CU08(["CU-08: Gestionar Proveedores"])
            CU09(["CU-09: Registrar Compra / Recepción de Mercancía"])
        end

        subgraph M4["Módulo 4: Punto de Venta POS / Caja"]
            CU10(["CU-10: Abrir y Cerrar Caja"])
            CU02(["CU-02: Registrar Venta"])
            CU11(["CU-11: Emitir Comprobante de Venta"])
            CU12(["CU-12: Anular Venta"])
            CU13(["CU-13: Preparar / Despachar Pedido"])
        end

        subgraph M5["Módulo 5: Reportes Gerenciales"]
            CU14(["CU-14: Generar Reporte de Ventas y Caja"])
            CU15(["CU-15: Generar Reporte de Inventario y Compras"])
        end
    end

    %% Actores del lado derecho
    ALM(["Encargado de Almacén"])
    ADM(["Administrador / Gerente"])

    %% Asociaciones Cajero
    CAJ --- CU01
    CAJ --- CU10
    CAJ --- CU02
    CAJ --- CU05

    %% Asociaciones Vendedor / Despachador
    VEN --- CU01
    VEN --- CU05
    VEN --- CU13

    %% Asociaciones Encargado de Almacén
    CU01 --- ALM
    CU04 --- ALM
    CU06 --- ALM
    CU07 --- ALM
    CU08 --- ALM
    CU09 --- ALM

    %% Asociaciones Administrador / Gerente
    CU01 --- ADM
    CU03 --- ADM
    CU04 --- ADM
    CU08 --- ADM
    CU12 --- ADM
    CU14 --- ADM
    CU15 --- ADM

    %% Relaciones include y extend
    CU02 -. "&lt;&lt;include&gt;&gt;" .-> CU11
    CU02 -. "&lt;&lt;include&gt;&gt;" .-> CU06
    CU09 -. "&lt;&lt;include&gt;&gt;" .-> CU06
    CU12 -. "&lt;&lt;extend&gt;&gt;" .-> CU02
    CU07 -. "&lt;&lt;extend&gt;&gt;" .-> CU06
```

### 3.3. Código PlantUML (listo para pegar y exportar en UML real)

Copia y pega este bloque en [PlantUML Web Server](https://www.plantuml.com/plantuml/) o en la extensión de PlantUML de VS Code para obtener el diagrama con actores *stickman*, rectángulo del sistema y óvalos UML estándar:

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false

' Actores estándar del proyecto (nombres exactos)
actor "Cajero" as Cajero
actor "Vendedor / Despachador" as Vendedor
actor "Encargado de Almacén" as Almacen
actor "Administrador / Gerente" as Admin

rectangle "Sistema de Gestión — Licorería \"El Barril Dorado\" C.A." {

  package "Autenticación / Usuarios" {
    usecase "CU-01: Iniciar Sesión" as CU01
    usecase "CU-03: Gestionar Usuarios y Roles" as CU03
  }

  package "Inventario / Productos" {
    usecase "CU-04: Gestionar Productos,\nCategorías y Marcas" as CU04
    usecase "CU-05: Consultar Disponibilidad\ny Precios" as CU05
    usecase "CU-06: Registrar Movimiento\nde Inventario" as CU06
    usecase "CU-07: Alertar Stock Mínimo" as CU07
  }

  package "Compras / Proveedores" {
    usecase "CU-08: Gestionar Proveedores" as CU08
    usecase "CU-09: Registrar Compra y\nRecepción de Mercancía" as CU09
  }

  package "Punto de Venta (POS) / Caja" {
    usecase "CU-10: Abrir y Cerrar Caja" as CU10
    usecase "CU-02: Registrar Venta" as CU02
    usecase "CU-11: Emitir Comprobante\nde Venta" as CU11
    usecase "CU-12: Anular Venta" as CU12
    usecase "CU-13: Preparar y Despachar\nPedido" as CU13
  }

  package "Reportes Gerenciales" {
    usecase "CU-14: Generar Reporte de\nVentas y Arqueo de Caja" as CU14
    usecase "CU-15: Generar Reporte de\nInventario y Compras" as CU15
  }
}

' Relaciones de actores (izquierda)
Cajero -- CU01
Cajero -- CU05
Cajero -- CU10
Cajero -- CU02

Vendedor -- CU01
Vendedor -- CU05
Vendedor -- CU13

' Relaciones de actores (derecha)
CU01 -- Almacen
CU04 -- Almacen
CU06 -- Almacen
CU07 -- Almacen
CU08 -- Almacen
CU09 -- Almacen

CU01 -- Admin
CU03 -- Admin
CU04 -- Admin
CU08 -- Admin
CU12 -- Admin
CU14 -- Admin
CU15 -- Admin

' Relaciones <<include>> y <<extend>>
CU02 ..> CU11 : <<include>>
CU02 ..> CU06 : <<include>>
CU09 ..> CU06 : <<include>>
CU12 ..> CU02 : <<extend>>
CU07 ..> CU06 : <<extend>>

@enduml
```

---

### 3.4. Plantilla de Especificación de Caso de Uso (RUP)

Usa esta ficha estándar para documentar los casos de uso prioritarios de la Fase de Inicio:

```markdown
### [CU-XX]: [Nombre del Caso de Uso]
- **Módulo:** [Nombre del módulo]
- **Actor principal:** [Uno de los 4 actores estándar]
- **Actores secundarios:** [Opcional, o "Ninguno"]
- **Requisitos funcionales asociados:** [RF-XX, RF-YY del Integrante 2]
- **Descripción breve:** [1 a 2 líneas explicando el propósito]
- **Precondiciones:**
  1. [Estado obligatorio antes de iniciar]
- **Flujo Básico (Camino Feliz):**
  1. [Acción del actor]
  2. [Respuesta del sistema]
  ...
- **Flujos Alternos / Excepciones:**
  - **FA-1 (Paso X — Condición):** [Qué hace el sistema y cómo continúa o termina]
- **Postcondiciones:**
  - **Éxito:** [Estado final del sistema cuando termina bien]
  - **Fallo:** [Estado final cuando se cancela o falla]
```

---

### 3.5. Ejemplos Completos de Especificación de Casos de Uso

#### Ejemplo 1 — `CU-01: Iniciar Sesión`

- **Módulo:** Autenticación / Usuarios
- **Actor principal:** `Administrador / Gerente`, `Cajero`, `Encargado de Almacén`, `Vendedor / Despachador`
- **Actores secundarios:** Ninguno
- **Requisitos funcionales asociados:** `RF-01: Iniciar Sesión` *(módulo Autenticación / Usuarios en `02-integrante-2-requisitos-hu.md`)*
- **Descripción breve:** Permite que un trabajador autorizado de la licorería se autentique en el sistema y acceda únicamente a los módulos correspondientes a su rol asignado.
- **Precondiciones:**
  1. El usuario posee una cuenta registrada y en estado `activo` en el sistema.
  2. El usuario tiene asignado al menos uno de los 4 roles estándar y una sede activa.
- **Flujo Básico:**
  1. El actor accede a la pantalla de inicio de sesión del sistema.
  2. El sistema solicita el `nombreUsuario` (o correo) y la contraseña.
  3. El actor ingresa sus credenciales y selecciona la opción **"Ingresar"**.
  4. El sistema valida que los campos no estén vacíos y verifica las credenciales contra el registro de usuarios.
  5. El sistema comprueba que la cuenta esté activa y recupera el rol y los permisos asociados al usuario.
  6. El sistema registra la fecha y hora de acceso en la bitácora de auditoría.
  7. El sistema redirige al actor al panel principal mostrando únicamente las opciones habilitadas para su rol.
- **Flujos Alternos / Excepciones:**
  - **FA-1 (Paso 4 — Credenciales inválidas):** Si el usuario o la contraseña no coinciden, el sistema muestra el mensaje *"Usuario o contraseña incorrectos"*, incrementa el contador de intentos fallidos y regresa al paso 2.
  - **FA-2 (Paso 4 — Bloqueo por intentos fallidos):** Si el actor acumula 5 intentos fallidos consecutivos, el sistema bloquea temporalmente el acceso, notifica que debe contactar al `Administrador / Gerente` y finaliza el caso de uso.
  - **FA-3 (Paso 5 — Usuario inactivo):** Si la cuenta se encuentra deshabilitada, el sistema deniega el acceso, muestra el mensaje *"Cuenta inactiva, consulte al Administrador"* y finaliza el caso de uso.
- **Postcondiciones:**
  - **Éxito:** Existe una sesión autenticada y activa vinculada al usuario, su rol y su sede.
  - **Fallo:** No se crea sesión y el intento fallido queda registrado en auditoría.

---

#### Ejemplo 2 — `CU-02: Registrar Venta`

- **Módulo:** Punto de Venta (POS) / Caja
- **Actor principal:** `Cajero`
- **Actores secundarios:** `Vendedor / Despachador` *(opcional, cuando prepara un pedido previo para cobro en caja)*
- **Requisitos funcionales asociados:** `RF-12` (Registro de ventas en POS) y `RF-05` (Actualización de movimientos de inventario) *(ver catálogo en `02-integrante-2-requisitos-hu.md`)*
- **Descripción breve:** Permite registrar la venta de bebidas y productos en el punto de venta, validar stock y mayoría de edad cuando aplique, procesar el pago, descontar inventario y emitir el comprobante.
- **Precondiciones:**
  1. El `Cajero` ha iniciado sesión (`CU-01: Iniciar Sesión`).
  2. Existe una caja abierta y activa para el turno y sede actual (`CU-10: Abrir y Cerrar Caja`).
  3. Los productos a vender están registrados, activos y con stock disponible en la sede.
- **Flujo Básico:**
  1. El `Cajero` selecciona la opción **"Nueva Venta"** en el módulo POS.
  2. El sistema abre una transacción de venta en blanco asociada a la caja y sede activas.
  3. El `Cajero` escanea el código de barras o busca manualmente cada producto e indica la cantidad solicitada.
  4. El sistema verifica en tiempo real que exista stock suficiente en el `Inventario` de la sede y agrega la línea al `DetalleVenta`, calculando subtotal, impuestos y total acumulado.
  5. El `Cajero` repite los pasos 3 y 4 hasta completar todos los artículos del cliente.
  6. Si la venta incluye productos de categorías alcohólicas (`requiereMayoriaEdad = verdadero`), el sistema recuerda al `Cajero` confirmar la mayoría de edad del comprador.
  7. El `Cajero` asocia un `Cliente` existente (o selecciona venta a consumidor final) y presiona **"Cobrar"**.
  8. El `Cajero` selecciona el método de pago (efectivo, punto de venta/tarjeta, pago móvil o transferencia) e ingresa el monto recibido.
  9. El sistema valida el pago, registra la `Venta` con número de comprobante único y ejecuta `CU-06: Registrar Movimiento de Inventario` (`<<include>>`) para descontar el stock vendido.
  10. El sistema ejecuta `CU-11: Emitir Comprobante de Venta` (`<<include>>`), muestra el vuelto si aplica y deja la caja lista para la siguiente venta.
- **Flujos Alternos / Excepciones:**
  - **FA-1 (Paso 4 — Stock insuficiente):** Si la cantidad solicitada supera el `stockActual` en la sede, el sistema impide agregar la línea, muestra la existencia real disponible y permite al `Cajero` ajustar la cantidad o retirar el artículo.
  - **FA-2 (Paso 6 — Comprador menor de edad):** Si el comprador no acredita mayoría de edad para bebidas alcohólicas, el `Cajero` retira los productos restringidos o cancela la venta.
  - **FA-3 (Paso 7 — Cliente no registrado):** Si el cliente requiere factura personalizada y no existe en el sistema, el `Cajero` registra rápidamente sus datos básicos (`cedulaRif`, `nombreCompleto`, `fechaNacimiento`) y continúa en el paso 8.
  - **FA-4 (Paso 8 — Pago mixto o monto insuficiente):** Si el cliente paga con dos métodos distintos, el `Cajero` divide los montos hasta cubrir exactamente el total; si el monto no cubre el total, el sistema no permite finalizar la venta.
  - **FA-5 (Cualquier paso antes del paso 9 — Cancelación):** El `Cajero` presiona **"Cancelar Venta"**; el sistema solicita confirmación, descarta los ítems sin alterar el inventario ni la caja y finaliza el caso de uso.
  - **FA-6 (Posterior al paso 10 — Anulación):** Si se detecta un error luego de emitida la venta, se invoca `CU-12: Anular Venta` (`<<extend>>`), requiriendo autorización del `Administrador / Gerente`.
- **Postcondiciones:**
  - **Éxito:** La venta queda registrada en la caja activa, el inventario de la sede se actualiza con el movimiento de salida correspondiente y se genera el comprobante.
  - **Fallo / Cancelación:** No se registra ninguna venta, no se descuenta inventario y el saldo de caja permanece sin cambios.

---

## 4. Checklist de Verificación de Consistencia UML

Antes de entregar tus diagramas al Integrante 4 para el ensamblaje del documento final (Día 4), marca cada punto:

### Consistencia con el Integrante 1 (Negocio y Actores)
- [ ] Los **4 actores** aparecen con el nombre exacto en los diagramas y en las especificaciones: `Administrador / Gerente`, `Cajero`, `Encargado de Almacén`, `Vendedor / Despachador`.
- [ ] No se inventaron actores externos que no existan en el documento del Integrante 1 (si se añade alguno, como `Cliente` externo en modo autoservicio, debe acordarse con todo el equipo).
- [ ] El Modelo de Dominio refleja la realidad operativa descrita por el Integrante 1 (por ejemplo, manejo de sede, control de mayoría de edad, apertura y cierre de caja).

### Consistencia con el Integrante 2 (Requisitos Funcionales)
- [ ] Los **5 módulos** del sistema (`Autenticación/Usuarios`, `Inventario/Productos`, `Compras/Proveedores`, `Punto de Venta (POS)/Caja`, `Reportes Gerenciales`) tienen sus casos de uso representados.
- [ ] Cada **Requisito Funcional (RF)** del Integrante 2 está cubierto por al menos un **Caso de Uso (`CU-XX`)** y los códigos RF están referenciados en las especificaciones.
- [ ] Ningún caso de uso inventa funcionalidades fuera del alcance definido para la Fase de Inicio.
- [ ] Las reglas de negocio del Integrante 2 (stock mínimo, anulación solo por gerente, verificación de mayoría de edad) aparecen en los flujos alternos y/o atributos del dominio.

### Calidad Formal UML y Presentación
- [ ] El **Modelo de Dominio** no contiene métodos de programación ni llaves foráneas técnicas (`id_...`).
- [ ] Todas las relaciones del Modelo de Dominio tienen **multiplicidades** en ambos extremos y nombre de asociación.
- [ ] En el **Diagrama de Casos de Uso**, el rectángulo del sistema encierra todos los óvalos y deja todos los actores afuera.
- [ ] La dirección de las flechas `<<include>>` (base $\rightarrow$ incluido) y `<<extend>>` (extensión $\rightarrow$ base) es correcta.
- [ ] Ambos diagramas se exportaron en buena resolución (PNG/SVG legibles sin texto cortado) listos para incrustar en el informe y las diapositivas del jueves.
