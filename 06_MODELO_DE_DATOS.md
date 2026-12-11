# SICEP V2
## 06 – Modelo de Datos

**MERCOMAT – Jefatura de Control de Stock**

**Versión:** 0.1  
**Estado:** Diseño conceptual inicial  
**Fecha:** 10/12/2026

---

## 1. Objetivo

Definir la estructura conceptual de la base de datos de SICEP V2, estableciendo las entidades principales, sus relaciones y las reglas de integridad necesarias para garantizar la trazabilidad de los procesos de Control de Stock.

La base de datos deberá permitir administrar artículos, depósitos, inventarios ERP, conteos físicos, diferencias, regularizaciones, legajos, usuarios y registros de auditoría.

La implementación utilizará PostgreSQL, conforme a los criterios definidos en el documento de Arquitectura Técnica.

## 2. Principios de diseño

El modelo de datos deberá respetar los siguientes principios:

1. **Integridad:** cada registro deberá mantener relaciones válidas con las entidades correspondientes.
2. **Trazabilidad:** las operaciones relevantes deberán conservar su historial.
3. **Persistencia:** la información no dependerá del almacenamiento temporal del servidor.
4. **Identificación única:** las entidades principales tendrán identificadores únicos.
5. **Historial:** las nuevas importaciones y los recuentos no deberán sobrescribir evidencias anteriores.
6. **Separación:** los datos maestros, los saldos ERP y los resultados físicos deberán almacenarse diferenciadamente.
7. **Seguridad:** los datos sensibles deberán estar protegidos según los permisos del usuario.
8. **Escalabilidad:** el modelo deberá soportar miles de artículos, múltiples depósitos y operaciones simultáneas.

## 3. Entidades principales

La base de datos deberá contemplar, como mínimo, las siguientes entidades:

- Usuarios.
- Roles.
- Depósitos.
- Familias.
- Artículos.
- Importaciones ERP.
- Existencias ERP.
- Planes de conteo.
- Asignaciones.
- Conteos.
- Resultados de conteo.
- Diferencias.
- Recuentos.
- Legajos.
- Documentos adjuntos.
- Regularizaciones.
- Ajustes ERP.
- Bitácora de auditoría.

La estructura definitiva podrá incorporar tablas auxiliares cuando sean necesarias para mantener la integridad y normalización de los datos.

## 4. Usuarios y roles

### 4.1. Tabla USUARIOS

Almacenará la información de las personas autorizadas a utilizar SICEP V2.

Campos conceptuales:

- ID de usuario.
- Nombre.
- Apellido.
- Correo institucional.
- Identificador de Google.
- Estado de usuario.
- Fecha de alta.
- Fecha de modificación.
- Último acceso.

La autenticación será institucional. Las credenciales de Google no deberán almacenarse en la base de datos de SICEP.

### 4.2. Tabla ROLES

Contendrá los perfiles funcionales del sistema:

- AUDITOR.
- CONTADOR.
- CONSULTA.

### 4.3. Relación USUARIOS – ROLES

Cada usuario tendrá un perfil funcional asignado.

Los permisos específicos se administrarán conforme al documento `04_ROLES_Y_PERMISOS.md`.

Los cambios de perfil deberán conservar trazabilidad.

## 5. Depósitos y ubicaciones

### Tabla DEPOSITOS

Almacenará las ubicaciones operativas de MERCOMAT.

Campos conceptuales:

- ID de depósito.
- Código ERP.
- Nombre.
- Descripción.
- Sucursal o unidad organizativa.
- Estado.
- Fecha de alta.
- Fecha de modificación.

El sistema deberá permitir incorporar nuevas ubicaciones y desactivar las existentes sin eliminar su historial.

### Relación con otras entidades

Un depósito podrá tener:

- Existencias de múltiples artículos.
- Múltiples conteos.
- Diferentes asignaciones.
- Múltiples diferencias.
- Legajos asociados.

La identificación del depósito deberá ser consistente entre el ERP y SICEP.

## 6. Familias y artículos

### 6.1. Tabla FAMILIAS

Almacenará las familias de artículos utilizadas para organizar el Maestro.

Campos conceptuales:

- ID de familia.
- Código.
- Nombre.
- Estado.

### 6.2. Tabla ARTICULOS

Almacenará el Maestro de Artículos.

Campos conceptuales:

- ID de artículo.
- Código de artículo.
- Descripción.
- Alias.
- ID de familia.
- Marca.
- Unidad de medida.
- Estado.
- Fecha de incorporación.
- Fecha de modificación.

El código de artículo deberá contar con una regla de unicidad definida.

La información del Maestro deberá conservarse independientemente de las existencias ERP.

### Reglas

- Un artículo podrá pertenecer a una familia.
- Una familia podrá contener múltiples artículos.
- Un artículo podrá tener existencias en distintos depósitos.
- La baja de un artículo no deberá eliminar sus antecedentes históricos.

## 7. Importaciones ERP

### 7.1. Tabla IMPORTACIONES

Registrará cada proceso de importación realizado desde el ERP.

Campos conceptuales:

- ID de importación.
- Nombre del archivo.
- Fecha y hora.
- Usuario responsable.
- Tipo de importación.
- Cantidad de registros procesados.
- Cantidad de registros aceptados.
- Cantidad de registros rechazados.
- Estado.
- Observaciones.
- Identificador de versión o referencia del archivo.

### 7.2. Tabla EXISTENCIAS_ERP

Almacenará los saldos importados por artículo y depósito.

Campos conceptuales:

- ID de registro.
- ID de importación.
- ID de artículo.
- ID de depósito.
- Cantidad ERP.
- Fecha y hora de referencia del inventario.

### Reglas obligatorias

- Cada saldo deberá estar asociado a un artículo y depósito.
- Cada registro deberá identificar la importación de origen.
- Las nuevas importaciones no deberán borrar los antecedentes históricos.
- Deberá poder identificarse qué inventario ERP se utilizó como referencia en cada conteo.
- Los registros deberán conservar la precisión numérica necesaria para las unidades de medida utilizadas.

## 8. Planificación y asignación de conteos

### 8.1. Tabla PLANES_CONTEO

Representará cada control creado por el AUDITOR.

Campos conceptuales:

- ID de plan.
- Nombre o descripción.
- Fecha de creación.
- Usuario creador.
- ID de depósito.
- Fecha prevista de ejecución.
- Estado.
- Observaciones.

### 8.2. Tabla ASIGNACIONES

Relacionará los planes con los contadores y los artículos o grupos de artículos asignados.

Campos conceptuales:

- ID de asignación.
- ID de plan.
- ID de usuario CONTADOR.
- ID de depósito.
- Fecha de asignación.
- Estado.
- Fecha de vencimiento, cuando corresponda.

El diseño deberá permitir asignaciones flexibles por depósito, familia, artículo o grupo de artículos.

No deberá imponer una distribución fija de depósitos por empleado.

## 9. Conteos físicos

### 9.1. Tabla CONTEOS

Representará cada ejecución de un control físico.

Campos conceptuales:

- ID de conteo.
- ID de plan.
- ID de asignación.
- ID de depósito.
- ID de contador.
- ID de importación ERP de referencia.
- Fecha de inicio.
- Fecha de entrega.
- Estado.
- Número de versión.
- Observaciones.

### 9.2. Tabla RESULTADOS_CONTEO

Almacenará el resultado físico de cada artículo contado.

Campos conceptuales:

- ID de resultado.
- ID de conteo.
- ID de artículo.
- Cantidad sana.
- Cantidad rota.
- Cantidad física total.
- Observaciones.
- Fecha de registro.

### Reglas

- Cada resultado deberá estar asociado a un conteo y artículo.
- Las cantidades físicas deberán conservarse como fueron entregadas.
- Los resultados entregados no podrán modificarse directamente.
- Las correcciones deberán generar nuevas versiones o instancias de recuento.
- El resultado original deberá permanecer disponible para auditoría.
- El CONTADOR no deberá acceder a información ERP mediante estas entidades.

## 10. Recuentos

Los recuentos deberán conservarse como instancias independientes vinculadas al control original.

El modelo deberá permitir identificar:

- Conteo inicial.
- Motivo del rechazo o recuento.
- Usuario que solicitó el recuento.
- Contador asignado.
- Fecha de solicitud.
- Fecha de ejecución.
- Resultado del recuento.
- Estado.
- Relación con el resultado anterior.

Un recuento nunca deberá reemplazar ni eliminar el resultado original.

## 11. Diferencias

### Tabla DIFERENCIAS

Almacenará los resultados de la comparación entre el inventario ERP de referencia y el resultado físico.

Campos conceptuales:

- ID de diferencia.
- ID de conteo.
- ID de resultado físico.
- ID de artículo.
- ID de depósito.
- Existencia ERP de referencia.
- Existencia física sana.
- Existencia física rota.
- Existencia física total.
- Diferencia.
- Tipo de diferencia.
- Estado de análisis.
- Observaciones.
- Fecha de detección.

### Cálculos

**Existencia física total = Cantidad sana + Cantidad rota**

**Diferencia = Existencia física total - Existencia ERP**

La diferencia deberá conservar el signo correspondiente:

- Resultado negativo: faltante.
- Resultado positivo: sobrante.
- Resultado igual a cero: coincidencia.

Las roturas deberán conservar su identificación independiente, aunque formen parte de la existencia física total.

La diferencia deberá estar vinculada al inventario ERP utilizado como referencia y al resultado físico que la originó.

## 12. Legajos

### Tabla LEGAJOS

Almacenará las novedades que requieran documentación y seguimiento.

Campos conceptuales:

- ID de legajo.
- Número de legajo.
- Tipo de novedad.
- ID de diferencia, cuando corresponda.
- ID de artículo.
- ID de depósito.
- Descripción.
- Fecha de apertura.
- Usuario creador.
- Estado.
- Fecha de cierre.
- Observaciones.

### Tabla DOCUMENTOS_LEGAJO

Almacenará los metadatos de los documentos adjuntos.

Campos conceptuales:

- ID de documento.
- ID de legajo.
- Nombre del archivo.
- Tipo de archivo.
- Ubicación segura de almacenamiento.
- Usuario que lo incorporó.
- Fecha y hora.
- Versión.
- Descripción.

Los archivos deberán conservarse en un almacenamiento privado y persistente.

La base de datos almacenará su referencia y metadatos, no necesariamente el contenido binario del documento.

## 13. Regularizaciones y ajustes ERP

### 13.1. Tabla REGULARIZACIONES

Representará las solicitudes de regularización derivadas de diferencias analizadas.

Campos conceptuales:

- ID de regularización.
- ID de diferencia.
- ID de legajo, cuando corresponda.
- Motivo.
- Cantidad propuesta.
- Estado.
- Usuario solicitante.
- Usuario autorizante.
- Fecha de solicitud.
- Fecha de autorización.
- Observaciones.

### 13.2. Tabla AJUSTES_ERP

Registrará la ejecución efectiva de los ajustes en el ERP.

Campos conceptuales:

- ID de ajuste.
- ID de regularización.
- Referencia del movimiento ERP.
- Cantidad ajustada.
- Fecha de ejecución.
- Usuario responsable.
- Documento respaldatorio.
- Estado de verificación.
- Observaciones.

### Reglas

- Una diferencia no generará automáticamente una regularización.
- Una regularización no implicará automáticamente un ajuste ERP.
- La ejecución deberá registrarse como una operación independiente.
- El historial de autorizaciones y ejecuciones deberá conservarse.

## 14. Bitácora de auditoría

### Tabla BITACORA

Registrará las operaciones relevantes realizadas dentro del sistema.

Campos conceptuales:

- ID de evento.
- ID de usuario.
- Fecha y hora.
- Módulo.
- Tipo de operación.
- Entidad afectada.
- ID del registro afectado.
- Valor anterior, cuando corresponda.
- Valor nuevo, cuando corresponda.
- Motivo, cuando corresponda.
- Identificador de sesión u operación, cuando corresponda.

La bitácora deberá permitir reconstruir las acciones realizadas por cada usuario.

No deberá ser modificable mediante las
