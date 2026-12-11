# 09 — PRUEBAS Y CRITERIOS DE ACEPTACIÓN

**Proyecto:** SICEP V2  
**Empresa:** MERCOMAT  
**Versión:** 0.1  
**Estado:** Documento de definición y validación

## 1. Objetivo

Establecer los procedimientos y criterios que permitirán verificar que SICEP V2 cumple con los requisitos funcionales, operativos, técnicos y de seguridad definidos en la documentación del proyecto.

Ningún módulo deberá considerarse terminado únicamente por encontrarse visualmente implementado.

Cada funcionalidad deberá probarse y aprobarse antes de habilitarse para su uso operativo.

## 2. Principios de prueba

Las pruebas deberán cumplir los siguientes principios:

- Verificar el funcionamiento real de cada operación.
- Comprobar los permisos de cada perfil.
- Validar la integridad de la información.
- Comprobar la trazabilidad de las operaciones.
- Detectar errores antes de utilizar datos reales.
- Evitar que una operación fallida deje información inconsistente.
- Documentar resultados y evidencias.
- Repetir las pruebas después de modificaciones relevantes.

## 3. Ambientes de prueba

Se deberán mantener ambientes diferenciados:

### 3.1. Desarrollo

Destinado a la construcción y modificación de funcionalidades.

Se utilizarán datos ficticios o específicamente preparados para pruebas.

### 3.2. Pruebas

Destinado a verificar módulos y circuitos completos antes de su aprobación.

Permitirá realizar pruebas funcionales, de permisos, integridad y rendimiento.

### 3.3. Producción

Ambiente destinado a la operación real de MERCOMAT.

No deberán realizarse pruebas destructivas ni modificaciones experimentales sobre información real.

La separación entre ambientes deberá incluir bases de datos y credenciales independientes.

## 4. Pruebas de autenticación y usuarios

Se deberá verificar:

- Inicio de sesión con cuenta institucional autorizada.
- Rechazo de cuentas no autorizadas.
- Bloqueo de usuarios deshabilitados.
- Asignación correcta de perfiles.
- Cierre de sesión.
- Protección de rutas y operaciones restringidas.
- Imposibilidad de modificar permisos desde el navegador.

**Criterio de aceptación:** ningún usuario podrá acceder a funciones o información que no correspondan a su autorización.

## 5. Pruebas de permisos y ceguera

Se deberá probar cada perfil.

### 5.1. AUDITOR

Verificar que pueda administrar el sistema, revisar conteos, aprobar, rechazar, solicitar recuentos y consultar la información correspondiente.

### 5.2. CONTADOR

Verificar que pueda consultar únicamente sus asignaciones, descargar planillas, cargar resultados y entregar conteos.

Comprobar expresamente que no pueda acceder a:

- Existencias ERP.
- Diferencias.
- Costos.
- Resultados de otros contadores no autorizados.
- Funciones administrativas.
- Aprobaciones y regularizaciones.

Las pruebas deberán incluir intentos de acceso mediante solicitudes directas al backend, no solamente mediante la interfaz.

### 5.3. CONSULTA

Verificar que pueda visualizar exclusivamente la información autorizada y que no pueda realizar modificaciones.

**Criterio de aceptación:** las restricciones deberán funcionar tanto en pantalla como en el servidor.

## 6. Pruebas de importación ERP

Se deberán realizar importaciones de archivos de prueba con diferentes escenarios.

Casos a verificar:

- Archivo correctamente estructurado.
- Archivo con columnas faltantes.
- Archivo con columnas adicionales.
- Artículos duplicados.
- Códigos inexistentes.
- Depósitos no identificados.
- Cantidades inválidas.
- Registros sin depósito.
- Archivos vacíos.
- Archivos dañados.
- Volúmenes superiores a 5.000 artículos.
- Importaciones repetidas.

Se deberá comprobar que:

- Los artículos se importen correctamente.
- Las existencias queden asociadas al depósito correspondiente.
- Se conserve la identificación de la importación.
- Se registren los errores.
- No se pierdan registros silenciosamente.
- Una importación fallida no deje saldos parciales inconsistentes.
- Se pueda consultar el resultado de cada proceso.

**Criterio de aceptación:** el total de registros procesados deberá poder reconciliarse con el archivo de origen, identificando aceptados, rechazados y errores.

## 7. Pruebas del Maestro de Artículos

Verificar:

- Alta de artículos cuando esté autorizada.
- Consulta de artículos.
- Búsqueda por código.
- Búsqueda por descripción.
- Filtros por familia.
- Identificación de marca.
- Identificación de alias.
- Relación con depósitos.
- Restricciones de edición.
- Conservación de antecedentes cuando existan cambios.

El CONTADOR no deberá modificar el Maestro de Artículos.

**Criterio de aceptación:** la información deberá ser consistente y las modificaciones deberán estar restringidas y registradas.

## 8. Pruebas de planificación y asignación

Verificar:

- Creación de planes de conteo.
- Selección de depósitos.
- Selección de familias o artículos.
- Asignación de responsables.
- Modificación de asignaciones autorizadas.
- Visualización del estado de cada conteo.
- Prevención de asignaciones inválidas.
- Identificación de responsable y fecha.

**Criterio de aceptación:** cada conteo deberá tener depósito, alcance, responsable y referencia de inventario ERP claramente identificados.

## 9. Pruebas de ejecución de conteos

Verificar:

- Descarga de planillas.
- Identificación correcta del conteo.
- Correspondencia de artículos y depósito.
- Registro de cantidades físicas.
- Registro de roturas cuando corresponda.
- Validación de archivos cargados.
- Detección de artículos duplicados.
- Detección de artículos ajenos al conteo.
- Entrega del conteo.
- Bloqueo de modificaciones posteriores por parte del CONTADOR.

Se deberá comprobar que la planilla no exponga existencias ERP, diferencias ni costos.

**Criterio de aceptación:** el resultado entregado deberá conservarse íntegro y quedar asociado al usuario, depósito y conteo correspondiente.

## 10. Pruebas de revisión y diferencias

Verificar:

- Comparación entre existencia ERP de referencia y resultado físico.
- Cálculo correcto de diferencias.
- Identificación de faltantes.
- Identificación de sobrantes.
- Identificación de coincidencias.
- Tratamiento separado de roturas.
- Visualización de resultados por artículo.
- Identificación de diferencias relevantes.
- Conservación del inventario ERP utilizado como referencia.

La fórmula de diferencia deberá ser:

**Diferencia = Existencia física total − Existencia ERP de referencia.**

El resultado negativo representa faltante; el positivo, sobrante; y cero, coincidencia.

**Criterio de aceptación:** los resultados deberán ser matemáticamente correctos y reproducibles.

## 11. Pruebas de aprobación, rechazo y recuento

Verificar:

- Aprobación de conteos.
- Rechazo de conteos.
- Registro de motivo.
- Solicitud de recuento.
- Generación de una nueva instancia de recuento.
- Conservación del resultado original.
- Identificación de quién tomó la
