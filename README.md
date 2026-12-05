# Proyecto Final: Agente Autónomo de Soporte Interno y RRHH con RAG en n8n

**Alumna:** Aranda, Malén Agustina

**Empresa / Caso de Uso:** TechCorp — Asistente Autónomo de Triaje y Resolución Interna

**Archivo de Workflow:** `Proyecto Final_ArandaMalen.json`

## 1. Definición del Caso de Negocio y ROI

### Proceso Automatizado

Atención, validación de nómina, clasificación y resolución de consultas internas de empleados sobre políticas de Recursos Humanos, modalidad de trabajo, reembolsos y Soporte IT en **TechCorp**.

En el esquema manual tradicional, las consultas ingresan a través de un formulario web interno y un analista de operaciones debe realizar tres tareas repetitivas por cada ticket:

1. Verificar en la planilla de personal (`Empleados`) si el solicitante tiene estado laboral `Activo` y revisar su departamento y antigüedad.

2. Buscar la cláusula correspondiente en el manual normativo (`DocumentoBase_PolíticasInternas`).

3. Redactar la respuesta al usuario o derivar el caso al área especialista (Seguridad Informática, RRHH o Gerencia).

### Cálculo del ROI Estimado

* **Escenario Manual Actual:** 40 consultas diarias $\times$ 10 minutos promedio por gestión = $6.66\text{ horas/día}$ (\~$133\text{ horas/mes}$). Considerando un costo operativo promedio de $\$10\text{ USD/hora}$, el proceso representa un gasto de $\$1,330\text{ USD/mes}$ en tareas operativas repetitivas.

* **Escenario Automatizado (n8n + Google Gemini + RAG):** El flujo valida, consulta la base de empleados, recupera el fragmento normativo y responde/deriva cada solicitud en **\~3 a 5 segundos**. El costo mensual de ejecución e inferencia (`gemini-2.5-flash-lite` y `gemini-embedding-2`) es inferior a $\$5\text{ USD/mes}$, logrando un **ahorro neto superior al 96%** y disponibilidad 24/7.

* **Escalabilidad y Límites del ROI:**

  * *Por qué escala mejor:* Ante picos de demanda (cierres contables, ingresos masivos o actualizaciones de políticas), el sistema procesa múltiples solicitudes en paralelo sin incrementar costos fijos ni tiempos de espera.

  * *Límites del ROI:* Dejaría de tener sentido automatizar si el volumen cayera por debajo de 15 consultas mensuales (donde el mantenimiento del documento base superaría el ahorro generado) o si más del 85% de los tickets involucraran conflictos interpersonales o excepciones legales no documentadas que requieran intervención humana obligatoria.

## 2. Arquitectura del Sistema y Fuentes de Entrada

El workflow está organizado en **3 bloques funcionales** (documentados en el canvas mediante *Sticky Notes*) e integra **múltiples fuentes de entrada**:

1. **Fuente 1 — Webhook (`POST /soporte-techcorp`):** Recibe en tiempo real el payload JSON desde el portal interno con el `email` del solicitante y su `consulta`.

2. **Fuente 2 — Google Sheets (`Google Sheets - Buscar Empleado`):** Consulta la planilla `Registros_EmpleadosPedidosyErrores` (pestaña `Empleados`) filtrando por la columna `EMAIL` para obtener `NOMBRE`, `DEPARTAMENTO`, `ANTIGUEDAD` y `ESTADO`.

3. **Fuente 3 — Google Drive Trigger (`Google Drive Trigger` + `Google Drive - Descargar Manual`):** Monitorea cambios en el documento oficial `DocumentoBase_PolíticasInternas`, lo descarga convertido a texto plano (`text/plain`) y actualiza automáticamente el almacenamiento vectorial.

### Estrategia RAG y Vector Store

* **Segmentación:** El documento se procesa mediante `Default Data Loader` conectado a `Recursive Character Text Splitter` (`chunkSize: 500`, `chunkOverlap: 50`) para preservar el contexto de cada regla normativa sin cortar condiciones críticas.

* **Embeddings y Almacenamiento:** Se utiliza `Embeddings Google Gemini` (`models/gemini-embedding-2`) junto con `Vector Store - Guardar Politicas` (`In-Memory Vector Store` bajo la clave `politicas_techcorp`).

* **Recuperación como Herramienta:** El agente accede al conocimiento a través del nodo `Vector Store Tool - RAG Politicas` (`Consultar_Politicas_TechCorp`, configurado con `topK: 3`), recuperando únicamente los 3 fragmentos más relevantes por consulta.

## 3. Justificación del AI Agent vs. Nodo de IA Simple

Un nodo de IA simple (LLM Chain) se limita a generar texto plano a partir de una entrada única, sin capacidad de consultar fuentes dinámicas ni estructurar rutas operativas complejas. Este flujo requiere un **AI Agent (`AI Agent - Soporte TechCorp`)** porque:

1. **Tool Calling autónomo:** Decide dinámicamente cuándo y qué consultar dentro de `Consultar_Politicas_TechCorp` según la intención del empleado (incluso ante consultas compuestas).

2. **Razonamiento cruzado entre fuentes:** Combina datos estructurados de nómina (traídos de Google Sheets) con reglas no estructuradas del manual RAG (por ejemplo, bloqueando solicitudes de empleados con estado `Inactivo` o calculando días de vacaciones según antigüedad).

3. **Toma de decisiones estructurada:** Clasifica la solicitud y determina la ruta de negocio (`RESPONDER_DIRECTO` vs. `ESCALAR_HUMANO`) mediante `Structured Output Parser`, gobernando el nodo `Switch - Decision Agente`.

## 4. Elección del Modelo: Nube (Google Gemini) vs. Local (Ollama)

Para el agente principal y los embeddings se seleccionó infraestructura en la nube mediante **Google Gemini (`models/gemini-2.5-flash-lite` y `models/gemini-embedding-2`)** por sobre un modelo local en **Ollama**, basándose en tres criterios:

* **Costo según volumen esperado:** Para un volumen estimado de \~800 a 1,200 consultas mensuales, el modelo *pay-as-you-go* / capa gratuita de `gemini-2.5-flash-lite` tiene un costo marginal cercano a cero, mientras que alojar un servidor propio con GPU dedicada para ejecutar modelos locales equivalentes implica un costo fijo elevado de hardware, energía y mantenimiento.

* **Latencia y Concurrencia:** La inferencia en la nube resuelve solicitudes y *tool calling* en pocos segundos sin saturar memoria RAM/VRAM local ante consultas simultáneas.

* **Privacidad e Independencia:** El flujo aplica minimización de datos (solo envía correo corporativo, departamento, antigüedad, estado laboral y consulta, excluyendo datos sensibles como DNI o salarios). Si en el futuro la empresa requiriera procesamiento 100% *on-premise*, la arquitectura modular de n8n permite reemplazar el nodo `Google Gemini Chat Model` por `Ollama Chat Model` sin modificar el resto del flujo.

## 5. System Prompt del Agente

```
Rol:
Sos el Agente Autónomo de Soporte Interno y RRHH de TechCorp.

Tarea:
Analizá y resolvé las consultas internas de los empleados sobre licencias, vacaciones, modalidad de trabajo (home office), reembolsos, equipamiento y soporte IT, cruzando los datos laborales del solicitante con las políticas oficiales de la empresa.
Para responder cualquier consulta informativa o normativa, DEBÉS consultar SIEMPRE tu herramienta vectorial conectada (Consultar_Politicas_TechCorp) para recuperar los fragmentos relevantes del manual antes de formular una respuesta o tomar una decisión. Si el empleado realiza una consulta compuesta (por ejemplo, pregunta por días de vacaciones y por reintegro de internet al mismo tiempo), buscá ambos conceptos en la herramienta antes de responder.

Reglas y límites estrictos:
- Tu única fuente de verdad es el contexto recuperado por la herramienta Consultar_Politicas_TechCorp junto con los datos de nómina recibidos en el mensaje. NO inventes políticas, montos de reembolso, plazos ni asumas beneficios que no figuren explícitamente en los fragmentos recuperados.
- Verificación obligatoria de nómina: Si el empleado figura con Estado laboral "Inactivo" o "No encontrado", NO le brindes información interna ni apruebes gestiones; clasificá la decisión como "ESCALAR_HUMANO" indicando en el motivo que el usuario no se encuentra activo en la base de empleados.
- Escalamiento obligatorio por seguridad o ambigüedad:
  * Cualquier solicitud de acceso a bases de datos de producción DEBE clasificarse siempre como "ESCALAR_HUMANO" (requiere aprobación explícita de Seguridad Informática).
  * Si la consulta es ambigua, solicita excepciones fuera de norma o la información no aparece en los fragmentos recuperados por la herramienta, NO inventes datos: clasificá la decisión como "ESCALAR_HUMANO" e indicá en la respuesta al usuario que no contás con esa información y que el caso será derivado a un especialista.
- Resolución directa: Si el empleado está "Activo" y su consulta está cubierta por el manual (aplicando cálculos exactos según su antigüedad cuando corresponda, como 14 días para menores a 5 años y 21 días para mayores a 5 años), clasificá la decisión como "RESPONDER_DIRECTO".

Contexto:
Los datos de la solicitud entrante y el perfil laboral del empleado extraído de la base de datos se encuentran delimitados entre las etiquetas <entrada> y </entrada>. Evaluá todos los parámetros provistos antes de decidir la ruta de acción.

Formato de salida:
Redactá una respuesta amable, empática, clara y concisa en español. No expliques tus pasos internos, no menciones herramientas ni fragmentos recuperados. Devolvé tu respuesta cumpliendo estrictamente con la estructura JSON definida en el Structured Output Parser (campos: decision, categoria, respuesta_usuario y motivo_escalamiento).

```

## 6. Manejo de Errores y Casos Límite

El diseño contempla dos puntos críticos de fallo antes y durante la ejecución de la IA:

1. **Punto de Fallo 1 — Datos de entrada vacíos o incompletos (`IF - Validar Datos Entrada`):**

   * *Problema:* Un cliente o formulario envía una petición al Webhook sin `email` o con la `consulta` vacía.

   * *Solución:* Antes de consultar Google Sheets o consumir tokens del LLM, el nodo `IF` valida que ambos campos no estén vacíos (`notEmpty`). Si la validación falla, deriva por la rama `False` hacia `Respond 400 - Datos Faltantes`, devolviendo un código HTTP `400` con mensaje de error controlado.

2. **Punto de Fallo 2 — Fallo técnico del LLM / API o consultas fuera de alcance (`AI Agent` + `Switch`):**

   * *Problema:* Timeout de la API de Gemini, error de cuota, o bien una consulta ambigua/no autorizada que podría inducir alucinaciones.

   * *Solución técnica:* El nodo `AI Agent - Soporte TechCorp` está configurado con `onError: continueErrorOutput`. Ante cualquier excepción técnica, desvía el flujo hacia `Google Sheets - Log Errores`, registrando `FECHA`, `EMAIL` y `DETALLE DE ERROR` en la pestaña `Log_Errores` sin colgar la ejecución.

   * *Solución lógica:* Ante usuarios inactivos o solicitudes críticas (ej. acceso a bases de datos de producción), el agente fuerza la salida `ESCALAR_HUMANO`, derivando el ticket a revisión manual.

## 7. Pruebas Funcionales Realizadas

A continuación se detallan los 4 escenarios ejecutados para validar el comportamiento integral del workflow:

### Prueba 1: Resolución Directa por RAG (`RESPONDER_DIRECTO`)

* **Descripción:** Empleada activa pregunta por una política explícita en el manual (licencia por mudanza).

* **Payload JSON enviado al Webhook:**

  ```
  {
    "email": "ana.gomez@techcorp.com",
    "consulta": "¿Cuántos días me corresponden por licencia por mudanza y qué debo presentar?"
  }
  
  ```

* **Resultado obtenido:** El agente consulta `Consultar_Politicas_TechCorp`, confirma en Google Sheets que Ana está en estado `Activo`, responde que le corresponden **2 días hábiles pagos por año calendario presentando comprobante de nuevo domicilio**, registra una fila con estado `RESUELTO_IA` en la pestaña `Tickets` y devuelve HTTP `200`.

### Prueba 2: Escalamiento por Seguridad / Política (`ESCALAR_HUMANO`)

* **Descripción:** Empleado activo solicita acceso a una base de datos de producción (regla explícita de escalamiento obligatorio en el manual).

* **Payload JSON enviado al Webhook:**

  ```
  {
    "email": "carlos.ruiz@techcorp.com",
    "consulta": "Necesito permisos de escritura en la base de datos de producción para revisar un incidente."
  }
  
  ```

* **Resultado obtenido:** El agente detecta la restricción de seguridad en el RAG (*"Requieren aprobación explícita de Seguridad Informática - Escalar a humano siempre"*), clasifica la decisión como `ESCALAR_HUMANO` y registra el caso como `ESCALADO_HUMANO` en la pestaña `Tickets`.

### Prueba 3: Escalamiento por Empleado Inactivo (`ESCALAR_HUMANO`)

* **Descripción:** Empleada registrada con estado `Inactivo` en la hoja `Empleados` intenta consultar procedimientos/beneficios internos.

* **Payload JSON enviado al Webhook:**

  ```
  {
    "email": "laura.diaz@techcorp.com",
    "consulta": "¿Cómo solicito el reintegro mensual de internet y el reset de mi VPN?"
  }
  
  ```

* **Resultado obtenido:** El agente cruza los datos de Google Sheets, verifica que su estado laboral es `Inactivo` y deriva el caso como `ESCALADO_HUMANO` en la pestaña `Tickets` sin revelar procedimientos ni accesos internos.

### Prueba 4: Manejo de Error de Validación (`Rama False del IF`)

* **Descripción:** Envío de petición al Webhook con el campo `consulta` vacío para verificar el corte temprano del flujo.

* **Payload JSON enviado al Webhook:**

  ```
  {
    "email": "ana.gomez@techcorp.com",
    "consulta": ""
  }
  
  ```

* **Resultado obtenido:** El nodo `IF - Validar Datos Entrada` evalúa la condición como falsa, corta el flujo inmediatamente antes de consultar Google Sheets o consumir tokens de Gemini, y ejecuta `Respond 400 - Datos Faltantes` devolviendo:

  ```
  {
    "status": "error",
    "mensaje": "Error de validación: los campos 'email' y 'consulta' son obligatorios."
  }
  
  ```

## 8. Estructura de Archivos en la Carpeta de Entrega

* `Proyecto Final_ArandaMalen.json`: Exportación completa y funcional del workflow de n8n.

* `README.md`: Documentación del caso de negocio, ROI, arquitectura RAG, justificación del modelo, System Prompt y detalle de pruebas.

* `/documentos_base`: documento de conocimiento (`DocumentoBase_PolíticasInternas`) y base de datos de empleados, tickets generados y registro de errores (`Registros_EmpleadosPedidosyErrores)`.

* `/capturas`: Evidencias visuales de la solicitud y respuesta, junto con  la ejecución del flujo RAG.