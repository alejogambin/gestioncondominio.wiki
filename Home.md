# **Sistema de Gestión de Condominio**

***

## Objetivo general

Diseñar e implementar un sistema de gestión para condominios que permita registrar, administrar y consultar de forma eficiente la información relacionada con las torres, departamentos, estacionamientos, usuarios (propietarios y arrendatarios) y visitas, garantizando trazabilidad, control de acceso y claridad en la propiedad y asignación de recursos.

***

# Módulos funcionales requeridos
## Gestión de torres
- Registro de torres con número identificador y dirección.
- Asociación de departamentos y estacionamientos a cada torre.
## Gestión de departamentos
 - Registro de departamentos con número, piso y cantidad de habitantes.
 - Asociación de cada departamento a una torre.
 - Identificación del propietario (usuario) y del arrendatario (usuario), permitiendo que sean distintos.
 - Validación para evitar que un mismo usuario sea propietario y arrendatario simultáneamente (si aplica).
## Gestión de estacionamientos
 - Registro de estacionamientos con número, tipo (cubierto, descubierto, visita).
 - Asociación de cada estacionamiento a una torre.
 - Identificación del propietario legal del estacionamiento.
 - Asignación temporal de estacionamientos a departamentos (con historial de asignaciones).
 - Control de disponibilidad y uso por visitas.
## Gestión de bodegas (opcional)
 - Registro de bodegas con número y torre asociada.
 - Identificación del propietario.
 - Posible asignación a departamentos.
## Gestión de usuarios
 - Registro de usuarios con RUT, nombre, apellido, correo, contraseña y rol (propietario, arrendatario, administrador, guardia).
 - Validación de unicidad por RUT y correo.
 - Asociación indirecta a departamentos, estacionamientos y visitas según rol.
## Gestión de visitas
 - Registro de visitantes con nombre, RUT, fecha y hora de ingreso/salida.
 - Asociación de cada visita a uno o varios departamentos mediante una tabla intermedia.
 - Registro del estacionamiento utilizado (si aplica).
 - Validación para evitar solapamiento de visitas simultáneas en distintos departamentos (si aplica).
## Gestión de gastos comunes
 - Registro de pagos por departamento, con monto, mes, año y estado de pago.
 - Asociación directa al departamento correspondiente.
