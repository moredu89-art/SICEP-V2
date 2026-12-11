# REGISTRO DE DECISIONES — SICEP V2

**Empresa:** MERCOMAT  
**Proyecto:** SICEP V2  
**Versión:** 0.1  
**Fecha de inicio:** 10/12/2026  
**Responsable funcional:** Jefatura de Control de Stock

## 1. Objetivo

Este documento registra las decisiones funcionales, técnicas y operativas que definen el desarrollo de SICEP V2.

Su finalidad es:

- Evitar contradicciones durante el desarrollo.
- Conservar los motivos de cada decisión.
- Identificar definiciones pendientes.
- Documentar modificaciones.
- Mantener una referencia común entre el responsable funcional y el equipo de desarrollo.

Ninguna decisión relevante deberá modificarse sin dejar constancia en este registro.

## 2. Estados de las decisiones

Se utilizarán los siguientes estados:

- **APROBADA:** decisión confirmada.
- **PENDIENTE:** requiere definición.
- **EN EVALUACIÓN:** existen alternativas que deben analizarse.
- **REEMPLAZADA:** fue sustituida por una decisión posterior.
- **DESCARTADA:** alternativa que no será utilizada.

## 3. Decisiones funcionales aprobadas

### DEC-001 — Desarrollo de una nueva versión

**Estado:** APROBADA

Se desarrollará SICEP V2 desde cero.

No se continuará evolucionando la arquitectura de la primera versión.

**Motivo:** establecer una base técnica y funcional más segura, escalable y sostenible.

### DEC-002 — No migración de datos de V1

**Estado:** APROBADA

No se migrarán bases de datos, usuarios, registros ni información de prueba de la primera versión.

SICEP V2 tendrá una base de datos nueva.

### DEC-003 — Repositorio institucional

**Estado:** APROBADA

El repositorio oficial será `SICEP-V2`, alojado en GitHub bajo la organización institucional de MERCOMAT y con acceso privado.

El código y la documentación no deberán depender de cuentas personales.

### DEC-004 — Alcance exclusivo de Control de Stock

**Estado:** APROBADA

SICEP será exclusivamente una herramienta de Control de Stock.

No incorporará:
- Ventas.
- Punto de venta.
- Facturación comercial.
- Gestión de compras.
- Funciones de reemplazo del ERP.

### DEC-005 — Perfiles de usuario

**Estado:** APROBADA

Se establecen tres perfiles:

- AUDITOR.
- CONTADOR.
- CONSULTA.

Los permisos deberán validarse en el servidor.

### DEC-006 — Ceguera operativa del CONTADOR

**Estado:** APROBADA

El CONTADOR no podrá visualizar existencias ERP, diferencias, costos ni resultados que condicionen el conteo físico.

La restricción deberá aplicarse tanto en la interfaz como en el backend.

### DEC-007 — Separación entre conteo y ajuste ERP

**Estado:** APROBADA

La aprobación de un conteo no modificará automáticamente las existencias del ERP.

La regularización y la ejecución del ajuste serán etapas independientes.

### DEC-008 — Conservación de resultados originales

**Estado:** APROBADA

Los resultados entregados deberán conservarse como antecedentes.

Los recuentos serán instancias independientes y no sobrescribirán los resultados originales.

### DEC-009 — Trazabilidad obligatoria

**Estado:** APROBADA

Las operaciones críticas deberán generar registros en una bitácora.

Se deberá poder identificar usuario, fecha, operación, registro afectado y modificaciones realizadas.

### DEC-010 — Identidad visual

**Estado:** APROBADA

Se conservará y mejorará la identidad visual de la primera versión:

- Logotipo MERCOMAT.
- Bordó institucional.
- Blanco y grises.
- Menú lateral.
- Tarjetas de indicadores.
- Tablas y planillas institucionales.

### DEC-011 — Documentación previa al desarrollo

**Estado:** APROBADA

La documentación funcional y técnica deberá definirse antes de comenzar la implementación definitiva.

### DEC-012 — Fuente oficial del proyecto

**Estado:** APROBADA

El repositorio institucional será la fuente oficial del código, la documentación y el historial de cambios.

Las conversaciones y herramientas de inteligencia artificial serán medios de asistencia, no fuentes oficiales de decisiones.

## 4. Decisiones técnicas pendientes

### DEC-013 — Proveedor de base de datos

**Estado:** PENDIENTE

Se propone utilizar PostgreSQL gestionado.

Debe definirse el proveedor, configuración, capacidad, seguridad y política de respaldo.

### DEC-014 — Hosting de la aplicación

**Estado:** PENDIENTE

Debe seleccionarse el servicio donde se alojará SICEP V2.

Se deberán evaluar seguridad, disponibilidad, costos, escalabilidad y facilidad de mantenimiento.

### DEC-015 — Almacenamiento de documentos

**Estado:** PENDIENTE

Debe definirse el servicio de almacenamiento privado para legajos, planillas y comprobantes.

### DEC-016 — Autenticación institucional

**Estado:** PENDIENTE

Se propone utilizar autenticación mediante Google institucional de MERCOMAT.

Debe definirse el mecanismo técnico y la validación de cuentas autorizadas.

### DEC-017 — Estructura oficial de depósitos

**Estado:** PENDIENTE

Debe confirmarse el listado completo y oficial de depósitos y sucursales que utilizará SICEP.

### DEC-018 — Formato de importación ERP

**Estado:** PENDIENTE

Debe definirse el archivo oficial de importación, sus columnas obligatorias y las reglas de validación.

Se deberá contemplar la identificación de artículos y depósitos para evitar pérdida de saldos.

### DEC-019 — Unidades y fraccionamiento

**Estado:** PENDIENTE

Debe definirse el tratamiento de unidades de medida, artículos fraccionados y materiales que requieran conversiones.

### DEC-020 — Tratamiento de roturas

**Estado:** PENDIENTE

Debe definirse el circuito de registro, identificación y conciliación de artículos sanos y rotos.

### DEC-021 — Política de respaldos

**Estado:** PENDIENTE

Deben definirse frecuencia, retención, almacenamiento y procedimiento de restauración.

### DEC-022 — Conservación de información

**Estado:** PENDIENTE

Deben establecerse los plazos de conservación de conteos, legajos, documentos y bitácoras.

### DEC-023 — Ambientes de desarrollo y producción

**Estado:** PENDIENTE

Debe definirse la infraestructura y separación de los ambientes de desarrollo, pruebas y producción.

## 5. Registro de modificaciones

Toda decisión reemplazada deberá conservarse como antecedente.

Formato obligatorio:

| Campo | Descripción |
|---|---|
| ID | Identificador de la decisión |
| Fecha | Fecha de modificación |
| Decisión anterior | Definición que se modifica |
| Nueva decisión | Definición adoptada |
| Motivo | Justificación |
| Responsable | Quien aprueba |
| Estado | Reemplazada o aprobada |

No se deberán eliminar decisiones anteriores para ocultar cambios.

## 6. Reglas de gobierno del proyecto

1. No desarrollar funcionalidades que contradigan decisiones aprobadas.
2. No modificar el alcance de SICEP sin autorización.
3. No incorporar módulos comerciales.
4. No exponer información ERP al CONTADOR.
5. No permitir ajustes automáticos por aprobación de conteos.
6. No eliminar antecedentes de operaciones críticas.
7. No utilizar información real sin las medidas de seguridad correspondientes.
8. Registrar cualquier cambio técnico que afecte la arquitectura.
9. Actualizar los documentos afectados cuando cambie una decisión.
10. Mantener el repositorio institucional como referencia oficial.

## 7. Próxima revisión

Una vez completadas las definiciones técnicas pendientes, se deberá actualizar este registro y aprobar la arquitectura definitiva.

**Principio rector:** ninguna decisión importante de SICEP V2 deberá quedar únicamente en una conversación, un mensaje o una instrucción verbal. Toda definición aprobada deberá quedar documentada y versionada.
