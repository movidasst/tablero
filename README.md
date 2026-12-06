# Movida SST+ Empresas · Tablero corporativo

Portal de lectura privada: https://tablero.movidasst.com/

Gestión administra empresas, contratos, cursos y matrículas; Moodle administra aprendizaje; Tablero informa. La autenticación de clientes utiliza cuentas, accesos y sesiones empresariales en Supabase. El servidor valida la empresa autorizada antes de consultar cualquier dato.

## Identidad
Cada asignación relaciona empresa → contrato → curso empresarial → participante → ID de usuario Moodle. El grupo Moodle pertenece a la línea de contratación y es validado en cada informe en vivo. El listado de participantes de Supabase delimita qué personas se pueden consultar. No se utiliza un grupo como fuente única de identidad.

## Indicadores
- Personas únicas del alcance visible; asignaciones persona × curso; matrículas verificadas por curso y grupo.
- Aprobación: finalización Moodle y calificación de curso igual o superior al criterio comercial vigente.
- Horas aprobadas: duración comercial vigente por curso aprobado (actualmente 4 h). No representan tiempo de conexión.
- Certificado elegible no equivale a certificado emitido.
- Calificaciones faltantes quedan fuera del promedio.
- Informes de 60 asignaciones por página, con filtro de curso empresarial. Los indicadores, ficha individual y exportaciones corresponden al alcance/página visible, no a todo el histórico cuando hay paginación.
- Caché por empresa, curso y página, con actualización manual e invalidación al modificar contrato, curso o participante en Supabase.

La matrícula comercial dispone de 60 días por defecto cuando no hay fecha de cierre explícita. Para repetir un curso ya realizado, utilizar una edición Moodle independiente; los grupos no reinician el historial.

## Operación
Crear empresa, contrato y curso en Gestión, importar participantes, validar y matricular, luego emitir acceso al responsable desde admin.html. El cliente consulta exclusivamente las empresas asignadas. No se deben compartir contraseñas entre empresas.

Pendiente de homologación con una cohorte real: verificar matrícula, grupo, evaluación, asistencia, certificados y expiración. No se crean usuarios de prueba automáticamente en producción.
