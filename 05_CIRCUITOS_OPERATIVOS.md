# SICEP V2
## 05 – Circuitos Operativos

**MERCOMAT – Jefatura de Control de Stock**

**Versión:** 0.1  
**Estado:** Especificación operativa inicial  
**Fecha:** 10/12/2026

---

## 1. Objetivo

Establecer los circuitos operativos que deberá contemplar SICEP V2 para gestionar los controles físicos de existencias, desde la planificación inicial hasta el análisis, documentación y cierre de las diferencias detectadas.

El sistema deberá respetar la independencia de Control de Stock, la separación de funciones y la trazabilidad de cada operación.

## 2. Circuito de importación del inventario ERP

### Responsable
AUDITOR.

### Secuencia operativa

1. El AUDITOR ingresa al módulo Inventario ERP.
2. Selecciona la opción de importar archivo.
3. Carga el archivo Excel proveniente del ERP.
4. El sistema valida la estructura del archivo.
5. Verifica los códigos de artículos.
6. Identifica los depósitos.
7. Procesa las existencias correspondientes a cada depósito.
8. Informa registros aceptados, rechazados y observaciones.
9. El AUDITOR revisa el resultado de la importación.
10. El sistema registra la importación y su fecha.

### Controles obligatorios

- No aceptar silenciosamente archivos incompletos.
- No descartar saldos por depósito.
- Identificar artículos duplicados.
- Detectar códigos inexistentes en el Maestro.
- Informar depósitos no reconocidos.
- Conservar el historial de importaciones.
- Permitir identificar qué versión del inventario se utilizó en cada conteo.

Una importación fallida no deberá dejar información parcialmente actualizada sin advertencia y sin posibilidad de identificar su estado.

## 3. Circuito de planificación de conteos

### Responsable
AUDITOR.

### Secuencia operativa

1. El AUDITOR ingresa a Planificación de Conteos.
2. Selecciona Crear nuevo control.
3. Define el depósito a controlar.
4. Selecciona familias, artículos o grupos de artículos.
5. Define el contador responsable.
6. Establece la fecha o período de ejecución.
7. Confirma la asignación.
8. El sistema genera el control y sus planillas correspondientes.
9. El contador recibe la tarea en su panel operativo.

### Criterios de asignación

El AUDITOR tendrá libertad para definir la distribución de los controles.

Podrá asignar:

- Una familia completa.
- Varias familias.
- Artículos específicos.
- Un depósito completo.
- Grupos parciales de artículos.
- Recuentos puntuales.

El sistema no deberá imponer una distribución fija de depósitos por contador.

### Control de integridad

Cada control deberá tener un identificador único y conservar:

- Fecha de creación.
- Usuario creador.
- Depósito.
- Artículos asignados.
- Contador responsable.
- Inventario ERP de referencia.
- Estado del control.

## 4. Circuito de ejecución del conteo físico

### Responsable
CONTADOR.

### Secuencia operativa

1. El CONTADOR inicia sesión.
2. Ingresa a su panel de tareas.
3. Visualiza los conteos asignados.
4. Selecciona el control correspondiente.
5. Descarga la planilla de conteo.
6. Realiza la verificación física.
7. Registra cantidades de mercadería sana.
8. Registra cantidades de mercadería rota.
9. Incorpora observaciones cuando corresponda.
10. Carga la planilla en SICEP V2.
11. El sistema valida los registros.
12. El CONTADOR revisa el resultado de su carga.
13. Confirma la entrega del conteo.

### Estructura de la planilla

La planilla deberá contener como mínimo:

- Código de artículo.
- Descripción.
- Depósito.
- Cantidad sana.
- Cantidad rota.
- Observaciones.

### Reglas obligatorias

- El CONTADOR no visualizará existencias ERP.
- No visualizará costos.
- No visualizará diferencias.
- No tendrá acceso a resultados de otros contadores.
- No podrá alterar el inventario ERP.
- No podrá modificar un conteo después de su entrega definitiva.

La planilla deberá incluir únicamente los datos necesarios para realizar el conteo físico.

## 5. Circuito de validación y entrega

### Responsable
CONTADOR y sistema.

### Secuencia operativa

1. El CONTADOR carga el archivo.
2. El sistema verifica que los códigos correspondan a artículos asignados.
3. Verifica que los registros no estén duplicados.
4. Comprueba que las cantidades tengan formato válido.
5. Detecta artículos sin cantidad informada.
6. Informa errores o inconsistencias.
7. Permite corregir la carga antes de la entrega.
8. El CONTADOR confirma la entrega.
9. El sistema bloquea la modificación del resultado original.
10. El estado cambia a ENTREGADO.
11. El AUDITOR recibe el resultado para su revisión.

### Estados del conteo

Los estados operativos iniciales serán:

- EJECUCIÓN.
- ENTREGADO.
- APROBADO.
- RECHAZADO.

Los estados deberán representar la situación real del control y actualizarse únicamente mediante operaciones autorizadas.

## 6. Circuito de revisión y análisis

### Responsable
AUDITOR.

### Secuencia operativa

1. El AUDITOR ingresa a los conteos entregados.
2. Selecciona el control que desea revisar.
3. Consulta los resultados físicos.
4. El sistema recupera la existencia ERP correspondiente al momento del control.
5. Compara las existencias.
6. Calcula las diferencias.
7. Identifica faltantes, sobrantes y roturas.
8. El AUDITOR analiza los resultados.
9. Registra observaciones.
10. Determina si corresponde aprobar, rechazar o solicitar un recuento.

### Cálculos

**Existencia física total = Cantidad sana + Cantidad rota**

**Diferencia = Existencia física total - Existencia ERP**

El sistema deberá conservar los valores originales utilizados para el cálculo.

### Criterios de análisis

El AUDITOR podrá considerar:

- Magnitud de la diferencia.
- Valor económico.
- Rotación.
- Historial del artículo.
- Antecedentes del depósito.
- Documentación disponible.
- Movimientos pendientes.
- Reservas.
- Devoluciones.
- Roturas.
- Fraccionamientos.
- Transferencias.

El sistema deberá facilitar el análisis sin atribuir automáticamente responsabilidades ni causas a las diferencias.

## 7. Circuito de aprobación

### Responsable
AUDITOR.

### Secuencia operativa

1. El AUDITOR finaliza la revisión.
2. Determina que el resultado es consistente.
3. Registra las observaciones correspondientes.
4. Selecciona Aprobar.
5. El sistema registra usuario, fecha y hora.
6. El estado cambia a APROBADO.
7. El resultado queda disponible para las etapas posteriores.

### Regla fundamental

La aprobación valida el resultado del control físico.

No implica:

- Modificación automática del ERP.
- Autorización automática de descuentos.
- Determinación automática de responsables.
- Cierre automático de las diferencias.

La aprobación del conteo y la regularización de existencias son procesos diferentes.

## 8. Circuito de rechazo y recuento

### Responsable
AUDITOR y CONTADOR.

### Secuencia operativa

1. El AUDITOR identifica inconsistencias.
2. Selecciona Rechazar.
3. Registra el motivo.
4. Determina si corresponde solicitar un recuento.
5. Asigna nuevamente la tarea al CONTADOR o a otro responsable.
6. El sistema genera una nueva instancia de recuento.
7. El CONTADOR realiza una nueva verificación física.
8. Carga el resultado.
9. Entrega el recuento.
10. El AUDITOR analiza el nuevo resultado.

### Reglas obligatorias

- El resultado original no deberá eliminarse.
- El recuento deberá conservar un identificador propio.
- Ambos resultados deberán permanecer vinculados.
- El sistema deberá identificar cuál es el resultado vigente para la revisión.
- El CONTADOR continuará sin visualizar existencias ERP ni diferencias.
- El motivo del rechazo deberá quedar registrado.

La reapertura no deberá borrar ni reemplazar la evidencia histórica.

## 9. Circuito de identificación de diferencias

### Responsable
AUDITOR.

Cuando se detecten diferencias, el sistema deberá permitir generar un registro de novedad.

### Tipos de novedades

- Faltante.
- Sobrante.
- Rotura.
- Pérdida.
- Diferencia documental.
- Movimiento pendiente.
- Reserva vencida o sin respaldo.
- Otras novedades.

### Secuencia operativa

1. El AUDITOR identifica la diferencia.
2. Selecciona el artículo y depósito.
3. Registra el tipo de novedad.
4. Incorpora la descripción del hallazgo.
5. Adjunta evidencia disponible.
6. Solicita explicación o documentación al sector responsable.
7. Establece un plazo de respuesta.
8. Registra las respuestas recibidas.
9. Analiza los antecedentes.
10. Determina el tratamiento correspondiente.

### Límite de responsabilidad

Control de Stock identifica y documenta las diferencias.

La explicación de los hechos operativos, la custodia de mercadería y la justificación de incidentes corresponden a los responsables de los sectores involucrados.

SICEP V2 deberá permitir registrar esas explicaciones sin trasladar automáticamente la responsabilidad operativa a Control de Stock.

## 10. Circuito de legajos

### Responsable
AUDITOR.

### Secuencia operativa

1. Se identifica una novedad que requiere seguimiento.
2. El AUDITOR genera un legajo.
3. El sistema asigna un número único.
4. Se vincula el legajo con el artículo, depósito y control de origen.
5. Se registra el motivo.
6. Se adjuntan las evidencias.
7. Se documentan las solicitudes de explicación.
8. Se incorporan las respuestas recibidas.
9. Se registra la documentación administrativa.
10. Se actualiza el estado del legajo.
11. Se conserva el historial completo.

### Documentación posible

- Informe de diferencia.
- Fotografías.
- Remitos.
- Notas de crédito.
- Comprobantes.
- Autorizaciones.
- Facturas.
- Documentación complementaria.

Los archivos deberán conservar su relación con el legajo y su historial de incorporación.

## 11. Circuito de regularización y ajuste ERP

### Responsable
Según las autorizaciones y responsabilidades internas de MERCOMAT.

### Secuencia operativa

1. El AUDITOR analiza la diferencia.
2. Determina si corresponde solicitar regularización.
3. Genera la solicitud.
4. Incorpora los respaldos necesarios.
5. Registra la autorización correspondiente.
6. La solicitud queda habilitada para su ejecución.
7. El responsable autorizado realiza el ajuste en el ERP.
8. Se incorpora la evidencia de ejecución.
9. Se registra fecha, usuario y referencia del movimiento.
10. El AUDITOR verifica que el ajuste se haya realizado.
11. Se cierra el seguimiento de la regularización.

### Reglas obligatorias

- La diferencia no implica automáticamente una regularización.
- La aprobación del conteo no autoriza por sí sola un ajuste.
- El ajuste deberá contar con respaldo y autorización.
- SICEP no modificará directamente las existencias ERP en esta etapa.
- La ejecución deberá quedar documentada.
- Las diferencias pendientes deberán permanecer identificadas.

## 12. Circuito de cierre

### Responsable
AUDITOR.

Un control podrá considerarse cerrado cuando:

- El conteo haya sido revisado.
- El resultado esté aprobado o tenga el tratamiento definido.
- Las diferencias hayan sido analizadas.
- Las novedades estén documentadas.
- Las regularizaciones correspondientes tengan seguimiento.
- La documentación necesaria esté incorporada.
- Las operaciones pendientes estén identificadas.

El cierre del control no deberá implicar el cierre automático de legajos o regularizaciones que todavía tengan gestiones pendientes.

El sistema deberá permitir identificar controles cerrados con novedades abiertas.

## 13. Circuito de consulta y supervisión

### Responsable
CONSULTA.

Los usuarios con perfil CONSULTA podrán acceder a la información habilitada por el AUDITOR.

Podrán consultar:

- Indicadores.
- Estados de controles.
- Resultados autorizados.
- Reportes.
- Legajos habilitados.
- Información histórica autorizada.

No podrán modificar ni aprobar operaciones.

## 14. Trazabilidad de los circuitos

Todas las etapas deberán registrar como mínimo:

- Identificador del proceso.
- Usuario responsable.
- Fecha y hora.
- Acción realizada.
- Estado anterior.
- Estado nuevo.
- Observaciones.
- Documentación asociada, cuando corresponda.

La bitácora deberá permitir reconstruir el recorrido de cada control desde su creación hasta su cierre.

## 15. Criterios de aceptación operativa

Los circuitos se considerarán correctamente implementados cuando se compruebe que:

1. Un inventario ERP puede importarse y consultarse por depósito.
2. Un AUDITOR puede crear y asignar controles.
3. Un CONTADOR puede ejecutar y entregar un conteo sin visualizar datos ERP.
4. El sistema conserva los resultados originales.
5. El AUDITOR puede aprobar o rechazar.
6. Los recuentos conservan el historial.
7. Las diferencias pueden documentarse.
8. Los legajos permiten incorporar y consultar evidencias.
9. Las regularizaciones tienen seguimiento independiente.
10. Los ajustes ERP no se ejecutan automáticamente.
11. El cierre no elimina gestiones pendientes.
12. La bitácora permite reconstruir las operaciones realizadas.

---

**Documento sujeto a revisión y aprobación de la Jefatura de Control de Stock.**
