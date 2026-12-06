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

## Cómo colaborar (Flujo: Colaboradores + Ramas + PR)

Trabajamos todos en el mismo repositorio usando **ramas por integrante** y **Pull Requests (PR)** hacia `main` (sin necesidad de forks):

1. **Aceptar la invitación de colaborador** en GitHub (el líder agrega al equipo en **Settings → Collaborators**).
2. **Clonar el repositorio** y entrar en la carpeta:
   ```bash
   git clone https://github.com/nelrondon/licoreria-udo.git
   cd licoreria-udo
   ```
3. **Revisar el plan** en [docs/00-plan-division-entregables.md](docs/00-plan-division-entregables.md) para confirmar qué integrante toma cada bloque.
4. **Crear tu rama propia** a partir de `main` antes de editar (cada integrante usa su rama):
   - Integrante 1 (Contexto): `branch-context`
   - Integrante 2 (Requisitos e H.U.): `branch-requirements`
   - Integrante 3 (Modelado UML): `branch-models`
   - Integrante 4 (Informe y Defensa): `branch-informe`

   ```bash
   git checkout main
   git pull origin main
   git checkout -b <nombre-de-tu-rama>
   ```
5. **Editar y guardar tus cambios** dentro de tu archivo asignado en `docs/`, manteniendo consistencia con los 4 actores y los 5 módulos:
   ```bash
   git add .
   git commit -m "docs: avance de <tu-bloque>"
   git push -u origin <nombre-de-tu-rama>
   ```
6. **Abrir un Pull Request (PR)** en GitHub desde tu rama hacia `main` para que el líder y el co-líder revisen y aprueben el *merge*.
