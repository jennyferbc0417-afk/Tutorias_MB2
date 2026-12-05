# AU-09: Pruebas por rol (actividad 6.1)

- Preparado: 04/12/2026
- Verificado: (fecha)
- Estado general: verificado

>Realizo pruebas con lo que verifiqué; si no pude comprobar algo, pongo "No verificado".

## Usuarios

| Usuario (guía) | Rol | Campus | ¿Debe poder entrar? | ¿Pudo entrar? |
|---|---|---|---|---|
| estudiante3.isidro | Estudiante | San Isidro | Sí | |
| ana.martinez | Tutor | San Isidro | Sí | |
| admin.pedro | Administrador de campus | San Pedro y San Pablo | Sí | |
| pendiente1.isidro | Cuenta en revisión | San Isidro | Entra a la pantalla "cuenta en revisión" y no puede usar el sistema | |
| rechazada.isidro | Cuenta rechazada | San Isidro | Ve el motivo y puede corregir y reenviar | |
| validador.inactivo.isidro | Validador desactivado | San Isidro | No | |

## Pruebas

| Código | Tipo | Prueba | Usuario | Qué debe pasar | Estado |
|---|---|---|---|---|---|
| F-01 | Funcional | Inicio de sesión correcto e incorrecto | estudiante3.isidro | Con datos correctos entra al menú de estudiante; con contraseña incorrecta muestra error | Hecho |
| F-02 | Funcional | Reservar un horario libre y uno ocupado | estudiante3.isidro, ana.martinez | El libre se reserva y aparece en Mis tutorías; el ocupado avisa que ya no está disponible | Hecho |
| F-03 | Funcional | Cuentas en estados especiales | pendiente1.isidro, rechazada.isidro, validador.inactivo.isidro | Cada una muestra su pantalla; el validador desactivado no entra | Hecho |
| N-01 | No funcional (seguridad) | Un campus no ve datos del otro | admin.pedro | No ve datos de San Isidro | Pendiente |
| N-02 | No funcional (usabilidad) | Mensajes en español y listas vacías | estudiante3.isidro | Errores bajo el campo, en español y de "usted"; lista vacía con mensaje claro | Hecho |
| N-03 | No funcional (compatibilidad) | Pantalla chica, letra grande y modo oscuro | estudiante3.isidro | Se ve bien, sin textos cortados | Hecho |

## Hallazgos

- H-01: (completado)

Estado general: Abierto