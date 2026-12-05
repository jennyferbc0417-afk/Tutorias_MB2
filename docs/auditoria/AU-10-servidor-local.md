# AU-10: Prueba integral en el servidor local (actividad 6.2)

- Preparado: 04/12/2026
- Verificado: (fecha)
- Estado general: verificado

>Realizo pruebas con lo que verifiqué; si no pude comprobar algo, pongo "No verificado".

## Usuarios

| Usuario (guía) | Rol | Campus | ¿Debe poder entrar? | ¿Pudo entrar? |
|---|---|---|---|---|
| estudiante3.isidro | Estudiante | San Isidro | Sí | |
| ana.martinez | Tutor | San Isidro | Sí | |
| estudiante2.isidro | Estudiante | San Isidro | Sí | |
| estudiante1.isidro | Estudiante (postulación en revisión) | San Isidro | Sí | |
| admin.isidro | Administrador de campus | San Isidro | Sí | |

## Pruebas

| Código | Tipo | Prueba | Usuario | Qué debe pasar | Estado |
|---|---|---|---|---|---|
| F-01 | Funcional | La reserva se ve en el estudiante y en el tutor | estudiante3.isidro, ana.martinez | La misma tutoría aparece en las dos agendas | Hecho|
| F-02 | Funcional | Confirmar asistencia y calificar | estudiante2.isidro, admin.isidro | La asistencia queda confirmada y el administrador ve la evaluación | Hecho |
| F-03 | Funcional | Aprobar una postulación a tutor | estudiante1.isidro, admin.isidro | Ve las opciones de tutor y queda en la bitácora (cambia datos de demostración) | Hecho |
| N-01 | No funcional (disponibilidad) | El servidor responde y la app conecta | Cuenta de estudiante | La página /up responde, la app conecta y las fotos cargan |  Hecho |
| N-02 | No funcional (seguridad) | Configuración segura del servidor | Encargado del servidor | APP_DEBUG en false, contraseña del administrador cambiada y respaldo de la base |  Hecho |
| N-03 | No funcional (procesos) | Tareas programadas y correo | Encargado del servidor | Existen schedule:run y queue:work, y el código llega al correo |Hecho|

## Hallazgos

- H-01: (completado)

Estado general: Abierto