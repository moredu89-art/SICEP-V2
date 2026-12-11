# 08 — SEGURIDAD Y AUDITORÍA

**Proyecto:** SICEP V2  
**Empresa:** MERCOMAT  
**Versión:** 0.1  
**Estado:** Documento de definición funcional y técnica

## 1. Objetivo

Establecer los requisitos de seguridad, integridad, trazabilidad y auditoría que deberá cumplir SICEP V2.

El sistema deberá garantizar que la información sea confiable, que cada usuario opere exclusivamente dentro de sus permisos y que las acciones relevantes puedan ser identificadas, verificadas y reconstruidas.

La seguridad no deberá depender únicamente de la interfaz visual. Todas las restricciones deberán validarse también en el servidor.

## 2. Principios de seguridad

SICEP deberá aplicar los siguientes principios:

- Acceso según el perfil y los permisos asignados.
- Mínimo privilegio necesario.
- Ceguera operativa del CONTADOR.
- Separación entre ejecución, revisión y aprobación.
- Protección contra modificaciones no autorizadas.
- Registro de operaciones relevantes.
- Conservación de antecedentes.
- Respaldo y recuperación de información.
- Validación de datos ingresados.
- Protección de documentos y archivos adjuntos.

## 3. Autenticación de usuarios

La autenticación deberá realizarse mediante cuentas institucionales de Google de MERCOMAT.

Requisitos:

- Validar la identidad del usuario en el servidor.
- Verificar que la cuenta esté habilitada.
- Asociar cada usuario con un perfil autorizado.
- Permitir bloquear o desactivar usuarios.
- Evitar cuentas compartidas.
- No almacenar contraseñas en texto plano.
- No confiar en el perfil enviado desde el navegador.

La aplicación deberá impedir el acceso a usuarios que no estén autorizados.

La configuración definitiva de autenticación deberá documentarse antes de la implementación.

## 4. Administración de permisos

Los permisos deberán aplicarse en el backend y en la interfaz.

### 4.1. AUDITOR

Tendrá acceso integral a la administración y operación de SICEP.

Podrá:

- Crear y administrar usuarios.
- Administrar depósitos y configuraciones.
- Importar información ERP.
- Crear y asignar conteos.
- Consultar resultados.
- Revisar diferencias.
- Aprobar y rechazar conteos.
- Solicitar recuentos.
- Administrar legajos.
- Registrar y supervisar regularizaciones.
- Registrar la ejecución de ajustes ERP.
- Consultar bitácoras.
- Administrar documentos y antecedentes.

Las acciones realizadas por el AUDITOR también deberán quedar registradas.

### 4.2. CONTADOR

Tendrá acceso exclusivamente a las tareas de conteo que le sean asignadas.

No podrá:

- Consultar existencias ERP.
- Consultar diferencias.
- Consultar costos o valores económicos.
- Modificar el Maestro de Artículos.
- Consultar conteos de otros responsables sin autorización.
- Aprobar o rechazar conteos.
- Ejecutar regularizaciones.
- Modificar resultados entregados.

El sistema deberá garantizar la ceguera incluso mediante consultas directas al backend o manipulación de solicitudes.

### 4.3. CONSULTA

Tendrá acceso de solo lectura a la información que se le autorice.

No podrá crear, modificar, aprobar, rechazar ni eliminar registros.

El alcance de consulta deberá poder limitarse según las autorizaciones definidas.

## 5. Ceguera operativa

La ceguera del CONTADOR es un requisito crítico de SICEP.

El CONTADOR deberá registrar cantidades físicas sin conocer previamente las existencias ERP ni los resultados esperados.

Para garantizarlo:

- No se incluirán existencias ERP en las planillas de conteo.
- No se mostrarán diferencias.
- No se expondrán costos ni valores económicos.
- No se entregarán datos sensibles mediante respuestas del backend.
- No se permitirá consultar información restringida mediante identificadores o parámetros modificados.
- Los permisos se verificarán en cada solicitud.

La ceguera deberá mantenerse durante todo el proceso de conteo y recuento.

## 6. Integridad de los conteos

Los resultados entregados deberán conservarse como antecedentes.

El sistema deberá:

- Identificar al contador responsable.
- Registrar fecha y hora de ejecución y entrega.
- Identificar el depósito y los artículos incluidos.
- Conservar el archivo original recibido.
- Registrar las validaciones realizadas.
- Impedir modificaciones posteriores a la entrega por parte del CONTADOR.
- Mantener el resultado original aunque se solicite un recuento.

Los recuentos deberán registrarse como instancias independientes vinculadas al conteo original.

No se deberán sobrescribir resultados anteriores.

## 7. Aprobaciones y separación de procesos

La aprobación de un conteo y la ejecución de un ajuste ERP son operaciones diferentes.

SICEP deberá mantener esa separación.

La aprobación:

- Confirma la revisión del conteo.
- Habilita el tratamiento de las diferencias.
- No modifica automáticamente las existencias ERP.

La regularización:

- Deberá contar con autorización correspondiente.
- Deberá tener respaldo documental cuando corresponda.
- Deberá identificar el responsable de su autorización.

El ajuste ERP:

- Deberá registrarse como una operación independiente.
- Deberá identificar quién lo ejecutó.
- Deberá registrar fecha, referencia y comprobante disponible.
- Deberá permitir verificar el estado de ejecución.

No se deberá considerar finalizado un ajuste únicamente porque el conteo haya sido aprobado.

## 8. Bitácora de auditoría

SICEP deberá contar con una bitácora centralizada, protegida contra modificaciones y disponible para el perfil AUDITOR.

Como mínimo, deberá registrar:

- Usuario que realizó la operación.
- Fecha y hora.
- Tipo de operación.
- Módulo involucrado.
- Registro afectado.
- Acción ejecutada.
- Valores anteriores y posteriores cuando corresponda.
- Resultado de la operación.
- Motivo o justificación cuando sea requerido.

Deberán registrarse especialmente:

- Inicio y cierre de sesión.
- Altas, bajas y modificaciones de usuarios.
- Cambios de permisos.
- Importaciones ERP.
- Creación y asignación de conteos.
- Descargas y entregas de planillas.
- Aprobaciones y rechazos.
- Solicitudes de recuento.
- Modificaciones administrativas autorizadas.
- Creación y modificación de legajos.
- Altas de documentos.
- Autorizaciones de regularización.
- Registro de ajustes ERP.
- Eliminaciones y anulaciones.
- Cambios de configuración.

La bitácora no deberá poder ser alterada ni eliminada por los usuarios operativos.

Las correcciones administrativas deberán generar nuevos registros, sin borrar el antecedente original.

## 9. Protección de la información

La aplicación deberá proteger los datos almacenados y transmitidos.

Requisitos:

- Utilizar conexiones cifradas HTTPS.
- Mantener credenciales y claves fuera del código fuente.
- Utilizar variables de entorno y mecanismos seguros de gestión de secretos.
- Restringir el acceso a la base de datos.
- Aplicar permisos específicos sobre archivos y documentos.
- Validar los archivos antes de procesarlos.
- Evitar exposición de información sensible en mensajes de error.
- No publicar archivos internos en repositorios públicos.
- Mantener el repositorio institucional privado.

Los documentos adjuntos deberán almacenarse en un espacio privado y controlado.

La base de datos deberá conservar sus metadatos y referencias de almacenamiento, sin depender de enlaces públicos.

## 10. Validación de datos y archivos

Toda información ingresada deberá ser validada antes de almacenarse.

En particular:

- Estructura de archivos importados.
- Columnas obligatorias.
- Identificación de artículos.
- Identificación de depósitos.
- Cantidades y unidades.
- Duplicados.
- Registros inexistentes.
- Formatos no permitidos.
- Archivos dañados o incompatibles.

El sistema deberá informar errores de validación de forma clara.

Una importación con errores no deberá modificar parcialmente información crítica sin un mecanismo transaccional y un resultado de procesamiento identificable.

Deberá conservarse el archivo original
