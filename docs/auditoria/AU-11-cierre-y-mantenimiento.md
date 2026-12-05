# AU-11: Cierre de pruebas y plan de mantenimiento (actividad 6.3)

- Preparado: 04/12/2026
- Verificado: (fecha)
- Estado general: Pendiente de verificar

>Realizo pruebas con lo que verifiqué; si no pude comprobar algo, pongo "No verificado".

## Usuarios

| Usuario (guía) | Rol | Campus | ¿Debe poder entrar? | ¿Pudo entrar? |
|---|---|---|---|---|
| estudiante3.isidro | Estudiante | San Isidro | Sí | |
| admin.isidro | Administrador de campus | San Isidro | Sí | |

## Pruebas

| Código | Tipo | Prueba | Usuario | Qué debe pasar | Estado |
|---|---|---|---|---|---|
| F-01 | Funcional (regresión) | El inicio de sesión sigue funcionando | estudiante3.isidro, admin.isidro | Funciona igual o mejor que en 6.1 | Hecho |
| F-02 | Funcional | Cerrar sesión con confirmación | estudiante3.isidro | Pide confirmación y no deja volver a una pantalla interna | Hecho |
| F-03 | Funcional | Restablecer los datos de demostración | Encargado del servidor | Existe un procedimiento claro (repetir el DemoSeeder) | Hecho |
| N-01 | No funcional (mantenibilidad) | El plan de mantenimiento cubre lo esencial | Equipo de Documentación | Explica cómo se reportan errores, quién corrige y cómo se publican mejoras | No verificado |
| N-02 | No funcional (trazabilidad) | Todos los errores tienen estado | Testers | Ningún error sin estado (corregido, abierto o no aplica) | No verificado |
| N-03 | No funcional (documentación) | La guía de instalación está vigente | Encargado y Documentación | Las ramas coinciden y la guía interna no está en el repositorio | No verificado |

## Resumen de la auditoría

| Verificación | Resultado |
|---|---|
| AU-09 Pruebas por rol (6.1) | |
| AU-10 Prueba integral (6.2) | |
| AU-11 Cierre (6.3) | |

## Hallazgos

- H-01: (completar)


Estado general: Abierto