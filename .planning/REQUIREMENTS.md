# Requirements: OmedicAll — Sprint 1

**Defined:** 2026-06-25
**Core Value:** Un paciente puede encontrar al médico adecuado y registrarse para empezar a usar la plataforma.

## v1 Requirements

Requisitos del Sprint 1. Cada uno se mapea a una fase del roadmap.

### Foundation

- [ ] **FND-01**: Migrar la persistencia de `EnsureCreated` a EF Core Migrations para habilitar la evolución segura del esquema (habilitador de todas las entidades nuevas de S1)

### Authentication (CU-01, CU-02)

- [ ] **AUTH-01**: El paciente puede registrarse con email y contraseña; la cuenta queda creada en estado no verificado
- [ ] **AUTH-02**: El médico puede registrarse con email, contraseña y su documento/número de registro profesional (ReTHUS); el perfil queda en estado *pendiente*
- [ ] **AUTH-03**: El usuario recibe un correo de verificación con un enlace de un solo uso y con expiración
- [ ] **AUTH-04**: El usuario verifica su cuenta vía el enlace; una cuenta no verificada no puede iniciar sesión
- [ ] **AUTH-05**: El usuario puede recuperar su contraseña mediante un enlace enviado por correo

### Patient Health Profile (CU-03)

- [ ] **PROF-01**: El paciente puede completar y editar sus datos demográficos (fecha de nacimiento, sexo, contacto)
- [ ] **PROF-02**: El paciente puede registrar sus antecedentes médicos
- [ ] **PROF-03**: El paciente puede registrar sus alergias indicando la severidad
- [ ] **PROF-04**: El paciente puede registrar sus medicamentos actuales

### Doctor Approval (CU-02)

- [ ] **ADMN-01**: El admin puede ver la lista de médicos pendientes, incluyendo su documento de registro profesional para verificación
- [ ] **ADMN-02**: El admin puede aprobar un médico, lo que lo hace visible en el directorio
- [ ] **ADMN-03**: El admin puede rechazar un médico, que permanece no visible

### Doctor Search (CU-04)

- [ ] **SRCH-01**: El visitante puede filtrar médicos por especialidad
- [ ] **SRCH-02**: El visitante puede filtrar médicos por sede/ubicación
- [ ] **SRCH-03**: El visitante puede buscar médicos por nombre
- [ ] **SRCH-04**: El visitante puede filtrar por "acepta pacientes nuevos"
- [ ] **SRCH-05**: El visitante puede filtrar u ordenar por calificación
- [ ] **SRCH-06**: El visitante puede filtrar u ordenar por cantidad de pacientes atendidos
- [ ] **SRCH-07**: Solo los médicos aprobados aparecen en la búsqueda y el directorio público (filtrado en la capa de base de datos)

### Doctor Profile (CU-07)

- [ ] **DOC-01**: El visitante puede ver la bio y la formación/experiencia del médico
- [ ] **DOC-02**: El perfil muestra las especialidades y sedes del médico
- [ ] **DOC-03**: El perfil muestra si acepta pacientes nuevos y los datos de contacto
- [ ] **DOC-04**: El perfil muestra la calificación promedio y las reseñas (datos sembrados)
- [ ] **DOC-05**: El perfil muestra el documento/número de registro profesional (ReTHUS) conforme a la legislación colombiana

## v2 Requirements

Diferidos a una versión futura. Registrados pero fuera del roadmap actual.

### Reviews

- **REV-01**: El paciente puede crear una reseña y calificar a un médico que lo atendió

### Appointments

- **APPT-01**: El paciente puede reservar una cita con un médico

### Auth

- **AUTH-06**: Flujo de refresh token para renovar la sesión sin re-login

## Out of Scope

Excluido explícitamente. Documentado para evitar scope creep.

| Feature | Reason |
|---------|--------|
| Creación de reseñas por pacientes | En S1 la calificación se muestra/filtra con datos sembrados; capturar reseñas es un CU de otro sprint |
| Agendamiento de citas | No es parte del Sprint 1 |
| Flujo de refresh token | La entidad existe pero queda fuera de S1 |
| Casos de uso de otros sprints (CU-05, CU-06, CU-08+) | Se planearán en sus propios milestones |

## Traceability

Qué fases cubren qué requisitos. Mapa de fase → requisitos para planificación por equipos.

| Requirement | Phase | Status |
|-------------|-------|--------|
| FND-01 | 1 | Pending |
| AUTH-01 | 2 | Pending |
| AUTH-02 | 3 | Pending |
| AUTH-03 | 1 | Pending |
| AUTH-04 | 1 | Pending |
| AUTH-05 | 1 | Pending |
| PROF-01 | 4 | Pending |
| PROF-02 | 4 | Pending |
| PROF-03 | 4 | Pending |
| PROF-04 | 4 | Pending |
| ADMN-01 | 3 | Pending |
| ADMN-02 | 3 | Pending |
| ADMN-03 | 3 | Pending |
| SRCH-01 | 5 | Pending |
| SRCH-02 | 5 | Pending |
| SRCH-03 | 5 | Pending |
| SRCH-04 | 5 | Pending |
| SRCH-05 | 5 | Pending |
| SRCH-06 | 5 | Pending |
| SRCH-07 | 5 | Pending |
| DOC-01 | 6 | Pending |
| DOC-02 | 6 | Pending |
| DOC-03 | 6 | Pending |
| DOC-04 | 6 | Pending |
| DOC-05 | 6 | Pending |

**Coverage:**
- v1 requirements: 25 total
- Mapped to phases: 25 ✓
- Unmapped: 0
- Phase independence: All feature phases (2-6) depend ONLY on Phase 1 ✓

---

*Requirements defined: 2026-06-25*
*Last updated: 2026-06-25 after roadmap creation (vertical slices for parallel teams)*
