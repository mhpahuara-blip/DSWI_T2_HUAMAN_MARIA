# DSWI_T2_HUAMAN_MARIA

**Alumna:** Maria Huaman Pahuara
**Código:** i202501591

Curso 4698 – Desarrollo de Servicios Web I · Profesor: Luis Angel Salvatierra Aquino
Semestre 202653 ·  Clase T5FO ·

Evaluación T2. Aplicación ASP.NET Core (.NET 10) con MVC + Web API, Entity Framework Core 10 y SQL Server.
No se usan procedimientos almacenados.

## Checklist de la evaluación

### Requisitos generales

- [x] Proyecto creado en Visual Studio con .NET 10 (`net10.0`, Visual Studio 2026).
- [x] Modelo de datos obtenido con Scaffold: entidades en `Models/` y contexto en `Data/`.
- [x] Sin procedimientos almacenados: todo se resuelve con Entity Framework Core.
- [x] Pantallazos del funcionamiento adjuntos en el documento Word.

### Pregunta 01 – Registro de estudiantes y asignación de cursos

- [x] Tablas relacionadas creadas con Scaffold (`Students`, `Courses`, `StudentCourses`).
- [x] Interfaces y clases registradas en `Program.cs` con inyección de dependencias.
- [x] Insertar un registro en `Students` con nombre, fecha de nacimiento y correo electrónico.
- [x] Insertar varios registros en `StudentCourses` para asociar al estudiante con los cursos elegidos.
- [x] Transacción: si falla cualquiera de las dos inserciones no se guarda nada
  (`BeginTransactionAsync`, `CommitAsync`, `RollbackAsync`).
- [x] Validaciones: correo electrónico único, fecha de nacimiento válida y al menos un curso.

### Pregunta 02 – Web API de cursos

- [x] Obtener la lista de todos los cursos – `GET /api/courses` → 200.
- [x] Obtener un curso específico por su Id – `GET /api/courses/{id}` → 200 / 404.
- [x] Crear un nuevo curso – `POST /api/courses` → 201.
- [x] Actualizar un curso existente – `PUT /api/courses/{id}` → 204 / 404.
- [x] Validación de los datos de entrada → 400 con los mensajes por campo.
