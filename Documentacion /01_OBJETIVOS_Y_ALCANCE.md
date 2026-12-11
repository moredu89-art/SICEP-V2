# SICEP V2
## 01 – Objetivos y Alcance

**MERCOMAT – Jefatura de Control de Stock**

**Versión:** 0.1  
**Estado:** Documento inicial  
**Fecha:** 10/12/2026

---

## 1. Objetivo general

Desarrollar un sistema institucional para gestionar integralmente las actividades de Control de Stock de MERCOMAT, permitiendo planificar, ejecutar, analizar, documentar y supervisar los controles físicos de existencias, con trazabilidad y separación de funciones.

SICEP V2 será una herramienta de control y auditoría operativa. No reemplazará al ERP ni a las responsabilidades propias de los sectores operativos.

## 2. Objetivos específicos

- Importar y administrar el Maestro de Artículos proveniente del ERP.
- Incorporar las existencias correspondientes a cada depósito.
- Planificar y asignar conteos físicos por depósito, familia, artículo o responsable.
- Ejecutar conteos físicos sin exponer al contador las existencias del ERP.
- Registrar conteos, recuentos y diferencias detectadas.
- Analizar faltantes, sobrantes, roturas y otras novedades.
- Solicitar y registrar respaldos documentales.
- Gestionar aprobaciones y rechazos de resultados.
- Administrar legajos de diferencias y regularizaciones.
- Realizar seguimiento de los ajustes autorizados y su ejecución en el ERP.
- Mantener una bitácora de operaciones y usuarios.
- Generar reportes de gestión, alertas e indicadores.

## 3. Alcance funcional

SICEP V2 comprenderá exclusivamente los procesos correspondientes a la Jefatura de Control de Stock.

### 3.1. Maestro de artículos e inventario ERP

- Importación de archivos provenientes del ERP.
- Identificación de artículos mediante código único.
- Registro de existencias por depósito.
- Validación de estructura y consistencia de los archivos.
- Actualización controlada de la información importada.
- Consulta y búsqueda de artículos.
- Procesamiento de grandes volúmenes de registros.

### 3.2. Planificación de controles

- Creación de jornadas y planes de conteo.
- Asignación por depósito, familia, artículo y contador.
- Definición de prioridades según riesgo, valor, rotación e historial.
- Seguimiento del estado de cada control.

### 3.3. Ejecución de conteos físicos

- Generación de planillas de conteo.
- Descarga y carga de archivos de conteo.
- Registro de cantidades físicas.
- Registro diferenciado de mercadería sana y roturas.
- Gestión de recuentos.
- Conservación permanente de la condición de ceguera del contador.

### 3.4. Análisis de diferencias

- Comparación entre existencias físicas y ERP.
- Identificación de faltantes y sobrantes.
- Análisis de diferencias por artículo, familia y depósito.
- Registro de observaciones y novedades.
- Solicitud de explicaciones y documentación respaldatoria.

### 3.5. Aprobaciones y regularizaciones

- Revisión de resultados por el perfil AUDITOR.
- Aprobación o rechazo de conteos.
- Reapertura y asignación de recuentos cuando corresponda.
- Gestión de regularizaciones autorizadas.
- Seguimiento de la ejecución de ajustes en el ERP.

**La aprobación de un conteo no modificará automáticamente las existencias del ERP.** La validación del resultado, la autorización de una regularización y la ejecución del ajuste serán etapas independientes y trazables.

### 3.6. Legajos y documentación

- Creación de legajos por diferencia o novedad.
- Incorporación de comprobantes y documentación respaldatoria.
- Registro de responsables y fechas.
- Seguimiento del circuito administrativo.
- Conservación del historial y las versiones de los documentos.

### 3.7. Reportes y seguimiento

- Tablero general de Control de Stock.
- Conteos pendientes, entregados, aprobados y rechazados.
- Diferencias detectadas por depósito y familia.
- Indicadores de cumplimiento.
- Ajustes pendientes de ejecución.
- Historial de operaciones y actividad de usuarios.

## 4. Alcance organizacional

El sistema deberá permitir gestionar las ubicaciones operativas de MERCOMAT, incluyendo Casa Central y las sucursales.

La configuración inicial contemplará las ubicaciones y depósitos que sean formalmente definidos por la Jefatura de Control de Stock.

La estructura deberá permitir incorporar, modificar o desactivar ubicaciones sin necesidad de reconstruir la aplicación.

## 5. Exclusiones del sistema

SICEP V2 no tendrá como finalidad:

- Gestionar ventas ni operaciones comerciales.
- Funcionar como punto de venta.
- Emitir facturas o comprobantes comerciales.
- Administrar compras o pagos a proveedores.
- Reemplazar el ERP.
- Administrar la custodia física de mercadería.
- Asumir la responsabilidad operativa de los encargados de depósito.
- Explicar automáticamente las causas de faltantes, roturas o sobrantes.
- Modificar existencias del ERP sin autorización y circuito correspondiente.

Control de Stock tendrá la responsabilidad de identificar, verificar, analizar, documentar y dar seguimiento a las diferencias. La explicación de los hechos operativos y la custodia de mercadería corresponderán a los responsables de los sectores involucrados.

## 6. Principios de funcionamiento

SICEP V2 deberá respetar los siguientes principios:

1. **Independencia:** Control de Stock debe contar con información y herramientas propias para realizar sus verificaciones.
2. **Ceguera:** el contador no podrá visualizar las existencias ERP ni las diferencias durante la ejecución del conteo.
3. **Trazabilidad:** toda operación relevante deberá registrar usuario, fecha, hora y acción realizada.
4. **Separación de funciones:** contar, revisar, aprobar y ejecutar ajustes son actividades diferenciadas.
5. **Integridad:** ningún resultado podrá modificar automáticamente los datos originales del ERP.
6. **Seguridad:** cada usuario accederá exclusivamente a las funciones autorizadas para su perfil.
7. **Disponibilidad:** la información deberá contar con respaldos y mecanismos de recuperación.
8. **Escalabilidad:** la aplicación deberá soportar el crecimiento del volumen de artículos, depósitos y usuarios.

## 7. Criterio de aceptación del alcance

Una funcionalidad será considerada dentro del alcance de SICEP V2 cuando contribuya directamente a la planificación, ejecución, análisis, documentación, aprobación o seguimiento de los controles de existencias.

Toda funcionalidad comercial, operativa o administrativa que no corresponda directamente a Control de Stock deberá quedar fuera del sistema, salvo que se defina expresamente una integración necesaria y autorizada.

---

**Documento sujeto a revisión y aprobación de la Jefatura de Control de Stock.**
