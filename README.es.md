# Sistema inteligente de automatización y clasificación de emails (n8n)

Sistema de automatización de correo electrónico diseñado para **reducir carga operativa**, **priorizar mensajes críticos** y **responder emails urgentes sin ingresar a Gmail**.

Construido con **n8n + OpenAI + Supabase + Gmail + Telegram**.

---

## Problema

- Bandejas de entrada saturadas
- Correos importantes perdidos entre spam
- Respuestas tardías
- Tiempo perdido clasificando emails manualmente
- Falta de alertas en tiempo real

---

## Solución

Este sistema automatiza completamente la gestión de emails:

- Clasificación inteligente con IA (GPT-4o-mini)
- Prefiltrado en JavaScript para reducir costos de IA
- Detección de emails urgentes
- Notificación inmediata vía Telegram
- Respuesta a correos directamente desde Telegram
- Registro en base de datos para métricas y control
- Manejo centralizado de errores y alertas

---

## Resultados

- Reducción drástica del tiempo de respuesta
- Priorización automática de correos críticos
- Menor gasto en IA gracias al prefiltrado
- Historial completo de emails procesados
- Alertas automáticas ante fallos del sistema

---

## Arquitectura

El sistema está compuesto por **3 workflows independientes**:

1. **clasificador_emails** → workflow principal
2. **subworkflow_mailsUrgentes** → notificación y respuesta rápida
3. **error_emails** → captura y manejo de errores

 Diagrama y explicación técnica completa:  
`/docs/architecture.md`

---

## Workflows incluidos

Ubicados en `/workflows/`:

- `clasificador_emails.json`
- `subworkflow_mailsUrgentes.json`
- `error_emails.json`

> Los workflows están sanitizados y no incluyen credenciales reales.

---

## Tecnologías

- n8n (workflows y subworkflows)
- OpenAI (GPT-4o-mini)
- Supabase (base de datos)
- Gmail API
- Telegram Bot
- JavaScript (prefiltrado)

---

## 🚀 Instalación

El siguiente link te dirije a la guía completa de instalacion:  
[INSTALLATION.md](./INSTALLATION.md)

## Autor

**Almirón Gonzalo**  
Especialista en automatización con n8n e integración de IA.


