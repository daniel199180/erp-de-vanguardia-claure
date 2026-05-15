# ERP Vanguardia Claure

Documento base del proyecto para crear un ERP académico y financiero para la gestión de estudiantes, cursos, pagos, asistencia, sedes y reportes de **Vanguardia Claure**.

---

## 1. Objetivo del proyecto

Crear un sistema ERP web para administrar estudiantes, cursos, inscripciones, pagos, cuotas, asistencia, sedes, docentes, caja diaria, reportes y recordatorios.

El sistema debe ser simple, moderno, minimalista, fácil de usar y preparado para crecer.

---

## 2. Stack tecnológico recomendado

### Frontend

- **Next.js**
- **TypeScript**
- **Tailwind CSS**
- **shadcn/ui**
- **React Hook Form**
- **Zod**
- **TanStack Table**
- **TanStack Query**
- **Modo claro y modo oscuro**
- Diseño responsive para escritorio, tablet y móvil

### Backend / BaaS

- **InsForge**
- **PostgreSQL**
- **Autenticación de usuarios**
- **Base de datos relacional**
- **Storage para comprobantes de pago**
- **Functions / lógica backend**
- **API para consumo desde Next.js**

### Infraestructura sugerida

- Frontend Next.js en Vercel, Easypanel o VPS
- InsForge en cloud o self-hosted
- Base de datos PostgreSQL administrada por InsForge
- Storage para imágenes de comprobantes
- Backups automáticos de base de datos
- Dominio propio para el ERP

---

## 3. Estilo visual del sistema

### Concepto visual

Sistema minimalista, limpio, administrativo y fácil de entender.

Debe sentirse como una herramienta profesional, no como una página de marketing.

### Lineamientos UI

- Interfaz clara
- Sidebar lateral
- Dashboard con tarjetas simples
- Tablas ordenadas
- Formularios cortos y agrupados por secciones
- Botones visibles
- Estados con etiquetas de color
- Modo claro y modo oscuro
- Diseño mobile friendly

### Modos visuales

#### Modo claro

- Fondo principal: blanco o gris muy claro
- Tarjetas: blanco
- Texto principal: oscuro
- Bordes suaves
- Sombras mínimas

#### Modo oscuro

- Fondo principal: gris muy oscuro o negro suave
- Tarjetas: gris oscuro
- Texto principal: blanco suave
- Bordes sutiles
- Contraste cómodo para trabajar de noche

---

## 4. Roles del sistema

El sistema tendrá cuatro roles principales:

1. Administrador
2. Editor
3. Cajero
4. Docente

---

## 5. Permisos por rol

### 5.1 Administrador

Puede hacer todo dentro del sistema.

Permisos:

- Crear, editar y borrar sedes
- Crear, editar y borrar cursos
- Crear, editar y borrar estudiantes
- Crear, editar y borrar inscripciones
- Crear, editar y borrar planes de pago
- Registrar pagos
- Anular pagos
- Ver reportes financieros
- Ver reportes académicos
- Ver cierre de caja diario
- Gestionar usuarios
- Gestionar roles
- Ver historial de cambios
- Configurar recordatorios
- Configurar métodos de pago

---

### 5.2 Editor

Rol enfocado en supervisión académica y reportes de cursos.

Puede:

- Ver sedes
- Ver cursos
- Ver horarios
- Ver estudiantes inscritos
- Ver reporte de cursos
- Ver cuántos estudiantes hay en cada curso
- Ver qué días son los cursos
- Ver estado de los cursos
- Ver reportes académicos

No puede:

- Registrar pagos
- Anular pagos
- Borrar estudiantes
- Borrar cursos
- Modificar caja
- Editar datos financieros
- Crear usuarios
- Eliminar registros importantes

---

### 5.3 Cajero

Rol enfocado en inscripciones, pagos y cierre de caja.

Puede:

- Inscribir estudiantes
- Registrar pagos
- Ver cursos
- Ver estudiantes
- Ver estudiantes dentro de un curso
- Ver cuotas pendientes de un estudiante
- Generar cierre de caja diario
- Ver pagos registrados por él mismo

No puede:

- Borrar pagos
- Borrar estudiantes
- Borrar cursos
- Crear sedes
- Editar planes de pago sin autorización
- Ver reportes financieros globales si no se le da permiso
- Modificar pagos cerrados

---

### 5.4 Docente

Rol enfocado en cursos y asistencia.

Puede:

- Ver sus cursos asignados
- Ver estudiantes dentro de sus cursos
- Tomar asistencia
- Ver asistencia de sus cursos

No puede:

- Registrar pagos
- Ver caja
- Ver reportes financieros
- Editar estudiantes
- Crear cursos
- Modificar planes de pago

---

## 6. Módulos principales del ERP

### 6.1 Dashboard

Panel principal con resumen rápido.

Debe mostrar según rol:

#### Administrador

- Total estudiantes activos
- Cursos en inscripciones
- Cursos en clases
- Pagos del día
- Cuotas vencidas
- Deudores
- Cierre de caja pendiente
- Recordatorios pendientes

#### Editor

- Cursos activos
- Cursos por sede
- Estudiantes por curso
- Días y horarios de cursos
- Cursos concluidos

#### Cajero

- Pagos del día
- Inscripciones del día
- Cuotas pendientes
- Caja del día

#### Docente

- Mis cursos
- Clases de hoy
- Estudiantes por curso
- Asistencias pendientes

---

### 6.2 Sedes

El sistema manejará cuatro sedes iniciales:

- Santa Cruz
- Cochabamba
- La Paz
- Online

Campos de sede:

- ID
- Nombre
- Ciudad
- Dirección
- Estado
- Fecha de creación
- Fecha de actualización

Estados:

- Activa
- Inactiva

---

### 6.3 Cursos

Los cursos estarán asociados a una sede y a un docente.

Campos del curso:

- ID del curso
- Nombre del curso
- Días del curso
- Docente asignado
- Fecha de inicio
- Fecha final
- Duración del curso
- Sede
- Estado del curso
- Descripción
- Fecha de creación
- Fecha de actualización

Estados del curso:

- Inscripciones
- En clases
- Concluido
- Cerrado
- Cancelado

Notas:

- No se manejará cupo máximo en esta primera versión.
- No se manejarán grupos ni paralelos en esta primera versión.
- Un curso puede tener más de un horario.
- Un curso puede tener más de un plan de pago.

---

### 6.4 Horarios de curso

Un curso puede tener uno o más horarios.

Ejemplo:

- Lunes, miércoles y viernes de 15:00 a 17:00
- Sábado de 09:00 a 13:00

Campos:

- ID
- Curso
- Día de la semana
- Hora de inicio
- Hora final
- Aula
- Fecha de creación
- Fecha de actualización

---

### 6.5 Estudiantes

El estudiante tendrá solo sus datos personales.

No se debe amarrar directamente al curso dentro de la tabla estudiantes, porque un estudiante puede inscribirse a más de un curso en el futuro.

Campos del estudiante:

- ID
- Código de estudiante
- Nombre completo
- Carnet de identidad
- Teléfono
- Edad
- Correo electrónico
- Contacto de emergencia
- Número de emergencia
- Fecha de creación
- Fecha de actualización

---

### 6.6 Inscripciones / Matrículas

La inscripción conecta:

- Estudiante
- Curso
- Sede
- Plan de pago
- Estado del estudiante dentro de ese curso

Esta es una de las tablas centrales del sistema.

Campos:

- ID de inscripción
- Estudiante
- Curso
- Sede
- Plan de pago
- Fecha de inscripción
- Estado
- Tipo de inscripción
- Usuario que registró la inscripción
- Observaciones
- Fecha de creación
- Fecha de actualización

Estados de inscripción:

- Activo mensual
- Activo al contado
- Pendiente de pago
- Abandono
- Congelado
- Finalizado
- Archivado

Tipos de inscripción:

- Mensual
- Contado
- Beca
- Descuento

---

### 6.7 Planes de pago

Un curso puede tener más de un plan de pago.

Ejemplo:

- Plan mensual
- Plan al contado
- Plan promocional
- Plan beca parcial

Campos del plan:

- ID
- Curso
- Nombre del plan
- Descripción
- Monto total
- Descuento
- Monto final
- Estado
- Fecha de creación
- Fecha de actualización

Estados:

- Activo
- Inactivo
- Archivado

---

### 6.8 Cuotas del plan

Las cuotas del plan son el modelo base que se usará para generar automáticamente las cuotas del estudiante.

Ejemplo:

Plan mensual:

- Inscripción: 200 Bs
- Cuota 1: 350 Bs
- Cuota 2: 350 Bs
- Cuota 3: 350 Bs
- Cuota 4: 350 Bs

Campos:

- ID
- Plan de pago
- Nombre de la cuota
- Número de cuota
- Monto
- Días después de la inscripción
- Tipo de vencimiento
- Fecha de creación
- Fecha de actualización

---

### 6.9 Cuotas generadas por estudiante

Cuando un estudiante se inscribe, el sistema genera automáticamente sus cuotas según el plan elegido.

Campos:

- ID
- Inscripción
- Estudiante
- Curso
- Plan de pago
- Nombre de la cuota
- Número de cuota
- Monto original
- Descuento
- Monto final
- Monto pagado
- Saldo pendiente
- Fecha de vencimiento
- Estado
- Fecha de creación
- Fecha de actualización

Estados:

- Pendiente
- Parcial
- Pagado
- Vencido
- Anulado

Reglas:

- Si el estudiante paga completo, la cuota queda como pagada.
- Si paga una parte, la cuota queda como parcial.
- Si llega la fecha de vencimiento y no pagó, la cuota queda como vencida.
- Si el administrador anula una cuota, queda como anulada.
- No se deben borrar cuotas con historial financiero.

---

### 6.10 Pagos

Los pagos se registran contra cuotas, no solamente contra estudiantes.

Campos:

- ID
- Estudiante
- Inscripción
- Curso
- Sede
- Cajero
- Fecha de pago
- Monto pagado
- Método de pago
- Código de referencia
- Imagen del comprobante
- Observaciones
- Estado
- Fecha de creación
- Fecha de actualización

Métodos de pago:

- Efectivo
- QR
- Transferencia
- Tarjeta
- Otro

Estados:

- Validado
- Pendiente
- Anulado

Reglas:

- Un pago puede cubrir una cuota.
- Un pago puede cubrir parte de una cuota.
- Un pago puede cubrir varias cuotas.
- Un pago anulado no debe eliminarse.
- Un pago anulado debe guardar motivo y usuario responsable.

---

### 6.11 Aplicación de pagos a cuotas

Se necesita una tabla intermedia para conectar pagos con cuotas.

Esto permite que un pago pueda pagar una o varias cuotas.

Campos:

- ID
- Pago
- Cuota generada del estudiante
- Monto aplicado
- Fecha de creación
- Fecha de actualización

---

### 6.12 Asistencia

La asistencia debe registrarse por clase, no de forma suelta.

Primero se crea o abre una clase del día y luego se marca asistencia por estudiante.

---

### 6.13 Sesiones de clase

Campos:

- ID
- Curso
- Docente
- Fecha de la clase
- Tema
- Observaciones
- Estado
- Fecha de creación
- Fecha de actualización

Estados:

- Programada
- Realizada
- Cancelada
- Reprogramada

---

### 6.14 Registro de asistencia

Campos:

- ID
- Sesión de clase
- Estudiante
- Inscripción
- Estado de asistencia
- Observaciones
- Usuario que registró
- Fecha de creación
- Fecha de actualización

Estados:

- Presente
- Falta
- Tarde
- Justificado

---

### 6.15 Cierre de caja diario

El sistema debe generar un reporte diario del día en curso.

El cierre de caja se calcula desde los pagos registrados en la fecha actual, filtrados por sede y cajero.

Campos:

- ID
- Sede
- Cajero
- Fecha de cierre
- Total efectivo
- Total QR
- Total transferencia
- Total tarjeta
- Total otro
- Total general
- Cantidad de pagos
- Estado
- Observaciones
- Fecha de creación
- Fecha de actualización

Estados:

- Abierto
- Cerrado
- Revisado

Reglas:

- El cajero puede generar el cierre de su caja del día.
- El administrador puede revisar cierres.
- Un cierre revisado no debería modificarse sin autorización.
- Los pagos anulados no deben sumar en el cierre.
- Debe existir un resumen por método de pago.

---

### 6.16 Reportes

Reportes académicos:

- Estudiantes por curso
- Estudiantes por sede
- Cursos por docente
- Cursos por estado
- Horarios por curso
- Asistencia por curso
- Asistencia por estudiante
- Alumnos con muchas faltas
- Alumnos activos
- Alumnos abandonados
- Alumnos congelados
- Alumnos archivados

Reportes financieros:

- Pagos del día
- Pagos por sede
- Pagos por cajero
- Pagos por método
- Deudores por curso
- Deudores por sede
- Cuotas vencidas
- Cuotas por vencer
- Ingresos mensuales
- Cierre de caja diario

Reporte especial para editor:

- Curso
- Sede
- Docente
- Días del curso
- Horarios
- Cantidad de estudiantes
- Estado del curso
- Fecha de inicio
- Fecha final

---

### 6.17 Recordatorios y notificaciones

El sistema debe quedar preparado para recordatorios.

Tipos de recordatorio:

- Cuota por vencer
- Cuota vencida
- Inicio de curso
- Inasistencia
- Seguimiento por abandono
- Recordatorio manual

Canales:

- WhatsApp
- Email
- SMS
- Manual

Estados:

- Pendiente
- Enviado
- Fallido
- Cancelado

Campos:

- ID
- Estudiante
- Inscripción
- Cuota
- Tipo de recordatorio
- Canal
- Fecha programada
- Fecha enviada
- Estado
- Mensaje
- Fecha de creación
- Fecha de actualización

Reglas:

- Si una cuota está por vencer, se puede crear recordatorio.
- Si una cuota venció, se puede crear recordatorio automático.
- Si un estudiante falta varias veces, se puede crear recordatorio de seguimiento.
- La integración real con WhatsApp puede quedar para una fase posterior.

---

### 6.18 Historial de cambios

El sistema debe registrar cambios importantes.

Campos:

- ID
- Usuario
- Acción
- Módulo
- ID del registro afectado
- Datos anteriores
- Datos nuevos
- IP
- Fecha de creación

Acciones importantes:

- Crear estudiante
- Editar estudiante
- Crear inscripción
- Editar inscripción
- Crear pago
- Anular pago
- Crear curso
- Editar curso
- Crear plan de pago
- Editar plan de pago
- Tomar asistencia
- Cerrar caja
- Revisar caja

Regla principal:

- En módulos financieros no se debe borrar información importante.
- Se debe anular y dejar historial.

---

## 7. Arquitectura de base de datos

### Tablas principales

```txt
users
branches
courses
course_schedules
students
enrollments
payment_plans
payment_plan_installments
student_installments
payments
payment_allocations
class_sessions
attendance_records
cash_closures
reminders
audit_logs
```

---

## 8. Modelo relacional resumido

```txt
users
 ├── courses.teacher_id
 ├── payments.cashier_user_id
 ├── enrollments.registered_by_user_id
 ├── attendance_records.registered_by_user_id
 └── audit_logs.user_id

branches
 ├── courses.branch_id
 ├── enrollments.branch_id
 ├── payments.branch_id
 └── cash_closures.branch_id

courses
 ├── course_schedules.course_id
 ├── payment_plans.course_id
 ├── enrollments.course_id
 ├── student_installments.course_id
 ├── payments.course_id
 └── class_sessions.course_id

students
 ├── enrollments.student_id
 ├── student_installments.student_id
 ├── payments.student_id
 ├── attendance_records.student_id
 └── reminders.student_id

payment_plans
 ├── payment_plan_installments.payment_plan_id
 ├── enrollments.payment_plan_id
 └── student_installments.payment_plan_id

enrollments
 ├── student_installments.enrollment_id
 ├── payments.enrollment_id
 ├── attendance_records.enrollment_id
 └── reminders.enrollment_id

payments
 └── payment_allocations.payment_id

student_installments
 ├── payment_allocations.student_installment_id
 └── reminders.student_installment_id

class_sessions
 └── attendance_records.class_session_id
```

---

## 9. Flujo de inscripción

1. Cajero busca al estudiante.
2. Si no existe, lo crea.
3. Selecciona sede.
4. Selecciona curso.
5. Selecciona plan de pago.
6. Crea inscripción.
7. El sistema genera automáticamente las cuotas del estudiante.
8. El estudiante queda con estado inicial.
9. Se puede registrar el primer pago.
10. Se guarda historial de la acción.

---

## 10. Flujo de generación automática de cuotas

Cuando se crea una inscripción:

1. El sistema lee el plan de pago seleccionado.
2. Obtiene las cuotas modelo del plan.
3. Crea las cuotas individuales en `student_installments`.
4. Calcula fechas de vencimiento según la fecha de inscripción.
5. Define saldo pendiente.
6. Marca cada cuota como pendiente.
7. Si hay descuento, lo aplica.
8. Si es pago al contado, genera la cuota correspondiente.

---

## 11. Flujo de pago

1. Cajero abre el perfil del estudiante.
2. Selecciona la inscripción activa.
3. Ve cuotas pendientes, parciales o vencidas.
4. Selecciona una o varias cuotas.
5. Ingresa monto pagado.
6. Selecciona método de pago.
7. Adjunta comprobante si corresponde.
8. El sistema crea el pago.
9. El sistema aplica el pago a las cuotas.
10. El sistema actualiza saldos.
11. El pago entra al cierre de caja del día.
12. Se registra historial.

---

## 12. Flujo de asistencia

1. Docente entra a “Mis cursos”.
2. Selecciona un curso.
3. Crea o abre la clase del día.
4. El sistema muestra estudiantes inscritos.
5. El docente marca asistencia.
6. Guarda la lista.
7. El sistema registra quién tomó asistencia.
8. Se puede generar alerta si hay muchas faltas.

---

## 13. Flujo de cierre de caja

1. Cajero entra a cierre de caja.
2. El sistema muestra pagos del día.
3. El sistema agrupa por método de pago.
4. Cajero revisa montos.
5. Cajero genera cierre.
6. El cierre queda en estado cerrado.
7. Administrador revisa.
8. Administrador marca como revisado.

---

## 14. Pestañas del sistema

### Administrador

- Dashboard
- Sedes
- Cursos
- Horarios
- Estudiantes
- Inscripciones
- Planes de pago
- Cuotas
- Pagos
- Asistencia
- Cierre de caja
- Reportes
- Recordatorios
- Usuarios
- Historial
- Configuración

### Editor

- Dashboard
- Cursos
- Horarios
- Estudiantes
- Reportes académicos

### Cajero

- Dashboard
- Cursos
- Estudiantes
- Inscripciones
- Pagos
- Cuotas pendientes
- Cierre de caja

### Docente

- Dashboard
- Mis cursos
- Estudiantes
- Asistencia

---

## 15. Fases del proyecto

---

# Fase 1 — Base del sistema y autenticación

## Objetivo

Crear la estructura inicial del ERP con autenticación, roles, layout principal y conexión con InsForge.

## Incluye

- Configuración del proyecto Next.js
- Configuración de TypeScript
- Configuración de Tailwind CSS
- Configuración de shadcn/ui
- Configuración de modo claro y modo oscuro
- Login
- Logout
- Protección de rutas
- Creación de roles:
  - Administrador
  - Editor
  - Cajero
  - Docente
- Layout principal con sidebar
- Dashboard base por rol
- Conexión a InsForge
- Configuración inicial de base de datos

## Resultado esperado

Sistema con login funcional, roles definidos y estructura visual base.

---

# Fase 2 — Sedes, usuarios y cursos

## Objetivo

Crear la administración inicial académica.

## Incluye

- CRUD de sedes
- CRUD de usuarios
- Asignación de roles
- CRUD de cursos
- Asignación de docente a curso
- Asignación de sede a curso
- Estados de curso
- Horarios de curso
- Vista de cursos para editor
- Vista de cursos para docente
- Vista de cursos para cajero

## Resultado esperado

Administrador puede crear sedes, usuarios y cursos. Docente puede ver sus cursos. Editor puede ver reportes básicos de cursos.

---

# Fase 3 — Estudiantes e inscripciones

## Objetivo

Gestionar estudiantes e inscripciones a cursos.

## Incluye

- CRUD de estudiantes
- Búsqueda de estudiantes
- Ficha del estudiante
- Crear inscripción
- Asociar estudiante a curso
- Asociar inscripción a sede
- Asociar inscripción a plan de pago
- Estado de inscripción
- Historial de inscripciones por estudiante
- Vista de estudiantes por curso
- Vista de estudiantes por sede

## Resultado esperado

Cajero puede inscribir estudiantes a cursos. Administrador puede ver todo el historial académico del estudiante.

---

# Fase 4 — Planes de pago y cuotas

## Objetivo

Crear planes de pago por curso y generar cuotas automáticas por estudiante.

## Incluye

- CRUD de planes de pago
- Crear varias cuotas por plan
- Descuentos por plan
- Descuentos individuales
- Becas
- Pagos al contado
- Pagos mensuales
- Generación automática de cuotas al crear inscripción
- Estados de cuota:
  - Pendiente
  - Parcial
  - Pagado
  - Vencido
  - Anulado
- Vista de cuotas por estudiante
- Vista de cuotas por curso
- Vista de cuotas vencidas

## Resultado esperado

Cada estudiante inscrito tiene su propio calendario de cuotas generado automáticamente.

---

# Fase 5 — Pagos y caja diaria

## Objetivo

Registrar pagos y controlar el cierre de caja diario.

## Incluye

- Registro de pagos
- Pago por cuota
- Pago parcial
- Pago de varias cuotas
- Métodos de pago:
  - Efectivo
  - QR
  - Transferencia
  - Tarjeta
  - Otro
- Subida de comprobante
- Anulación de pagos
- Motivo de anulación
- Pagos por cajero
- Pagos por sede
- Cierre de caja diario
- Reporte de caja del día en curso
- Estado de cierre:
  - Abierto
  - Cerrado
  - Revisado

## Resultado esperado

Cajero puede registrar pagos y generar cierre de caja diario. Administrador puede revisar caja.

---

# Fase 6 — Asistencia

## Objetivo

Permitir que los docentes tomen asistencia por clase.

## Incluye

- Crear sesión de clase
- Ver clase del día
- Listar estudiantes inscritos
- Marcar asistencia:
  - Presente
  - Falta
  - Tarde
  - Justificado
- Observaciones de asistencia
- Historial de asistencia por estudiante
- Historial de asistencia por curso
- Reporte de faltas

## Resultado esperado

Docente puede tomar lista de asistencia de sus estudiantes.

---

# Fase 7 — Reportes

## Objetivo

Crear reportes académicos y financieros.

## Incluye

### Reportes académicos

- Estudiantes por curso
- Estudiantes por sede
- Cursos por docente
- Cursos por estado
- Horarios por curso
- Asistencia por curso
- Asistencia por estudiante
- Alumnos con muchas faltas
- Alumnos activos
- Alumnos abandonados
- Alumnos congelados
- Alumnos archivados

### Reportes financieros

- Pagos del día
- Pagos por sede
- Pagos por cajero
- Pagos por método
- Deudores por curso
- Deudores por sede
- Cuotas vencidas
- Cuotas por vencer
- Ingresos mensuales
- Cierre de caja diario

### Reporte para editor

- Curso
- Sede
- Docente
- Días del curso
- Horarios
- Cantidad de estudiantes
- Estado del curso
- Fecha de inicio
- Fecha final

## Resultado esperado

Administrador y editor pueden tomar decisiones con datos claros.

---

# Fase 8 — Recordatorios y notificaciones

## Objetivo

Preparar el sistema para automatizar recordatorios.

## Incluye

- Recordatorios de cuotas por vencer
- Recordatorios de cuotas vencidas
- Recordatorio de inicio de curso
- Recordatorio por inasistencia
- Seguimiento de abandono
- Estado de recordatorio
- Historial de mensajes
- Canal manual
- Preparación para WhatsApp
- Preparación para email
- Preparación para SMS

## Resultado esperado

El sistema puede detectar deudas, vencimientos e inasistencias para generar recordatorios.

---

# Fase 9 — Auditoría, seguridad y ajustes finales

## Objetivo

Asegurar control, trazabilidad y estabilidad del ERP.

## Incluye

- Historial de cambios
- Registro de acciones críticas
- Control de permisos fino
- Validaciones
- Seguridad por rol
- Backups
- Revisión de datos sensibles
- Optimización de consultas
- Pruebas de flujo completo
- Corrección de errores
- Preparación para producción

## Resultado esperado

Sistema listo para uso real dentro de Vanguardia Claure.

---

## 16. MVP recomendado

Para no construir demasiado de golpe, el MVP debería incluir solo lo esencial.

### MVP mínimo

- Login
- Roles
- Sedes
- Cursos
- Horarios
- Estudiantes
- Inscripciones
- Planes de pago
- Cuotas automáticas
- Registro de pagos
- Cierre de caja diario
- Asistencia básica
- Reporte de deudores
- Reporte de estudiantes por curso

### No meter en el MVP todavía

- WhatsApp automático
- QR integrado
- SMS
- Analítica avanzada
- Exportaciones complejas
- App móvil
- Control de cupos
- Grupos/paralelos

---

## 17. Prioridad real de desarrollo

Orden recomendado:

1. Autenticación y roles
2. Sedes
3. Cursos
4. Horarios
5. Estudiantes
6. Inscripciones
7. Planes de pago
8. Cuotas automáticas
9. Pagos
10. Cierre de caja
11. Asistencia
12. Reportes
13. Recordatorios
14. Auditoría

---

## 18. Reglas importantes del sistema

- No borrar pagos: se deben anular.
- No borrar cuotas con historial: se deben anular.
- No guardar curso directamente en estudiante: usar inscripción.
- Todo pago debe asociarse a una inscripción.
- Todo pago debe aplicarse a una o varias cuotas.
- Todo cierre de caja debe calcularse desde pagos válidos.
- Todo docente solo debe ver sus cursos.
- Todo cajero solo debe registrar pagos, no alterar planes sin permiso.
- El editor debe ver reportes académicos, no datos financieros sensibles.
- Todo cambio importante debe ir al historial.
- El sistema debe funcionar bien en modo claro y modo oscuro.

---

## 19. Estructura sugerida de carpetas en Next.js

```txt
src/
 ├── app/
 │   ├── dashboard/
 │   ├── sedes/
 │   ├── cursos/
 │   ├── estudiantes/
 │   ├── inscripciones/
 │   ├── pagos/
 │   ├── asistencia/
 │   ├── caja/
 │   ├── reportes/
 │   ├── recordatorios/
 │   ├── usuarios/
 │   └── configuracion/
 │
 ├── components/
 │   ├── layout/
 │   ├── forms/
 │   ├── tables/
 │   ├── dashboard/
 │   └── ui/
 │
 ├── lib/
 │   ├── insforge/
 │   ├── auth/
 │   ├── permissions/
 │   ├── validations/
 │   └── utils/
 │
 ├── modules/
 │   ├── branches/
 │   ├── courses/
 │   ├── students/
 │   ├── enrollments/
 │   ├── payments/
 │   ├── attendance/
 │   ├── reports/
 │   └── reminders/
 │
 └── types/
```

---

## 20. Diseño de navegación

### Sidebar principal

```txt
Dashboard
Sedes
Cursos
Horarios
Estudiantes
Inscripciones
Pagos
Cuotas pendientes
Asistencia
Cierre de caja
Reportes
Recordatorios
Usuarios
Historial
Configuración
```

La navegación debe cambiar según el rol del usuario.

---

## 21. Pantallas clave

### Pantalla de cursos

Debe mostrar:

- Curso
- Sede
- Docente
- Días
- Horario
- Fecha de inicio
- Fecha final
- Estado
- Cantidad de estudiantes

### Pantalla de estudiante

Debe mostrar:

- Datos personales
- Inscripciones
- Curso actual
- Estado
- Cuotas
- Pagos
- Asistencia
- Recordatorios
- Observaciones

### Pantalla de pagos

Debe mostrar:

- Estudiante
- Curso
- Cuotas pendientes
- Monto a pagar
- Método de pago
- Comprobante
- Observación

### Pantalla de asistencia

Debe mostrar:

- Curso
- Fecha de clase
- Docente
- Lista de estudiantes
- Estado de asistencia
- Observaciones

### Pantalla de cierre de caja

Debe mostrar:

- Fecha actual
- Cajero
- Sede
- Total efectivo
- Total QR
- Total transferencia
- Total tarjeta
- Total general
- Lista de pagos del día
- Botón cerrar caja

---

## 22. Indicadores del dashboard

### Académicos

- Total estudiantes activos
- Cursos en inscripciones
- Cursos en clases
- Cursos concluidos
- Estudiantes por sede
- Estudiantes por curso
- Asistencia del día

### Financieros

- Pagos del día
- Total cobrado hoy
- Cuotas vencidas
- Cuotas por vencer
- Deudores por curso
- Deudores por sede
- Caja pendiente de cierre

---

## 23. Integraciones futuras

### QR

Más adelante se podrá integrar QR para pagos.

El sistema ya debe estar preparado con:

- Método de pago QR
- Código de referencia
- Imagen de comprobante
- Estado pendiente/validado
- Relación con pago y cuota

### WhatsApp

Más adelante se podrá integrar WhatsApp para:

- Recordatorio de cuotas
- Avisos de inicio de curso
- Seguimiento a inasistencias
- Seguimiento a estudiantes congelados o abandonados

### GHL / CRM

Posible integración futura:

- Enviar estudiantes nuevos al CRM
- Crear oportunidades
- Automatizar seguimientos
- Enviar mensajes por etapa del estudiante

---

## 24. Entregables del proyecto

### Entregables técnicos

- Proyecto Next.js
- Conexión con InsForge
- Base de datos PostgreSQL
- Esquema de tablas
- Autenticación
- Roles y permisos
- Componentes UI
- Formularios
- Tablas
- Dashboards
- Módulos funcionales
- Reportes
- Documentación básica

### Entregables funcionales

- Gestión de sedes
- Gestión de cursos
- Gestión de estudiantes
- Gestión de inscripciones
- Gestión de pagos
- Gestión de cuotas
- Gestión de asistencia
- Cierre de caja
- Reportes
- Recordatorios
- Historial de cambios

---

## 25. Resumen final

El ERP de Vanguardia Claure debe construirse alrededor de estas entidades clave:

```txt
Estudiantes
Inscripciones
Cursos
Planes de pago
Cuotas
Pagos
Asistencia
Caja
Reportes
```

La tabla más importante será:

```txt
enrollments
```

Porque conecta:

```txt
estudiante + curso + sede + plan de pago + estado
```

La segunda tabla más importante será:

```txt
student_installments
```

Porque permite saber:

```txt
quién debe
cuánto debe
qué cuota venció
quién está al día
quién tiene pago parcial
quién tiene descuento
```

La tercera tabla más delicada será:

```txt
payments
```

Porque desde ahí se controla:

```txt
ingresos
caja diaria
pagos por cajero
pagos por sede
reportes financieros
auditoría
```

El proyecto debe iniciar simple, con MVP claro, y después crecer hacia automatizaciones, QR, WhatsApp y CRM.
