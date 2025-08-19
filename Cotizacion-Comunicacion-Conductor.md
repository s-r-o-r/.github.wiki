# Propuesta formal
Solución mixta de llamadas y WhatsApp con IA para capturar hitos de carga/descarga en camiones sin GEsinflot

Autor: Servisofts SRL  
Cliente: ROR (Organización ROR)  
Proyecto: Control Tower – Captura de eventos por IA  
Fecha: 2025-08-19

1) Resumen ejecutivo
Para los camiones que no cuentan con GEsinflot ni app, implementaremos un contacto proactivo al chofer por dos canales:
- Llamadas telefónicas automatizadas con IA (voz).
- Mensajes de WhatsApp con flujos guiados.
El objetivo es confirmar hora prevista de llegada a carga, hora real de carga, ETA a descarga y hora real de descarga, siguiendo el flujo del diagrama (Imagen 1). Todo queda registrado en la Control Tower.

2) Objetivos
- Cobertura de hitos operativos >95% incluyendo flota sin telemetría.
- Confirmación de eventos en menos de 15 minutos promedio.
- Automatizar >70% de los contactos, reduciendo carga del gestor.
- Trazabilidad completa de intentos, respuestas y escalados.

3) Alcance
Incluye:
- Diseño de flujos de voz y WhatsApp con IA.
- Integración con la telefonía de ROR (Orange) mediante la central telefónica de ROR (FreePBX/Asterisk).
- Orquestación de mensajes con n8n en servidores de ROR y API de Servisofts para WhatsApp.
- Conectores con Control Tower para enviar/recibir información de expediciones y guardar los hitos.
- Tablas de parametrización (reintentos, horarios, plantillas, SLA).
- Tableros de indicadores y alertas.
No incluye:
- Costos del operador telefónico, de WhatsApp Business o infraestructura adicional de ROR.
- Cambios en GEsinflot o en apps móviles existentes.

4) Cómo funciona (alto nivel)
- Disparadores: La Control Tower envía eventos (por ejemplo, “sin señal 30 minutos antes de la carga”).
- Voz: Usamos vapi.ai para generar la llamada automática. La llamada sale por la central de ROR y el operador Orange hacia el chofer. La IA hace preguntas simples y confirma la hora entendida.
- WhatsApp: n8n envía un mensaje por la API de Servisofts con plantillas aprobadas. El chofer responde con opciones o una hora. El sistema interpreta y confirma.
- Registro: Cada respuesta se guarda en la Control Tower con fecha/hora, canal y nivel de confianza. Si no hay respuesta, se reintenta o se escala a un gestor humano.

5) Reglas clave del flujo 

<img width="1104" height="588" alt="image" src="https://github.com/user-attachments/assets/fc016276-8ec7-4501-8e54-4aaebcc0ac71" />

- Pre‑carga (sin señal 30 min antes):
  - Pregunta: “¿A qué hora tiene previsto llegar a la carga de [Info expedición]?”
  - Espera de respuesta: 15 minutos.
  - Reintentos: hasta 2 (configurable).
  - Si no responde: se avisa al gestor.
- Post‑carga:
  - Pregunta: “¿A qué hora realizó la carga real?”
  - Luego: “¿A qué hora prevé llegar a la descarga?”
- Post‑descarga:
  - Pregunta: “¿A qué hora realizó la descarga real?”
- Tablas parametrizables:
  - Horarios de contacto, cantidad y espaciado de reintentos, idioma/tono, y orden de canales (por ejemplo, WhatsApp → Voz → Gestor).

6) Integración con Control Tower
- Entrada: la Control Tower envía expedición, chofer, cliente, origen, destino y fechas previstas.
- Salida: devolvemos los hitos confirmados (hora prevista/real), estado del contacto y si fue necesaria intervención de un gestor.
- Se evitan duplicados y se conserva historial para auditoría.
- Instalacion, configuracion y capacitacion en N8n.
<img width="1538" height="514" alt="image" src="https://github.com/user-attachments/assets/59ae2423-77e1-4742-923a-b14c5c0e10f0" />


7) Información que se guarda
- Intentos de contacto (canal, fecha, estado).
- Respuestas del chofer (hora, tipo de hito).
- Quién capturó la información (IA o gestor) y comentarios relevantes.

8) Guiones y plantillas (tono claro y cordial)
- Voz:
  - “Hola [nombre], soy el gestor de tráfico IA de ROR. Sobre la expedición [datos], ¿a qué hora tiene previsto llegar a la carga?”
  - Se confirma la hora entendida antes de guardar.
- WhatsApp:
  - Mensaje de inicio con contexto de la expedición.
  - Respuestas rápidas: “Ahora”, “15 min”, “30 min”, “Otra hora” o formato HH:MM.
  - Instrucción de “STOP” para no recibir más.

9) Privacidad y cumplimiento
- Uso de datos limitado a la operación logística del viaje.
- Mensajería proactiva de WhatsApp solo con plantillas aprobadas.
- Se respeta el derecho del chofer a no continuar y se ofrecen canales de contacto alternativos.
- Tiempos de conservación de datos definidos y revisables con ROR.

10) Indicadores y alertas
- Tasa de contacto por canal.
- Tiempo medio hasta confirmar cada hito.
- Porcentaje de automatización vs. escalado.
- Costo por expedición contactada.
- Alertas por fallas de llamadas o bloqueos de plantillas de WhatsApp.

11) Continuidad del servicio
- Diseño con reintentos y cambio de canal si falla el primero.
- Posibilidad de operar con cuotas y prioridades en picos de demanda.
- Procedimientos de respaldo y recuperación acordados con ROR.

12) Cronograma estimado
- Diseño detallado: 1 semana.
- Piloto con 50–500 expediciones: 2–3 semanas.
- Primera versión productiva (MVP): 4–6 semanas.
- Optimización y escalado: 2 semanas.
Tiempo total: 7–12 semanas (según aprobaciones y accesos).

13) Costos operativos (referenciales, a definir con ROR)
- Minutos de voz del operador de ROR (Orange).
- Uso de vapi.ai (por minuto de llamada).
- Conversaciones de WhatsApp Business (por categoría).
- Servidores existentes de ROR para n8n y almacenamiento.
- Soporte y mantenimiento.

14) Riesgos y mitigaciones
- Plantillas de WhatsApp no aprobadas a tiempo: preparar variantes.
- Baja respuesta del chofer: alternar canales y ajustar horarios.
- Datos ambiguos (por ejemplo, formato de hora): confirmación automática y, si persiste, escalar a gestor.
- Cambios de número del chofer: validaciones y actualizaciones periódicas desde la Control Tower.

15) Próximos pasos
1) Validar con ROR las preguntas, el tono y las plantillas iniciales.
2) Habilitar accesos: telefonía de pruebas, sandbox de WhatsApp y endpoints de la Control Tower.
3) Ejecutar piloto, medir KPIs y ajustar reglas.
4) Aprobar el despliegue y plan de escalado.