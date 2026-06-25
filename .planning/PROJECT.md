# OmedicAll

## What This Is

OmedicAll es una plataforma web que conecta pacientes con médicos y prestadores de salud a través de un directorio buscable. Hoy permite explorar especialidades, médicos y sedes, leer un blog y autenticarse; este milestone (Sprint 1) agrega el ciclo de incorporación real de usuarios: registro de pacientes y médicos, perfil de salud del paciente, y una experiencia de búsqueda y perfil de médico mucho más completa.

## Core Value

Un paciente puede encontrar al médico adecuado —filtrando por lo que le importa y viendo un perfil confiable— y registrarse para empezar a usar la plataforma. Si todo lo demás falla, esto debe funcionar.

## Requirements

### Validated

<!-- Inferido del mapa de código existente (.planning/codebase). Capacidades ya construidas. -->

- ✓ Autenticación con JWT (login email/contraseña + cuentas demo) — existente
- ✓ Directorio de médicos con filtros básicos por especialidad y sede — existente
- ✓ Listado de especialidades — existente
- ✓ Listado de sedes — existente
- ✓ Blog / contenido (lista y detalle) — existente
- ✓ Dashboard de usuario con notificaciones (marcar como leída) — existente
- ✓ Panel de administración protegido por guard de ruta — existente

### Active

<!-- Sprint 1. Hipótesis hasta enviar y validar. -->

- [ ] **CU-01** Registro de paciente con email + contraseña y verificación por correo (MUST)
- [ ] **CU-02** Registro de médico/prestador con documento de registro profesional (ReTHUS); queda en estado "pendiente" tras registrarse (MUST)
- [ ] **CU-02** Pantalla de admin con lista de médicos pendientes (incl. documento de registro profesional) y acciones aprobar/rechazar; solo aprobados son visibles en el directorio (MUST)
- [ ] **CU-03** Completar perfil de salud del paciente — nivel intermedio: demográficos + antecedentes, alergias y medicamentos actuales (SHOULD)
- [ ] **CU-04** Búsqueda de médicos por filtros extendidos: especialidad, sede, nombre, acepta-pacientes-nuevos, calificación y cantidad de pacientes atendidos (MUST)
- [ ] **CU-07** Perfil completo del médico: bio/formación, especialidades y sedes, acepta-pacientes + contacto, calificación/reseñas, y documento de registro profesional (ReTHUS) (MUST)
- [ ] Infraestructura de correo: verificación de cuenta y recuperación de contraseña (habilitador transversal de CU-01/CU-02)
- [ ] Migración de persistencia de `EnsureCreated` a EF Core Migrations (habilitador de las nuevas entidades)

### Out of Scope

<!-- Límites explícitos con razón, para evitar re-incorporarlos. -->

- Creación de reseñas por parte del paciente (calificar a un médico) — en S1 la calificación se muestra y se usa como filtro, alimentada por datos sembrados; la captura de reseñas es otro caso de uso de un sprint posterior
- Reserva / agendamiento de citas — no es parte de Sprint 1
- Flujo de refresh token — aunque la entidad `RefreshToken` existe en el backend, queda fuera de S1
- Casos de uso de otros sprints (CU-05, CU-06, CU-08 en adelante) — se planearán en sus propios milestones

## Context

- **Brownfield.** Existe un sistema en producción/prototipo documentado en `.planning/codebase/` (backend y frontend). El código fuente real reside fuera de este directorio de planeación; este repositorio es el espacio de planeación GSD.
- **Backend:** .NET 10, ASP.NET Core Minimal APIs con arquitectura de Vertical Slices (`Features/`), EF Core 10 + PostgreSQL (sin migraciones, usa `EnsureCreated` + seeder), JWT Bearer, BCrypt para contraseñas, FluentValidation. Slices existentes: Auth, Catalog, Providers, Patients, Content, Notifications.
- **Frontend:** Angular 21 standalone, NgRx Signals para estado de auth, `httpResource` para fetching declarativo, JWT en localStorage. Páginas existentes: Landing, Login, Dashboard, Médicos, Especialidades, Sedes, Blog, Admin, Ayuda.
- **Gaps conocidos relevantes para S1:** hoy NO existe registro de usuarios (solo login con cuentas demo); no hay envío de correos; CU-04 y CU-07 existen solo parcialmente en la página de Médicos del frontend y se extenderán sobre esa base; `API_BASE` está fija a localhost; no hay verificación de expiración del token en el cliente.
- Existe ya un concepto de roles (usuario con roles, panel admin gated), que se aprovechará para distinguir paciente / médico / admin en el registro.

## Constraints

- **Tech stack**: Backend .NET 10 / EF Core 10 / PostgreSQL; Frontend Angular 21 standalone + NgRx Signals + httpResource — el trabajo nuevo debe seguir los patrones existentes (Vertical Slices en backend, componentes standalone con signals en frontend)
- **Persistencia**: El backend usa hoy `EnsureCreated` (sin migraciones EF). S1 incluye migrar a EF Core Migrations como base, ya que `EnsureCreated` no soporta la evolución de esquema necesaria para las nuevas entidades
- **Cumplimiento (Colombia)**: Los médicos deben estar inscritos en el ReTHUS (Registro Único Nacional del Talento Humano en Salud, Ley 1164 de 2007). El registro debe capturar el documento/número de registro profesional y el admin lo verifica antes de aprobar
- **Dependencias**: La verificación por email y la recuperación de contraseña requieren integrar un servicio/proveedor de correo, que hoy no existe en el stack
- **Aprobación de médicos**: Por contexto de salud, los médicos no son visibles hasta ser aprobados por un admin — la visibilidad en el directorio depende del estado de aprobación

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Alcance limitado a Sprint 1 (CU-01, CU-02, CU-03, CU-04, CU-07) | El usuario quiere planear solo el milestone S1; otros sprints se planearán aparte | — Pending |
| Médico con auto-registro + aprobación de admin antes de ser visible | Contexto de salud exige verificación de prestadores | — Pending |
| Registro con verificación por email (incluye recuperación de contraseña) | Mayor confianza de cuentas; ambas funciones comparten infra de correo | — Pending |
| Perfil de salud del paciente a nivel intermedio | Equilibrio valor/alcance: antecedentes + alergias + medicamentos sin llegar a historia clínica completa | — Pending |
| Extender la página de Médicos existente para CU-04/CU-07 | Ya hay base de filtros y listado; reutilizar en vez de reescribir | — Pending |
| Reseñas: solo mostrar/filtrar en S1 (datos sembrados), no capturar | Evita arrastrar el flujo de creación de reseñas al alcance de S1 | — Pending |
| Migrar de EnsureCreated a EF Core Migrations en S1 | La investigación advierte que EnsureCreated no soporta evolución de esquema; necesario para las entidades nuevas | — Pending |
| Capturar y mostrar documento de registro profesional (ReTHUS) | Cumplimiento legal en Colombia (Ley 1164 de 2007) para verificar médicos | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-06-25 after initialization*
