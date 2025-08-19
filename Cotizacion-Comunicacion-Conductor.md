# Propuesta formal
Solución mixta de llamadas y WhatsApp con IA para capturar hitos de carga/descarga en camiones sin GEsinflot

Autor: Servisofts SRL  
Cliente: ROR (Organización ROR)  https://github.com/s-r-o-r/.github/wiki/Cotizacion-Comunicacion-Conductor/_edit
Proyecto: Control Tower – Captura de eventos por IA  
Fecha: 2025-08-19

## 1) Resumen ejecutivo
Para los camiones que no cuentan con GEsinflot ni app, implementaremos un contacto proactivo al chofer por dos canales:
- Llamadas telefónicas automatizadas con IA (voz).
- Mensajes de WhatsApp con flujos guiados.
El objetivo es confirmar hora prevista de llegada a carga, hora real de carga, ETA a descarga y hora real de descarga, siguiendo el flujo del diagrama (Imagen 1). Todo queda registrado en la Control Tower.

## 2) Objetivos
- Cobertura de hitos operativos >95% incluyendo flota sin telemetría.
- Confirmación de eventos en menos de 15 minutos promedio.
- Automatizar >70% de los contactos, reduciendo carga del gestor.
- Trazabilidad completa de intentos, respuestas y escalados.

## 3) Alcance
Incluye:
- Diseño de flujos de voz y WhatsApp con IA.
- Integración con la telefonía de ROR (Orange) mediante la central telefónica de ROR (FreePBX/Asterisk).
- Orquestación de mensajes con n8n en servidores de ROR y API de Servisofts para WhatsApp.
- Conectores con Control Tower para enviar/recibir información de expediciones y guardar los hitos.
- Tablas de parametrización (reintentos, horarios, plantillas).
- Tableros de indicadores y alertas.
No incluye:
- Costos del operador telefónico, de WhatsApp Business o infraestructura adicional de ROR.
- Cambios en GEsinflot o en apps móviles existentes.

## 4) Cómo funciona (alto nivel)
- Disparadores: La Control Tower envía eventos al flujo n8n (por ejemplo, “sin señal 30 minutos antes de la carga”).
- Se configura el flujo n8n para recepcionar los eventos y realizar su respectivo procedimiento, a seleccion del cliente, ya sea llamada o mensaje de whatsapp.
- Voz: Usamos vapi.ai para generar la llamada automática. La llamada sale por la central de ROR y el operador Orange hacia el chofer. La IA hace preguntas simples y confirma la hora entendida.
- WhatsApp: n8n envía un mensaje por la API de Servisofts. El chofer responde con opciones o una hora. El sistema interpreta y confirma.
- Registro: Cada respuesta se guarda en la Control Tower con fecha/hora, canal y nivel de confianza. Si no hay respuesta, se reintenta o se escala a un gestor humano.

## 5) Reglas clave del flujo 

<img width="1104" height="588" alt="image" src="https://github.com/user-attachments/assets/fc016276-8ec7-4501-8e54-4aaebcc0ac71" />


- Flujo parametrizable, El flujo podra ser parametrizado mendiante N8n, en el cual se podra escojer llamadas o mensajes de texto en el orden y horario necesario.

## 6) Integración con Control Tower
- Entrada: la Control Tower envía expedición, chofer, cliente, origen, destino y fechas previstas.
- Salida: devolvemos los hitos confirmados (hora prevista/real), estado del contacto y si fue necesaria intervención de un gestor.
- Se evitan duplicados y se conserva historial para auditoría.
- Instalacion, configuracion y capacitacion en N8n.
<img width="1538" height="514" alt="image" src="https://github.com/user-attachments/assets/59ae2423-77e1-4742-923a-b14c5c0e10f0" />


## 7) Información que se guarda
- Intentos de contacto (canal, fecha, estado).
- Respuestas del chofer (hora, tipo de hito).
- Quién capturó la información (IA o gestor) y comentarios relevantes.

## 8) Guiones y plantillas 

### Voz:
  - COnfiguracion avanzada de Voz usando 11labs
  - Configuracion de plantilla parametrizable.

### WhatsApp:
  - Configuracion de plantilla parametrizable.
  - Reconocimiento de mensajes de texto, voz, imagenes, sticker y emojis.

## 9) Indicadores y alertas
- Tasa de contacto por canal.
- Tiempo medio hasta confirmar cada hito.
- Porcentaje de automatización vs. escalado.
- Costo por expedición contactada.
- Alertas por fallas de llamadas o bloqueos de plantillas de WhatsApp.


## 10) Cronograma estimado
- Diseño detallado: 1 semana.
- Piloto con 50–500 expediciones: 2–3 semanas.
- Primera versión productiva (MVP): 4–6 semanas.
- Optimización y escalado: 2 semanas.
Tiempo total: 7–12 semanas (según aprobaciones y accesos).

## 11) Costos operativos (referenciales, a definir con ROR)

#### LLamadas

|Producto                |Descripcion               |Precio         |
|------------------------|--------------------------|---------------|
|Orange Operador de ROR  |LLamadas movil            | XX/minuto     |
|Freepbx                 |Central de llamadas asterisk| free     |
|Vapi.ai                 |Integrador y emulador de voz| XX/minuto     |

#### Whatsapp

|Producto                |Descripcion               |Precio         |
|------------------------|--------------------------|---------------|
|wpp.servisofts          |Integrador whatsapp       | free          |
|N8n                     |Flujo de integracion general| free     |
|⚠️                     |Existe posibilidad de baneo en masivos| free     |


### En caso de querer la api oficial de whatsapp Bussines

|Producto                |Descripcion               |Precio         |
|------------------------|--------------------------|---------------|
|Whstasspp busines       |Integrador whatsapp       | XX/Ventana de contexto|

#### Whatsapp RPA

|Producto                |Descripcion               |Precio         |
|------------------------|--------------------------|---------------|
|wpp.servisofts RPA          |Integrador whatsapp RPA      | free          |
|N8n                     |Flujo de integracion general| free     |


## 12) Costos de desarrollo e implementacion

|Producto                |Descripcion               |Precio               |
|------------------------|--------------------------|--------------------|
|N8n                     |Instalacion y configuracion en los servidores de ror      | EUR 500 |
|Vapi                     |Configuracion de prompt y webhook      | EUR 200 |
|FreePBX                  |Configuracion e instalacion en los servidores de ror      | EUR 500 |
|Integracion telefonia IP (Orange)                  |Configuracion e instalacion en los servidores de ror      | EUR 500 |


### Es opcional uno de los siguientes wathsapp

|Producto                |Descripcion               |Precio               |
|------------------------|--------------------------|--------------------|
|whastsapp servisofts API (Opcional)|Configuracion e instalacion en los servidores de ror      | EUR 500 |
|whastsapp Bussines Meta (Opcional)|Configuracion       | EUR 500 |
|whastsapp Servisofts RPA (Opcional)|Configuracion       | EUR 500 |

![ezgif-85c7705c7cf9a1](https://github.com/user-attachments/assets/96307d37-145b-42c7-8db5-6632e4f46bd9)

