# Propuesta formal
Solución Checklist app para capturar estado de la tractora, remolques y documentación del chofer.

Autor: Servisofts SRL  
Cliente: ROR (Organización ROR)  
Proyecto: Control Tower – Check List Integral  
Fecha: 2025-08-21

## 1) Resumen ejecutivo
La aplicación obligará al chofer a completar un **checklist digital** antes de continuar la expedición.  
El flujo incluye selección de remolque(s), revisión de la tractora, fotografías obligatorias u opcionales y validación de documentación (permiso de circulación, tarjeta de transporte, etc.).  
Además, se habilita la gestión de **incidencias en expediciones** y **siniestros de vehículos**, todo enlazado con la Control Tower para trazabilidad completa.

## 2) Objetivos
- Asegurar que **100% de las expediciones** inician con checklist validado.
- Registrar estado de tractora y remolques con evidencia fotográfica.
- Reducir riesgos de fallos mecánicos o sanciones por documentación vencida.
- Unificar gestión de **incidencias de expedición** y **siniestros de vehículos** en una sola app.

## 3) Alcance
Incluye:
- Desarrollo del módulo **Checklist digital** (tractora y remolques).
- Parametrización de reglas de obligatoriedad (primer uso, cada 15 días, antes de expedición).
- Captura de fotos y asociación automática al ítem checklist.
- Validación de documentación obligatoria (circulación, transporte, licencias, tarjetas).
- Registro de incidencias de expedición con fotos y comentarios.
- Registro de siniestros de vehículo fuera de expedición.
- Integración con Control Tower para trazabilidad y auditoría.
No incluye:
- Integración con sistemas externos de seguros.
- Costos de almacenamiento en la nube fuera de ROR.

## 4) Cómo funciona (alto nivel)
- **Inicio de expedición**: si el checklist no está realizado, aparece aviso y no se puede continuar hasta completarlo.
- **Selección**: el chofer elige remolque asignado y accede a checklist de tractora y/o remolque(s).
- **Checklist**:
  - Ítems con opción de marcar “ok” o “incidencia”.
  - Fotos asociadas automáticamente al ítem (ej. frontal, trasera, lateral, interior).
  - Campo de observaciones/incidencias.
- **Validación de documentación**: carga o confirmación de documentos (tarjetas, licencias, telepeajes, sellos).
- **Confirmación**: al pulsar Aceptar, se inicia subida de fotos y datos al servidor.
- **Incidencias**: desde la expedición se pueden detallar incidencias con tipo (mojada, volcada, no pedida, movida, otros), texto y fotos.
- **Siniestros**: acceso independiente para registrar roturas o averías del vehículo no ligadas a expedición.

## 5) Reglas clave del flujo
- Checklist **obligatorio**: sin completarlo no se permite continuar expedición.
- Si hay dos remolques, aparecen dos iconos (checklist por remolque).
- Revisión:
  - Primera vez que se engancha.
  - Cada 15 días si no se ha soltado.
- Fotos parametrizables: pueden ser obligatorias u opcionales.
- Mensaje de espera hasta que se suban todas las fotos al servidor.

## 6) Integración con Control Tower
- Entrada: la Control Tower asigna expedición, conductor, matrícula y remolques.
- Salida: checklist validado, incidencias y siniestros con evidencias.
- Conservación de historial y auditoría completa.
- Configuración de reglas en tabla parametrizable (ej. frecuencia de checklist, fotos obligatorias, campos requeridos).



## 7) Información que se guarda
- Checklist completado (fecha, chofer, vehículo, remolques).
- Ítems validados y fotos asociadas.
- Documentación confirmada o pendiente.
- Incidencias de expedición con fotos y descripción.
- Siniestros de vehículos con evidencias.
- Estado de sincronización (pendiente, enviado, confirmado).

## 8) Guiones y plantillas
- **Checklist tractora y remolque**: ítems definidos por ROR y configurables en tabla de parámetros.
- **Documentación**: plantillas de validación por tipo (tarjeta transporte, licencia comunitaria, tarjetas de combustible).
- **Incidencias**: desplegable parametrizable y campo de texto libre.
- **Siniestros**: formulario estándar con fotos.

## 9) Indicadores y alertas
- % expediciones con checklist completado en tiempo.
- Nº de incidencias por tipo y vehículo.
- Tiempo medio de carga de checklist (desde inicio hasta confirmación).
- Alertas por documentación vencida.
- Alertas por checklist no realizado.

## 10) Cronograma estimado

**Tiempo total: 4 semanas.**

## 11) Costo de desarrollo e implementación

| Nº | Concepto                                    | Descripción                                                                 | Estimado (Semanas) |
|----|---------------------------------------------|-----------------------------------------------------------------------------|--------------------|
| 1  | Diseño y parametrización inicial            | Definición de ítems, tablas de configuración y reglas                       |                   |
| 2  | Desarrollo checklist tractora/remolque      | Implementación de flujo checklist, selección de remolque y validaciones     |                   |
| 3  | Módulo de documentación                     | Validación y registro de documentos obligatorios                            |                   |
| 4  | Captura y gestión de fotos                  | Implementación de evidencias fotográficas y asociación automática           |                   |
| 5  | Módulo incidencias de expedición            | Registro, clasificación y evidencias de incidencias                         |                   |
| 6  | Módulo siniestros                           | Registro independiente de averías o roturas del vehículo                    |                   |
| 7  | Integración con Control Tower               | Conectores de entrada y salida, sincronización con expediciones             |                   |
| 8  | Pruebas piloto y ajustes                    | Implementación piloto, pruebas funcionales y corrección de errores          | 4 Semanas                  |
| **Total aproximado** |                           |                                                                             | **3.000 EUR**      |
<img width="436" height="852" alt="00-login-4" src="https://github.com/user-attachments/assets/f74584f4-cd1a-4e03-9ef2-dd15a1313582" />
<img width="436" height="852" alt="00-login-3" src="https://github.com/user-attachments/assets/ac34fe2b-e195-406d-88fc-d3550b9be7bd" />
<img width="436" height="852" alt="00-login-2" src="https://github.com/user-attachments/assets/48ed1334-e0a1-4822-9927-1edfdda5f6e1" />
<img width="436" height="852" alt="00-login-1" src="https://github.com/user-attachments/assets/83590419-5b29-4a9c-92be-9d548ceca2c0" />
<img width="436" height="852" alt="00-login" src="https://github.com/user-attachments/assets/02c72668-e685-48d1-a130-50a684c2332d" />

