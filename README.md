# Sistema de Gestión para Licorería "El Barril Dorado" C.A. (UDO)

Repositorio de planificación y documentación inicial del proyecto académico desarrollado bajo la metodología **RUP (Rational Unified Process) — Fase de Inicio**.

## Objetivo de esta etapa

Definir la propuesta inicial del sistema, el levantamiento de contexto organizacional, la ingeniería de requerimientos, el modelado UML base y la estructura del **Informe Avance-01** y **Defensa (Exposición)** para un equipo de 4 integrantes en un plazo de 5 días.

## Línea base del proyecto (editable)

- **Cliente ficticio:** Licorería "El Barril Dorado" C.A.
- **Actores / Roles estándar:**
  - `Administrador / Gerente`
  - `Cajero`
  - `Encargado de Almacén`
  - `Vendedor / Despachador`
- **Módulos principales:**
  1. Autenticación y Gestión de Usuarios (`RF-01: Iniciar Sesión`)
  2. Inventario y Productos
  3. Compras y Proveedores
  4. Punto de Venta (POS) y Caja
  5. Reportes Gerenciales

## Documentación disponible (`docs/`)

| Documento | Descripción | Responsable |
| :--- | :--- | :--- |
| [Plan de División de Entregables](docs/00-plan-division-entregables.md) | Documento maestro para coordinación entre líder y co-líder, tabla de asignación y cronograma de 5 días. | Líder / Co-líder |
| [Integrante 1 — Contexto Organizacional](docs/01-integrante-1-contexto-organizacion.md) | Reseña, Misión, Visión, Organigrama, Roles, Funciones (dinámica Post-it), Sedes, Actividades Comerciales y Problemática. | Integrante 1 |
| [Integrante 2 — Requisitos e H.U.](docs/02-integrante-2-requisitos-hu.md) | Definición del Sistema Propuesto, Requisitos Funcionales (`RF-01`–`RF-15`), Requisitos No Funcionales e Historias de Usuario (`H.U.`). | Integrante 2 |
| [Integrante 3 — Modelado UML](docs/03-integrante-3-modelado-uml.md) | Modelo de Dominio (UML), Diagrama de Casos de Uso Principal (Mermaid / PlantUML) y especificaciones de casos de uso. | Integrante 3 |
| [Integrante 4 — Informe y Defensa](docs/04-integrante-4-informe-defensa.md) | Estructura maestra del **Informe Avance-01**, matriz de coherencia y guion de diapositivas para la exposición. | Integrante 4 |

## Cómo colaborar

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/nelrondon/licoreria-udo.git
   ```
2. Revisar [docs/00-plan-division-entregables.md](docs/00-plan-division-entregables.md) para asignar a cada integrante su bloque de trabajo.
3. Editar o completar los borradores correspondientes dentro de `docs/` manteniendo consistencia en los nombres de los 4 actores y los 5 módulos.
