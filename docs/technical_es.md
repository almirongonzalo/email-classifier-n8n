## Sistema de automatización y clasificación inteligente de emails

El sistema funciona sobre **n8n** y se divide en tres workflows independientes pero conectados entre sí.

### Arquitectura general

El sistema está compuesto por **3 workflows**:

1. Workflow principal de análisis y clasificación de emails.
2. Subworkflow de emails urgentes, encargado de la notificación y respuesta rápida.
3. Workflow de manejo de errores.

---

## WORKFLOW PRINCIPAL

### Flujo general

1. **Gmail Trigger**
   - Se ejecuta de forma periódica.
   - Incluye inbox y spam.

2. **Analizador rápido (JavaScript)**
   - Detecta emails de tipo spam y no-reply.
   - Reduce llamadas innecesarias al modelo de IA.
   - Optimiza costos de uso de API.

3. **Verificación de duplicados**
   - Consulta Supabase.
   - Evita reprocesar emails ya almacenados.

4. **Clasificación con IA**
   - Utiliza OpenAI GPT-4o-mini.
   - Clasifica los correos en: Spam / Normal / Urgente.

5. **Ruteo automático**
   - Spam / No-reply: etiquetado en Gmail y registro en Supabase.
   - Normal: marcado como no leído y registro en Supabase.
   - Urgente: ejecución del subworkflow y registro en Supabase.

---

## SUBWORKFLOW DE EMAILS URGENTES

- Envía una notificación inmediata vía Telegram.
- Muestra remitente, asunto y cuerpo del mensaje.
- Permite responder directamente desde Telegram.
- Envía la respuesta utilizando Gmail.
- Actualiza el estado del email en Supabase, sobreescribiendo el registro del correo recibido con los datos del email de respuesta.

---

## WORKFLOW DE ERRORES

- Captura errores de forma global.
- Obtiene información detallada del error.
- Notifica al usuario vía Telegram.
- Registra el error en la tabla `errores` de Supabase.
- Incluye nodos `Stop and Error` en puntos críticos del sistema.

---

## BASE DE DATOS

Supabase contiene dos tablas principales:

### Tabla `emails`
- id_correo
- remitente
- asunto
- mensaje
- clasificación
- respondido
- id_respuesta

### Tabla `errores`
- fecha
- mensaje de error
- nodo

---

## Herramientas utilizadas

- n8n (workflows y subworkflows)
- OpenAI (GPT-4o-mini)
- Supabase (base de datos)
- Gmail API
- Telegram Bot
- JavaScript (prefiltrado de emails)

---

## Autor

Almirón Gonzalo  
Especialista en automatizaciones e integraciones con n8n.
