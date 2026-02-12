# 🤖 Telegram Booking Bot con IA, Cal.com y n8n

![Captura del Telegram Booking Bot con IA, Cal.com y n8n](./Reservas%20y%20Agenda%20Inteligente%20Photo.png)

Workflow automatizado en n8n que permite a clientes reservar reuniones directamente desde Telegram usando lenguaje natural, con procesamiento de IA, creación de eventos en Cal.com, registro en Google Sheets y confirmaciones multicanal.

## 🚀 Características

- 📲 **Trigger:** Comando `/reservar` en Telegram.
- 🧠 **Procesamiento inteligente:** Extrae título, fecha, duración, email mediante IA.
- 🔁 **Alta disponibilidad:** 3 reintentos con OpenRouter, fallback a OpenAI.
- 📅 **Creación de evento:** API de Cal.com (v1/bookings).
- 📊 **Registro persistente:** Google Sheets con historial completo.
- ✉️ **Confirmaciones:** Mensaje por Telegram y correo HTML con enlace de reunión.
- 🛡️ **Manejo de errores:** Notificación a admin, registro de fallos.

## 🧱 Estructura del Workflow

Telegram Trigger
↓
Extract userId & message
↓
Try-Catch (IA Principal)
├─ AI Agent (OpenRouter) → 3 retries
└─ Catch → AI Agent (OpenAI)
↓
Parse JSON response
↓
Map duration → eventTypeId (Function)
↓
HTTP Request POST a Cal.com
↓
IF (¿Reserva creada?)
├─ Sí → Google Sheets Append
│ ├─ Telegram confirm to user
│ └─ Gmail confirm to attendee
└─ No → Telegram error to admin + Sheets log
