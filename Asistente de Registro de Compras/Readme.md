# 🤖 Asistente de Registro de Compras - n8n Workflow

![Captura del Asistente de Registro de Compras](./Asistente%20de%20Registro%20de%20Compras%20Photo.png)

Un flujo automatizado de n8n que procesa compras y facturas enviadas por Telegram, extrae información estructurada y la guarda en Google Sheets.

## ✨ Características

- **Multi-formato**: Soporta texto, audio (voz), PDF e imágenes
- **Clasificación automática**: Detecta si es factura o compra regular
- **Extracción inteligente**: Usa LLM para entender contexto y extraer datos
- **Almacenamiento estructurado**: Guarda en Google Sheets organizado
- **Notificaciones**: Confirma al usuario por Telegram

## 🏗️ Arquitectura del Flujo

Telegram → [Router de Medios] → [Procesadores] → [LLM Parser] → Google Sheets → Telegram Response
↳ Texto directo ↳ Audio-to-Text ↳ Factura: 5 campos
↳ PDF/Image OCR ↳ Shopping: 4 campos

## 📋 Nodos del Flujo

| Nodo              | Función                                     | Herramienta/API          |
| ----------------- | ------------------------------------------- | ------------------------ |
| `telegramTrigger` | Recibe mensajes del usuario                 | Telegram Bot API         |
| `mediaTypeRouter` | Detecta tipo de contenido (texto/audio/doc) | n8n IF Conditions        |
| `whisperNode`     | Convierte audio a texto                     | OpenAI Whisper API       |
| `ocrProcessor`    | Extrae texto de PDF/Imágenes                | Google Vision/PDF parser |
| `llmParser`       | Extrae datos estructurados de compras       | OpenAI GPT/Claude        |
| `googleSheets`    | Escribe datos en hojas                      | Google Sheets API        |
| `telegramSender`  | Envía confirmación al usuario               | Telegram Bot API         |

## 📊 Estructura de Datos

### Para Facturas (Hoja "Invoices")

Invoice Date, Invoice Number, Supplier, Invoice Amount, Doc Link
YYYY-MM-DD, INV-2024-001, Empresa XYZ, 1500.00 €, [driveLink]

### Para Compras (Hoja "Shopping")

Date, Shop, Items, Cost
YYYY-MM-DD, Supermercado, Manzanas, Leche, Pan, 25.99 PLN

## 🚀 Configuración Rápida

### 1. Prerrequisitos

- Cuenta de n8n (self-hosted o cloud)
- Bot de Telegram (@BotFather)
- Cuenta de Google Cloud con:
  - Google Sheets API habilitada
  - Google Drive API (para PDF/images)
- API Key de OpenAI/Anthropic (para LLM)

### 2. Variables de Entorno

```bash
TELEGRAM_BOT_TOKEN=tu_token_aqui
GOOGLE_SHEETS_CREDENTIALS=credenciales_json
OPENAI_API_KEY=tu_key_aqui
TODAY_DATE=$(date +%Y-%m-%d)

3. Configuración de Google Sheets
Crear nueva hoja de cálculo

Crear dos hojas: "Invoices" y "Shopping"

Añadir encabezados según estructura anterior

Compartir con el service account

### 💡 Uso

Ejemplos de mensajes que entiende:

"Compré en Walmart hoy: leche $2.99, pan $1.50, huevos $3.75"

Factura por audio:
Grabación de voz: "Factura número F-2024-005 de Servicios TI por 1200 euros con fecha 15 marzo"

Documento/imagen:

Envío de foto de ticket de compra

PDF de factura adjunto

✅ Registrado! #Factura INVOICE-123 en hoja "Invoices"
✅ Compra en "Supermercado" registrada ($28.24)
```
