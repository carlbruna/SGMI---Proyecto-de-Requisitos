# SGMI---Proyecto-de-Requisitos
# Sistema de Gestión y Mantención de Activos Industriales — Manufacturas Andina S.A.

Aplicación web y móvil diseñada para centralizar el inventario de maquinaria industrial, estandarizar la trazabilidad de mantenciones (correctivas y preventivas), vincular el consumo de repuestos de bodega y gestionar el control de acceso del personal operativo y administrativo de **Manufacturas Andina S.A.** (planta de fabricación de envases plásticos).

---

## 1. Contexto y Problemática Resuelta

En la operación industrial de **Manufacturas Andina S.A.** (extrusoras, inyectoras, compresores, cintas transportadoras, moldes, montacargas y calderas), la información histórica se encontraba dispersa entre planillas Excel, bitácoras en papel y mensajería informal. Este sistema aborda los siguientes desafíos críticos del entorno de planta:

* **Identificación única de activos:** Estandarización del catálogo de equipos para evitar duplicidades o ambigüedad por apodos o ubicaciones.
* **Historial consolidado por equipo:** Registro unificado de fallas, tiempos de detención (MTTR), intervenciones realizadas y traspasos entre turnos.
* **Trazabilidad de repuestos e insumos:** Vinculación directa entre las órdenes de trabajo de mantenimiento y los despachos realizados por bodega.
* **Operación en terreno y conectividad intermitente:** Flujo pensado para dispositivos móviles en planta, tolerante a zonas con baja o intermitente conexión a Internet y condiciones industriales exigentes.
* **Control de acceso centralizado:** Administración formal de usuarios mediante RUT chileno y asignación de un rol único por perfil.

---

## 2. Roles y Control de Acceso (RBAC)

El sistema implementa una regla estricta de **un único rol asignado por perfil de usuario**. Cada rol responde a las responsabilidades operativas de la planta y la administración TI:

| Rol | Responsabilidades en el Sistema |
| :--- | :--- |
| **Administrador Informático** | Único rol autorizado para registrar empleados mediante su RUT chileno (validado con algoritmo Módulo 11), asignar o cambiar el rol único de cada perfil, activar/desactivar cuentas y auditar cambios de acceso. No realiza operaciones de bodega ni aprobaciones de planta. |
| **Técnico** | Inspecciona equipos en terreno, registra hallazgos y fallas, consulta historiales/manuales, ejecuta mantenciones correctivas y preventivas, registra tiempos de intervención y solicita repuestos. |
| **Supervisor** | Coordina y prioriza órdenes de trabajo según criticidad operacional, asigna intervenciones a los técnicos, monitorea equipos detenidos y verifica el avance entre turnos. |
| **Personal de bodega** | Gestiona el inventario de repuestos e insumos (rodamientos, correas, sellos, lubricantes, sensores, etc.) y registra su entrega asociándolos directamente al equipo e intervención correspondiente. |
| **Gerencia** | Consulta indicadores consolidados de disponibilidad, recurrencia de fallas, tiempos de detención, consumo de repuestos y costos para la toma de decisiones sobre reparación o renovación de activos. |

---

## 3. Reglas de Negocio de Identidad y Seguridad

1. **Validación de RUT Chileno:** Todo registro o búsqueda de empleado valida formato estándar y dígito verificador mediante el algoritmo **Módulo 11**.
2. **Rol Único por Perfil:** Cada cuenta posee exactamente un rol activo (`ADMINISTRADOR_INFORMATICO`, `TECNICO`, `SUPERVISOR`, `PERSONAL_BODEGA` o `GERENCIA`). Al reasignar un rol, el nuevo reemplaza al anterior dejando registro de auditoría.
3. **Gestión de Credenciales:** Las contraseñas se almacenan encriptadas mediante hash seguro (`bcrypt` / `argon2`). Las cuentas creadas desde la precarga inicial o por el Administrador Informático incluyen la bandera `debe_cambiar_clave = true` para forzar su actualización en el primer inicio de sesión.
4. **Auditoría Básica:** Se registra quién crea o modifica cada perfil, su estado o su rol, junto con la marca de tiempo correspondiente.

---

## 4. Precarga de Datos (`Seed`) y Credenciales de Prueba

El proyecto incluye un script de inicialización (`seed`) idempotente con **1 perfil ficticio por cada uno de los 5 roles**, utilizando RUTs válidos bajo Módulo 11 y el dominio corporativo `@manufacturasandinas.cl`:

| Rol | Nombre | RUT Ficticio | Correo Corporativo | Contraseña Inicial |
| :--- | :--- | :--- | :--- | :--- |
| **Administrador Informático** | Camila Soto | `11.111.111-1` | `camila.soto@manufacturasandinas.cl` | `Andinas2026!` |
| **Técnico** | Matías Rojas | `22.222.222-2` | `matias.rojas@manufacturasandinas.cl` | `Andinas2026!` |
| **Supervisor** | Daniela Fuentes | `12.345.678-5` | `daniela.fuentes@manufacturasandinas.cl` | `Andinas2026!` |
| **Personal de bodega** | Sebastián Morales | `15.987.654-3` | `sebastian.morales@manufacturasandinas.cl` | `Andinas2026!` |
| **Gerencia** | Rodrigo Valdés | `10.555.444-K` | `rodrigo.valdes@manufacturasandinas.cl` | `Andinas2026!` |

---

## 5. Módulos Principales del Sistema

* **Gestión de Usuarios y Roles (TI):** Alta por RUT, asignación de rol único, control de vigencia y log de auditoría.
* **Catálogo de Activos Industriales:** Ficha técnica única por máquina (código interno, área, criticidad, manuales e historial).
* **Órdenes de Trabajo (Correctiva y Preventiva):** Detección, priorización, asignación por especialidad/turno, ejecución y cierre con pruebas de retorno a operación.
* **Bodega y Repuestos:** Control de stock y vinculación de insumos consumidos por orden de trabajo y activo.
* **Panel Gerencial e Indicadores:** Reportes de disponibilidad, recurrencia de fallas, tiempos de reparación y costos asociados.
