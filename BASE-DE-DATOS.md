# Estructura de Tablas del Sistema de Condominio

## 🧑‍💼 Tabla `user`
Representa a los usuarios del sistema (propietarios, arrendatarios, administradores).

- `id_user`: Identificador único.
- `rut`, `correo`: Campos únicos.
- `nombre`, `apellido`, `contraseña`, `rol`: Datos personales y de acceso.
- `created_at`, `updated_at`: Timestamps de auditoría.

## 🏢 Tabla `departamento`
Define los departamentos dentro de las torres.

- `id_departamento`: Identificador único.
- `piso`, `num_departamento`, `num_habitantes`: Datos físicos.
- `id_arrendatario`, `id_propietario`: FK a `user`.
- `id_torre`: FK a `torre`.

## 🏬 Tabla `torre`
Representa cada torre del condominio.

- `id_torre`: Identificador único.
- `nombre`, `num_torre`, `direccion`: Datos descriptivos.

## 🚗 Tabla `estacionamiento`
Registra los estacionamientos disponibles.

- `id_estacionamiento`: Identificador único.
- `num_estacionamiento`, `tipo`: Datos físicos y tipo (cubierto, descubierto, visita).
- `id_torre`: FK a `torre`.
- `id_propietario`: FK a `user`.

## 📦 Tabla `bodega`
Define las bodegas asociadas a torres y propietarios.

- `id_bodega`: Identificador único.
- `num_bodega`: Número de bodega.
- `id_torre`: FK a `torre`.
- `id_propietario`: FK a `user`.

## 💸 Tabla `gastos_comunes`
Registra pagos mensuales por departamento.

- `id_gastos_comunes`: Identificador único.
- `valor`, `fecha_pago`, `mes`: Información del pago.
- `id_departamento`: FK a `departamento`.
- `num_departamento`, `torre`: Datos redundantes para trazabilidad.

## 🧑‍🦰 Tabla `visitas`
Registra cada visita al condominio.

- `id_visitas`: Identificador único.
- `rut`, `nombre`: Datos del visitante.
- `fecha_ingreso`, `fecha_salida`: Timestamps de entrada/salida.

## 📜 Tabla `historial_visitas`
Relaciona visitas con departamentos y estacionamientos usados.

- `id_historial_visitas`: Identificador único.
- `id_visita`: FK a `visitas`.
- `id_departamento`: FK a `departamento`.
- `id_estacionamiento`: FK a `estacionamiento`.

---

## 🔗 Relaciones Clave

- **Usuarios** pueden ser propietarios o arrendatarios en `departamento`, `estacionamiento`, `bodega`.
- **Torres** agrupan `departamento`, `estacionamiento`, `bodega`.
- **Visitas** se vinculan a departamentos y estacionamientos mediante `historial_visitas`.
- **Gastos comunes** están ligados a departamentos, con redundancia de torre y número para trazabilidad.
## MODELO ENTIDAD RELACION
<img width="1475" height="793" alt="image" src="https://github.com/user-attachments/assets/192d331d-93f5-4907-8603-b050b25dd4f3" />
