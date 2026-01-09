## Sistema de automatización y clasificación inteligente de emails

Sistema automatizado de clasificación y gestión de correos electrónicos utilizando **n8n**, **OpenAI** y **Supabase**. Clasifica automáticamente emails en categorías (Spam, Urgente, Normal), notifica mensajes importantes vía Telegram y registra toda la información en base de datos para monitoreo y mejoras futuras. Además,agrega tags o labels a esos correos que molestan y son irrelevantes.

---

## Características principales

- Clasificación automática de emails usando IA (GPT-4o-mini).
- Prefiltrado rápido con JavaScript para reducir costos de API.
- Notificaciones instantáneas vía Telegram para emails urgentes.
- Registro completo de emails procesados en Supabase.
- Respuesta rápida a emails urgentes directamente desde Telegram.
- Manejo robusto de errores con workflow dedicado.
- Prevención de duplicados mediante validación en base de datos.

---

## Arquitectura del sistema

El sistema está compuesto por **3 workflows**:

### 1. `clasificador_emails`

Workflow principal donde comienza todo el flujo.

- Se activa mediante un trigger de Gmail.
- Procesa emails entrantes (incluyendo spam).
- Realiza un prefiltrado en JavaScript para reducir carga al LLM.
- Verifica duplicados en la base de datos.
- Clasifica emails usando OpenAI.
- Rutea el flujo según la clasificación.
- Registra toda la información en Supabase.
- En caso de error, dispara automáticamente el workflow de errores.

---

### 2. `subworkflow_mailsUrgentes`

Workflow secundario que solo se activa si el principal lo solicita.

- Notifica al usuario vía Telegram.
- Muestra remitente, asunto y mensaje.
- Permite responder desde Telegram durante un período de 20 minutos.
- Envía la respuesta usando Gmail.
- Actualiza el registro correspondiente en Supabase.

---

### 3. `error_emails`

Workflow destinado exclusivamente al manejo de errores.

- Se activa ante cualquier error global.
- Obtiene información detallada del error.
- Notifica al usuario vía Telegram.
- Registra el error en Supabase para análisis posterior.
