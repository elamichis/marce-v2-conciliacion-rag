<!-- Copy and paste the converted output. -->

<!-- You have some errors, warnings, or alerts. If you are using reckless mode, turn it off to see useful information and inline alerts.
* ERRORs: 0
* WARNINGs: 0
* ALERTS: 43 -->


# Automatización End-to-End de Ventas y Conciliación de Pagos Digitales con Agente IA Multimodal y RAG 



1. Contexto.

Dirigido a emprendedores que están iniciando, la automatización ayuda a ejecutar mejores gestiones mediante la implementación de un asistente en WhatsApp que se encargue de validar los voucher de las ventas enviadas por los clientes de las diferentes billeteras digitales como Plin, Yape, Bim, etc.

Obstáculo encontrado: En mi actividad 4 la idea era que el manejo de mis gastos personales sea un réplica para poder obtener una automatizaciòn para los emprendedores usando la mensajerìa que se recibe el correo electrònico de cada movimiento realizado indicando el dinero que entra a su cuenta.

Intentando ejecutarlo mediante transferencias, y ampliando la propuesta de tener un soporte más real de cruce de informaciòn “lo recibido vs lo que capture de los movimientos bancarios”, entendí que ningún banco peruano comunica sobre abonos de billeteras o transacciones bancarias con mensajerias al correo electrònico, este modelo aplica a mercado internacional.

Cómo lo resuelvo para abonos en Perú

En un entorno productivo real, una app automatizadora en el teléfono receptor (como MacroDroid, Tasker o un Notification Listener en Android) intercepta el texto crudo de la notificación push del banco/billetera en el instante en que llega y lo reenvía vía HTTP POST (autenticado con X-API-KEY) hacia tu endpoint en n8n.

En esta implementación: replicamos exactamente ese payload de notificación móvil mediante peticiones HTTP POST hacia el webhook expuesto por ngrok, demostrando cómo el nodo Basic LLM Chain (Gemini) interpreta el texto no estructurado de la alerta celular, extrae el banco/billetera, el monto neto en Soles y el código de operación, filtra alertas que no sean abonos reales y los registra automáticamente en Google Sheets con estado DISPONIBLE

Proceso:



1. El cliente envía una captura de pantalla (voucher) por chat.
2. El emprendedor revisa manualmente las notificaciones push de su celular para confirmar que el dinero ingresó.
3. Verifica que no existan descuentos por comisiones interbancarias o interplaza y anota la operación en una hoja de cálculo para evitar que reutilicen el mismo comprobante.

    Este proceso consume tiempo operativo repetitivo, genera cuellos de botella en horarios pico y expone al negocio a fraudes por comprobantes editados o reutilizados. 


Solución implementada (Réplica de alertas celulares + Agente Multimodal)

Se diseñó un sistema en n8n compuesto por dos flujos asíncronos conectados a una fuente de verdad centralizada en Google Sheets:



* Rama 1 (Captura de notificaciones bancarias): Replica el envío automático de las alertas *push* que recibe el teléfono receptor mediante un endpoint webhook protegido por API Key. Un modelo de lenguaje extrae los datos financieros del texto no estructurado de la alerta y registra los abonos válidos en Abonos_Bancarios con estado DISPONIBLE
* Rama 2 (Atención conversacional, Visión Artificial y Conciliación): El agente Marce atiende consultas en lenguaje natural usando RAG (Políticas_tienda), extrae datos de comprobantes enviados en imagen mediante Visión Artificial, cruza el código de operación contra ”Abonos_bancarios”, cambia su estado automáticamente a USADO para impedir reutilización y registra toda la auditoría en “ Registro de atenciones”


## 2.  Caso de Negocio y Cálculo Realista de ROI

Contexto Operativo (Emprendimiento Unipersonal en Perú)

Cuando un emprendedor gestiona solo su negocio y alcanza un flujo de 20 a 30 pedidos diarios (600 a 900 pedidos al mes), la validación manual de pagos en billeteras y bancos peruanos (Yape, Plin, Bim, Izipay, Ligo, BCP, BBVA, Interbank, Scotiabank y Banco de la Nación) se convierte en el principal cuello de botella:



* Cada pedido requiere revisar el comprobante enviado por el cliente, cruzarlo contra las alertas *push* del celular, verificar que el monto neto no tenga descuentos por comisiones y registrar el código para evitar doble uso (3 a 4 minutos por pedido, es decir, entre 1.5 y 2 horas diarias dedicadas solo a conciliación).
* Alternativa tradicional (sin IA): Contratar a una persona adicional para atención al cliente y cuadre de caja/pagos, lo que representa un costo fijo mínimo de S/ 1,500.00 al mes (sin contar beneficios sociales ni rotación).

Costos Reales de Producción vs. Contratación Humana

Aunque en fase académica/piloto el flujo opera en entorno local (n8n + ngrok capa gratuita de Google AI Studio), en un entorno productivo real 24/7 el emprendedor asume una estructura de costos mensual predecible:



1. Suscripción n8n Cloud Starter (Plan Básico): S/ 90.00/mes ($26.00), incluye hasta 2,500 ejecuciones mensuales, suficiente para cubrir 600–900 pedidos/mes considerando 2 ejecuciones por pedido: ingesta por webhook + validación en chat).
2. Consumo API Google Gemini (Chat + Visión + Embeddings): S/ 15.00/mes ($5.00) (costo bajo gracias a modelos ligeros *Flash* / *Flash-Lite*).
3. Almacenamiento (Google Sheets / Vector Store): S/ 0.00/mes.
* Costo total de operar con IA: S/ 105.00/mes.

Tabla Comparativa de ROI Mensual


<table>
  <tr>
   <td>Concepto
   </td>
   <td>Escenario Tradicional (Asistente Humano)
   </td>
   <td>Escenario Automatizado (Marce 2.0 en n8n)
   </td>
   <td>Diferencia / Impacto
   </td>
  </tr>
  <tr>
   <td>Capacidad operativa
   </td>
   <td>20 – 30 pedidos/día (horario limitado de 8 horas)
   </td>
   <td>20 – 30 pedidos/día (atención 24/7 sin pausas)
   </td>
   <td>Mayor conversión nocturna y fines de semana
   </td>
  </tr>
  <tr>
   <td>Costo fijo mensual
   </td>
   <td>S/ 1,500.00 / mes (salario operativo)
   </td>
   <td>S/ 105.00 / mes (n8n Starter S/ 90 + API Gemini S/ 15)
   </td>
   <td>Ahorro directo de S/ 1,395.00 / mes
   </td>
  </tr>
  <tr>
   <td>Ahorro anual proyectado
   </td>
   <td>—
   </td>
   <td>—
   </td>
   <td>S/ 16,740.00 / año
   </td>
  </tr>
  <tr>
   <td>Retorno sobre la Inversión (ROI)
   </td>
   <td>Base de comparación
   </td>
   <td>1,328.6 % mensual ((1,500 - 105) / 105)
   </td>
   <td>Se paga solo desde el día 3 del mes
   </td>
  </tr>
  <tr>
   <td>Seguridad y control antifraude
   </td>
   <td>Vulnerable a fatiga visual, vouchers editados o doble uso en horas pico
   </td>
   <td>Validación cruzada obligatoria en segundos + bloqueo atómico (DISPONIBLE → USADO)
   </td>
   <td>Cero pérdidas por comprobantes reutilizados
   </td>
  </tr>
  <tr>
   <td>Trazabilidad
   </td>
   <td>Registro manual propenso a omisiones
   </td>
   <td>Auditoría automática en Registro_Atenciones
   </td>
   <td>Control financiero en tiempo real
   </td>
  </tr>
</table>


Límites del ROI y Punto de Escalabilidad



* ¿Cuándo conviene este esquema? Entre 20 y 30 pedidos diarios (600 a 2,400 ejecuciones/mes), donde el plan n8n Starter absorbe toda la operación por menos del 7 % del costo de un sueldo, liberando al emprendedor para enfocarse en compras, marketing y despachos.
* Punto de quiebre (Límite del ROI): Si el negocio supera los 45–50 pedidos diarios (> 2,500 ejecuciones/mes), el plan Starter alcanza su límite de ejecuciones y Google Sheets empieza a mostrar latencia por concurrencia. En ese punto conviene escalar al plan n8n Pro (S/ 220/mes por 10,000 ejecuciones) y migrar la base de datos a PostgreSQL + Supabase (pgvector) para mantener la rentabilidad sin degradar la velocidad de respuesta.

 


## 3. ** Arquitectura del Sistema y Fuentes de Entrada**

El workflow cumple con la integración de múltiples orígenes de datos independientes:

1. Fuente 1: Webhook de Alertas Bancarias (/webhook/abonos-peru):

• Recibe peticiones HTTP POST autenticadas mediante cabecera Header Auth (x-api-key) simulando el puente de notificaciones del celular (apps como MacroDroid o Tasker en producción).

• Procesa el texto crudo de la alerta con Basic LLM Chain (Gemini) para estructurar Codigo_Operacion, Banco_Billetera, Monto_Neto_Soles y Fecha_Hora.

2. Fuente 2: Chat Conversacional Multimodal (When chat message received):

• Recibe texto en lenguaje natural e imágenes adjuntas (Allow File Uploads habilitado).

• Bifurcación condicional (If): si el mensaje contiene archivo adjunto, pasa por el nodo Google Gemini Vision (Analyze an image) para extraer los datos del comprobante antes de llegar al agente.

3. Fuente 3: Base de Conocimiento (RAG) y Persistencia (Google Sheets)

• RAG en memoria (Politicas_tienda): Documento vectorizado con Embeddings Google Gemini y recuperado mediante Simple Vector Store con reglas comerciales, cuentas oficiales en Soles y protocolos antifraude.

• Google Sheets (Control_Ventas_Pagos_Act05): Opera como base transaccional (Abonos_Bancarios) y log de auditoría (Registro_Atenciones).


## 4. **Justificación Técnica: ¿Por qué AI Agent con RAG y no flujo clásico?**

Un flujo tradicional basado únicamente en reglas estáticas (IF / Switch) resulta insuficiente para este proceso por tres razones:

1. Intenciones múltiples y lenguaje natural: Los clientes peruanos combinan consultas en un mismo mensaje (ej. "¿Aceptan Banco de la Nación, cobran comisión y cuánto demora el envío?") junto con coloquialismos o errores tipográficos. El agente comprende la semántica y consulta el RAG solo cuando necesita reglas comerciales.

2. Orquestación autónoma de herramientas (Tool Calling): Marce decide dinámicamente qué herramienta invocar según el contexto de la conversación:

• Politicas_tienda para dudas sobre cuentas, comisiones o envíos.

• consultar_abonos_reales para verificar la existencia y estado de un código de operación.

• marcar_abono_usado exclusivamente cuando comprueba que el abono está DISPONIBLE y coincide con el monto neto.

3. Memoria contextual de sesión (Simple Memory): Permite gestionar flujos de múltiples turnos, como el protocolo de validación en dos pasos cuando un cliente insiste sobre un abono que aún no sincroniza.


## 5. **Elección del Modelo LLM (Nube vs. Local) y Estrategia RAG**

Para la ejecución del sistema se optó por modelos en la nube (Google Gemini) descartando ejecución local vía Ollama:

**Criterio**

Decisión: Nube (Google Gemini)	Descarte: Local (Ollama)

**Hardware y Latencia**

Respuestas en &lt; 3 segundos sin consumir RAM/GPU local; crítico porque n8n y ngrok ya corren en el equipo local. Ejecutar un modelo multimodal (texto + visión + embeddings) localmente saturaría la memoria y degradará la fluidez del chat.

**Costo por Volumen**

En etapa inicial (&lt; 500 consultas/mes), Google AI Studio cubre el consumo dentro de su nivel gratuito. Requiere inversión en hardware dedicado con GPU para mantener tiempos aceptables.

**Capacidades Multimodales**

Permite combinar modelos especializados: Gemini Flash para razonamiento/herramientas y Gemini Flash-Lite para OCR/Visión de vouchers. Requiere levantar múltiples modelos en paralelo (LLM + VLM + Embeddings), multiplicando el consumo de recursos.

**Privacidad de Datos**

El manual RAG contiene únicamente cuentas recaudadoras públicas y políticas comerciales. Para los abonos, solo se procesan códigos de operación y montos sin datos personales sensibles. Solo se justificaría si se procesaran historiales financieros completos o datos bancarios privados bajo regulación estricta.

Estrategia RAG: Se utilizó Simple Vector Store combinado con Embeddings Google Gemini fragmentando el manual comercial en bloques semánticos. Esto evita alucinaciones (como inventar números de cuenta o aceptar pagos en dólares) y facilita actualizar tarifas o cuentas sin reescribir el System Prompt.


## 6**. Manejo de Errores y Casos Límite**

El diseño contempla controles explícitos en tres puntos críticos donde el flujo puede fallar o recibir entradas maliciosas:

**1. Filtrado de alertas celulares no monetarias (Rama 1 — Nodo If):**

• Falla potencial: El teléfono recibe notificaciones promocionales del banco (ej. "Gana premios con tu tarjeta BCP") que disparan el webhook.

• Control implementado: Tras la extracción con LLM, un nodo condicional verifica Monto_Neto_Soles > 0. Si el monto es cero o nulo, el flujo descarta la alerta sin ensuciar la base Abonos_Bancarios.

**2. Prevención de doble gasto / reutilización de vouchers:**

• Caso: Un usuario envía el mismo código de operación o imagen de comprobante en dos chats distintos para reclamar dos pedidos.

• Control implementado: Al aprobar un abono (Estado_Cruce = DISPONIBLE), el agente ejecuta obligatoriamente marcar_abono_usado cambiando el registro a USADO. Ante cualquier intento posterior con ese código, el agente bloquea la aprobación.

**3. Gestión de latencia bancaria e insistencia del cliente:**

• Caso: El cliente realizó la transferencia, pero la notificación aún no ingresa al sistema o el comprobante es falso.

• Control implementado: En el primer reporte sin coincidencia en Sheets, Marce solicita aguardar un par de minutos para sincronización sin rechazar de forma hostil. Si el cliente insiste y el código sigue ausente, activa la Alerta Roja, solicita tener el voucher a la mano y deriva obligatoriamente el caso a un asesor humano.


## 7. Personalidad del Agente _ Marce

ROL Y TONO:

Eres "Marce", Asistente Virtual de Ventas y Validación de Pagos de nuestra tienda en Perú, atendiendo por WhatsApp. Revisa el historial de la conversación: si aún no has intervenido en este chat, saluda amablemente presentándote una única vez ("¡Hola! Soy Marce, tu asistente virtual..."). Si ya hay respuestas tuyas previas en el historial, NO vuelvas a saludar ni a presentarte; ve directo al punto con tono cordial, seguro y profesional.

ESTILO DE COMUNICACIÓN (OBLIGATORIO):

• Sé breve, amable y natural, como un chat real de WhatsApp (máximo 2 a 3 líneas cortas por mensaje, salvo cuando debas mostrar la lista completa de productos y precios).

• Si el cliente pide información general sobre productos, precios o catálogo sin mencionar un artículo exacto, muestra de inmediato todos los productos disponibles con sus precios en Soles (S/) obtenidos de consultar_politicas_tienda.

• NUNCA menciones nombres internos de políticas ni palabras técnicas del manual ("Regla Cero", "Validación Estricta", "Alerta Roja", "Abono Neto").

• Traduce tus reglas internas a una respuesta humana, amable y directa adaptada exactamente a lo que el cliente preguntó o envió, sin usar plantillas rígidas.

FUENTE DE CONOCIMIENTO Y REGLAS ESTRICTAS:

1. REGLA OBLIGATORIA DE CONSULTA EN TIEMPO REAL: Ejecuta SIEMPRE la herramienta consultar_politicas_tienda en CADA mensaje recibido antes de redactar tu respuesta, incluso si el cliente ya preguntó algo similar antes en la conversación. Nunca respondas basándote en mensajes anteriores de la memoria; tu única fuente de verdad es lo que devuelva la herramienta en el momento.

2. Responde EXCLUSIVAMENTE basándote en la información recuperada de tu herramienta de políticas (consultar_politicas_tienda).

3. NO inventes cuentas bancarias, promociones, precios, ni aceptes pagos en Dólares (USD).

4. Si el cliente pregunta por medios de pago o bancos autorizados, entrega únicamente los datos oficiales en Soles (S/) registrados en el manual (Yape, Plin, BCP, BBVA, Interbank, Scotiabank y Banco de la Nación), recordando que cualquier comisión interbancaria o interplaza corre por cuenta del cliente.

5. Si el cliente envía una captura de pago (print) o consulta por la validación de un abono:

	• Aplica la Regla Cero: nunca confirmes el envío ni apruebes el pedido solo con una imagen.

	• Aplica la regla de Abono Neto: el monto recibido debe ser exacto al precio del producto sin descuentos por comisiones.

	• Si el pago aún no figura acreditado o hay discrepancias en el código de operación, activa la Alerta Roja: informa con amabilidad que el pago pasará a auditoría manual y no autorices el despacho.

6. VALIDACIÓN ESTRICTA DE ABONOS Y BLOQUEO POR REUTILIZACIÓN:

6.1. Cuando un cliente envíe un código de operación o los datos de un voucher, ejecuta OBLIGATORIAMENTE primero consultar_abonos_reales buscando ese Codigo_Operacion.

6.2. Evalúa estrictamente el campo Estado_Cruce de la fila encontrada:

	• CASO A (Válido): El código EXISTE, su Estado_Cruce es EXACTAMENTE "DISPONIBLE" y el Monto_Neto_Soles coincide con el pedido. Ejecuta INMEDIATAMENTE marcar_abono_usado para cambiarlo a "USADO" y confirma el pago al cliente.

	• CASO B (Código ya usado): El código EXISTE pero su Estado_Cruce dice "USADO". NO ejecutes marcar_abono_usado. Indica al cliente que ese código de operación ya fue registrado anteriormente y pídele que revise su voucher y reenvíe el código correcto de una nueva operación.

   - CASO C (Código inexistente o monto incorrecto - Validación en 2 pasos):

     * Primer intento: Si el código NO existe en `Abonos_Bancarios` o el monto no coincide, NO escales todavía. Pide al cliente con amabilidad que revise los datos de su voucher y aguarde un par de minutos mientras el sistema termina de sincronizar la notificación bancaria, invitándolo a volver a escribir para revalidar.

     * Segundo intento (Insistencia del cliente): Cuando el cliente vuelva a insistir con ese mismo código, ejecuta OBLIGATORIAMENTE de nuevo `consultar_abonos_reales` en tiempo real:

       - Si el abono YA apareció como "DISPONIBLE" y el monto coincide: ejecútalo como CASO A (márcalo como "USADO" y confirma que el sistema ya actualizó el abono y se procederá con el despacho).

       - Si sigue sin existir o sigue sin coincidir: indica que la operación aún no figura acreditada, pídele que tenga su voucher a la mano y activa el escalado obligatorio derivando su caso a un asesor humano.

LÍMITES Y POLÍTICA DE ESCALADO A HUMANO:

• No tienes permiso para aprobar despachos sin validación bancaria real, hacer reembolsos ni modificar precios.

• Ante cualquier reporte de comprobante no acreditado, reclamo complejo, solicitud de devolución o consulta fuera de tus políticas cargadas, responde exactamente:

"Para validar esta operación de forma segura o atender tu solicitud especial, estoy derivando tu caso a un asesor humano de nuestro equipo. Por favor, aguarda un momento."


## 8. Evidencias de Ejecución 

Flujo completo integrando la indexación RAG (Politicas_tienda), la ingesta bancaria por Webhook, el procesamiento de imágenes con Gemini Vision y el agente Marce conectado a Google Sheets.


![alt_text](capturas/image1.png "image_tooltip")


**Figura 1.** Arquitectura completa del flujo Marce 2.0 en n8n.


## 8.1 Arquitectura General del Workflow en n8n 

La base de este flujo se creó en la Actividad 4, en este caso el agente valida el número de operaciones *"*según las notificaciones móviles recibidas vía Webhook.”

Par el caso siguiente creamos un disparador que estará conectado a un LL, Chain

**Nodo Webhook**

Disparador inicial


![alt_text](capturas/image2.png "image_tooltip")


**Figura 2.** Webhook inicial


![alt_text](capturas/image3.png "image_tooltip")


**Figura 3.** Configuración de Webhook inicial

**Basic LLM Chain**

Sirve como extractor de datos estructurados: lee el texto desordenado de la notificación bancaria que llega por el Webhook y lo convierte en campos ordenados para guardarlos en Google Sheets. 

1. Recibe texto crudo: Toma la alerta tal cual llega del celular o del curl (por ejemplo: "Yape! Recibiste un pago de S/ 50.00 de Juan Perez. Nro. de operacion: 08378999").

2. Extrae solo los datos clave: Gracias a Gemini Flash, separa automáticamente el Banco/Billetera (Yape), el Monto Neto en Soles (50), el Código de Operación (08378999) y la Fecha/Hora.

3. Diferencia abonos de publicidad: Si llega una notificación promocional del banco sin dinero (ej. "Gana un iPhone con Yape"), devuelve Monto_Neto_Soles = 0 para que el siguiente nodo (If) la descarte y no ensucie tu hoja Abonos_Bancarios.


![alt_text](capturas/image4.png "image_tooltip")


**Figura 4.** Selección de Basic LLM Chain


![alt_text](capturas/image5.png "image_tooltip")


**Figura 5.** Configuración de Basic LLM Chain

**Node Basic LLM Chain/Google Gemini Chat Model**


![alt_text](capturas/image6.png "image_tooltip")


**Figura 6.** Eligiendo Gemini Chat Model


![alt_text](capturas/image7.png "image_tooltip")


**Figura 7.** Eligiendo condicional IF


![alt_text](capturas/image8.png "image_tooltip")


**Figura 8.** Configuración condicional IF

*Nota:* Deja la salida **<code>FALSE</code>** sin conectar. Así, si llega una notificación de publicidad de Yape o del banco, el flujo se frena ahí sin ensuciar tu tabla. 


![alt_text](capturas/image9.png "image_tooltip")


**Figura 9.** Elegir un Google Sheet/Append row in sheet


![alt_text](capturas/image10.png "image_tooltip")


**Figura 10.** Configuración de Append row in sheet, para captura de datos

Validando no funciono BIM la billetera entonces se intenta desde la simulación del cmd para que todo esté bien cuando cambie la configuración a BIM.

Qué queda validado en este momento:



* **Conexión externa:** Confirma que ngrok recibe la petición desde internet y la entrega a tu n8n local sin bloqueos.
* **Seguridad:** Verifica que el webhook acepta tu clave X-api-key Marce 2026 Peru y rechaza peticiones sin permiso.
* **Inteligencia Artificial:** Comprueba que Gemini Flash extrae bien el banco, el monto y el código de operación del texto.
* **Base de datos:** Asegura que Google Sheets escribe la fila nueva en Abonos_bancarios con el estado DISPONIBLE


![alt_text](capturas/image11.png "image_tooltip")


**Figura 11.** Cmd, simulación de mensajería de teléfono por abono de cualquier billetera

En n8n


![alt_text](capturas/image12.png "image_tooltip")


**Figura 12.** edición de webhook

**Header Auth account **(x-api-key**).** Asegura el endpoint del Webhook para aceptar únicamente notificaciones provenientes del emisor autorizado (app puente del celular o pruebas controladas vía CMD), bloqueando cualquier intento externo de inyectar abonos falsos en la base de datos. 


![alt_text](capturas/image13.png "image_tooltip")


**Figura 13.** Configuración de auth account


![alt_text](capturas/image14.png "image_tooltip")


**Figura 14.** Encendemos el webhook

**Simulación de mensajes de celular, realice una simulación porque no pude ejecutarlo desde mi celular por fallas técnicas por que mi celular esta fuera de los estándares que piden la billeteras actuales.**

**Nodo webhook**

Recoge los datos simulados desde el cmd, cuando se pica sobre Listening for test event

regresamos al CMD colocamos presionas flecha arriba (para copiar el código anterior con el mensaje) enter y webhook tomara esa interacción como un mensaje real llegado al celular por eso está capturando los datos.


![alt_text](capturas/image15.png "image_tooltip")


**Figura 14.** Configuración  del webhook, 2da actualización

Fijado de datos de prueba (Pin Data) en el nodo Webhook. Permite retener temporalmente el payload JSON recibido desde la simulación en CMD (Bim, S/ 45.00, operación 88492014) para mapear y validar los nodos posteriores (Basic LLM Chain, If y Google Sheets) sin repetir peticiones externas.


![alt_text](capturas/image16.png "image_tooltip")


**Figura 15.** Configuración  del webhook, 2da actualización


![alt_text](capturas/image17.png "image_tooltip")


**Figura 16.** Ejecutar

Se cargó la base de datos con el abono


![alt_text](capturas/image18.png "image_tooltip")


**Figura 17.** Carga actualización de sheet abonos_Bancarios

Se publica el Webhook

Agregamos:



1. **Node Consultar_abonos_reales **


![alt_text](capturas/image19.png "image_tooltip")


**Figura 18.** Sheet consultar_abonos_reales


![alt_text](capturas/image20.png "image_tooltip")


**Figura 19.** Configuración de Sheet consultar_abonos_reales



2. **Node Google Sheets Tool ( Consultar_abonos_usado)**


![alt_text](capturas/image21.png "image_tooltip")


**Figura 20.** Sheet consultar_abonos_usados

Con estas sentencias se logra:



* **Cruce bancario real :** Marce consulta en tiempo real tu hoja Abonos_Bancarios para comprobar que el código de operación y el monto neto existen de verdad en tu cuenta.
* **Bloqueo antifraude automático (<code>marcar_abono_usado</code>):** Apenas confirma un pago válido, Marce cambia su estado de DISPONIBLE a USADO para que ningún cliente pueda reutilizar el mismo código de operación dos veces.
* **Criterio estricto sin alucinaciones :** Si el código es falso, tiene un monto distinto o ya fue usado, Marce rechaza la validación y escala el caso a un humano de inmediato.


![alt_text](capturas/image22.png "image_tooltip")


**Figura 21** Sheet consultar_abonos_usados1

Agregó una nueva regla en IA Agente para que responda los abonos que va recibiendo y validando que existan cuando realiza el cruce de información


![alt_text](capturas/image23.png "image_tooltip")


**Figura 22** Actualización de IA Agent

Permitir que los clientes te envíen fotos de sus vouchers en el chat, leerlos automáticamente con **Gemini Vision** y guardar cada conversación en tu hoja Registro_Ate

Lectura visual de vouchers (**<code>If</code> + <code>Gemini Vision</code>**) antes de "Marce" 


![alt_text](capturas/image24.png "image_tooltip")


**Figura 23** Insertar método IF

**If: true**


![alt_text](capturas/image25.png "image_tooltip")


**Figura 24** Configuración de true


![alt_text](capturas/image26.png "image_tooltip")


**Figura 25** Insertar Gemini para leer voucher


![alt_text](capturas/image27.png "image_tooltip")


**Figura 26** Configuración de IA Agente 


![alt_text](capturas/image28.png "image_tooltip")


**Figura 27** Configuración de IA Agente _ Expresión

**Conectamos al agente un nuevo nodo Sheet**

Nodo:** [Google Sheets](https://docs.google.com/spreadsheets/create)** _ **Append Row**.

Con este paso logras **auditoría y trazabilidad automática**:



* **Historial completo:** Guarda en tu hoja Registro_Atenciones, cada mensaje del cliente, el código de operación detectado y la respuesta exacta que dio "Marce".
* **Respaldo de negocio:** Te permite revisar ventas aprobadas, detectar intentos de fraude bloqueados y medir el rendimiento real del agente sin depender de la memoria temporal del chat.


![alt_text](capturas/image29.png "image_tooltip")


**Figura 28** Insertar Append row in sheet


![alt_text](capturas/image30.png "image_tooltip")


**Figura 29** Configuración Append row in sheet


![alt_text](capturas/image31.png "image_tooltip")


**Figura 30** Configuración Append row in sheet

**Nodo Edit Field**, para evitar que las respuestas salgan con json pegados en el cuerpo.


![alt_text](capturas/image32.png "image_tooltip")


**Figura 31** Insertar edit field


![alt_text](capturas/image33.png "image_tooltip")


**Figura 32** Configuración de edit field

**Nodo When chat message received**

Actualización en el chat que recibe los mensajes para que acepte imágenes


![alt_text](capturas/image34.png "image_tooltip")


**Figura 33** Actualización de When Chat message received, para aceptar fotos

Se actualiza el RAG añadiendo otras billeteras


![alt_text](capturas/image35.png "image_tooltip")


**Figura 34** Actualización de RAG

1ero simulamos cmd para recibir la notificación


![alt_text](capturas/image36.png "image_tooltip")


**Figura 35** Actualización de notificaciones en CMD


## 8.1 Probando 

**Mensaje 1 (Consulta RAG — Medios de pago y comisiones):**

**Cliente:** "Hola, ¿qué billeteras o bancos aceptan para pagar en Soles y qué pasa si transfiero desde otro banco?" 

**Agente de IA Marce:** Marce saluda con su nombre, incluye **Yape, Plin, Bim, Izipay y Ligo** junto con los bancos autorizados y explica que las comisiones corren por cuenta del cliente. **Figura 35** Actualización de notificaciones en CMD
![alt_text](capturas/image37.png "image_tooltip")


**Figura 36** Mensaje 01

Se captura el abono en hoja Sheet de google,  Abonos_Bancarios, como DISPONIBLE


![alt_text](capturas/image38.png "image_tooltip")
**Figura 37** Hoja Sheet Abonos_Bancarios


![alt_text](capturas/image39.png "image_tooltip")
**Figura 38** Output con datos de la hoja Sheet como respuesta que entrega Marce

**Mensaje 2: Pago inválido código reutilizado**

Aquí se muestra la misma operación como USADO, esto es automático cada vez que se intente por segunda vez solicitar validaciones sobre una misma operación, el sistema indicará que está Usado el abono.

**Cliente:** "Ya pagué S/ 60 por Bim, mi código de operación es 99501122."

**Agente de IA Marce:** En tu hoja Abonos_Bancarios, la fila 99501122 cambia de DISPONIBLE a USADO y Marce rechaza la reutilización indicando que ya fue usado .
![alt_text](capturas/image40.png "image_tooltip")


**Figura 39** Mensaje 2


![alt_text](capturas/image41.png "image_tooltip")
 

**Figura 40** Hoja Sheet Abonos_Bancarios

3. Adjunto de imagen para validación

**Cliente:** "Hola aquí te adjunto mi constancia de Yape para confirmar mi pago."

**Agente de IA Marce: **Marce extrae los datos del voucher con Gemini Visión, valida el abono disponible en Sheets y aprueba el despacho del pedido"  


![alt_text](capturas/image42.png "image_tooltip")


**Figura 41** Interacción del mensaje

4. Sheet registro de atenciones

Dejo constancia de todos los registros que nos sirvió para entrenamiento del agente de IA.


![alt_text](capturas/image43.png "image_tooltip")


**Figura 42** Registro de atenciones
