# Sonido & Producción Aura C.A. — Agente RAG de Cotizaciones de Eventos

## 1. Caso de negocio y propuesta de valor
**Sonido & Producción Aura C.A.** gestiona cotizaciones para eventos sociales, corporativos y producciones audiovisuales/DJ (sonido profesional, iluminación y disponibilidad de equipos por fecha). Anteriormente, revisar disponibilidad en planillas, consultar el pronóstico del clima, aplicar políticas comerciales y redactar propuestas por correo requería trabajo manual repetitivo y demoras en la respuesta al cliente.

Este flujo automatizado en **n8n** recibe las solicitudes vía **Webhook**, valida los datos mínimos de contacto y consulta (`cliente_email` y `consulta`), verifica la disponibilidad de equipos en Google Sheets filtrando por fecha exacta, consulta el pronóstico del clima, recupera políticas comerciales mediante **RAG (Retrieval-Augmented Generation)** y genera una respuesta estructurada que se registra en Google Sheets, se envía por Gmail y se responde al Webhook.

## 2. ROI cuantitativo estimado
Supuesto operativo conservador de **40 solicitudes de cotización al mes** (aproximadamente 10 por semana):
* **Tiempo manual previo por cotización:** ~25 minutos (revisar agenda, clima, políticas, armar presupuesto y redactar correo) = **16,7 horas/mes**.
* **Tiempo con automatización:** ~3 minutos de revisión/supervisión por cotización = **2,0 horas/mes**.
* **Ahorro de tiempo operativo:** **~14,7 horas/mes** (~176 horas/año), liberando capacidad comercial para cerrar más fechas.
* **Impacto en conversión y costos:** respuesta inmediata y consistente con políticas comerciales, reduciendo errores de cotización o choques de fecha y manteniendo costos de APIs/cloud bajos frente al valor de un solo evento cotizado a tiempo.

## 3. Justificación de arquitectura: Nube vs. Local
Se utiliza **n8n Cloud** junto con modelos alojados en la nube (**Google Gemini**) en lugar de una instalación local dedicada para producción:
* **Disponibilidad 24/7 y webhooks públicos:** las solicitudes de cotización pueden llegar en cualquier momento sin depender de que una computadora personal esté encendida ni de exponer puertos de red locales.
* **Mantenimiento y escalabilidad:** evita administrar entornos locales, actualizaciones o caídas de hardware durante eventos o fines de semana.
* *(Nota: para prototipos o pruebas privadas de bajo costo puede evaluarse ejecución local, pero para atención continua de cotizaciones la nube ofrece mayor disponibilidad operativa).*

## 4. ¿Por qué RAG (y no un LLM sin recuperación) y elección del Vector Store / Embeddings
* **Por qué RAG y no solo un prompt:** las políticas comerciales, tarifas, condiciones de reserva, logística de equipos y reglas de cancelación/clima pueden cambiar o ampliarse sin reentrenar el modelo. Con **RAG** (`Cargar Políticas RAG` → `Default Data Loader` → `Recursive Character Text Splitter` → `Embeddings Google Gemini` → `Simple Vector Store`), el agente consulta fragmentos relevantes de las políticas vigentes antes de responder, reduciendo alucinaciones.
* **Elección de Vector Store y Embeddings:** se emplea **Embeddings Google Gemini** para vectorizar las políticas y **Simple Vector Store** por su simplicidad y rapidez de implementación en el entorno del curso.
  * **Limitación conocida y mitigación:** `Simple Vector Store` reside en memoria, por lo que si se reinicia la instancia o se limpia el contexto en memoria, debe recargarse mediante el disparador de carga de políticas (`Cargar Políticas RAG`). En una evolución a producción persistente se recomienda migrar a un almacén vectorial externo persistente (como Supabase/pgvector o Pinecone).

## 5. Control de entradas, salidas y manejo de excepciones (2+ puntos)
1. **Validación de entrada y control de filas (`If` + `Get row(s) in sheet`):** se valida que existan datos mínimos (`cliente_email` y `consulta`) derivando a `Respond Error` si faltan, y se filtra la hoja de disponibilidad por la fecha del evento para evitar multiplicar la ejecución por múltiples filas de la agenda.
2. **Reintentos y continuidad ante fallos en servicios externos (`HTTP Request` y `AI Agent`):** se configuran reintentos (*Retry On Fail*) en nodos de red/IA para absorber fallos transitorios de conexión o latencia.
3. **Captura global de errores (`Error Trigger`):** se incorpora un flujo de captura con `Error Trigger` conectado a notificación por correo (`Send a message`) para alertar cuando ocurre una excepción no controlada en el workflow.

## 6. Evidencias de ejecución
A continuación se muestra la ejecución completa del flujo en n8n:

![Ejecución exitosa en n8n](capturas/ejecucion-exitosa.png)

## 7. System Prompt del agente
```text
Eres el asistente comercial y de operaciones de Sonido & Producción Aura C.A.
Tu función es evaluar solicitudes de cotización de eventos (sonido, DJ, iluminación y producción) utilizando:
1. Los datos del cliente y del evento recibidos en la solicitud.
2. La disponibilidad de equipos consultada en Google Sheets para la fecha solicitada.
3. El pronóstico del clima obtenido para evaluar si el evento es al aire libre o en espacio cerrado y qué recomendaciones logísticas aplican.
4. La base de conocimiento de políticas comerciales (vía RAG) para respetar precios, condiciones, anticipos, horarios y restricciones.

Reglas de respuesta:
- Consulta siempre las políticas comerciales en la base RAG antes de emitir una cotización o condición.
- Si falta información crítica para cotizar (fecha, lugar/espacio, cantidad de asistentes o servicios requeridos), indícalo claramente.
- Mantén un tono profesional, claro y orientado a cerrar la cotización.
- Devuelve la información estructurada según el esquema requerido (acción/estado, resumen, cotización o datos faltantes y recomendaciones).
```
