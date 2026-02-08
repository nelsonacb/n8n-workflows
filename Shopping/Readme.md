### 🛒 Shopping Assistant

![Captura del 🛒 Shopping Assistant ](./Shopping%20Photo.png)

Un flujo simple de n8n que registra compras diarias enviadas por Telegram en una hoja de Google Sheets.

## ✨ Características

Solo audio y texto - Procesa mensajes de voz o texto de Telegram

Registro automático - Extrae y guarda información de compras

Google Sheets - Todo se guarda en la hoja "Shopping"

Confirmación instantánea - Respuesta automática por Telegram

## 📋 ¿Qué datos extrae?

De cada mensaje extrae estos 4 campos:

Campo Formato Ejemplo
Fecha AAAA-MM-DD 2024-03-15
Tienda Texto Supermercado ABC
Artículos Lista separada por comas Leche, Pan, Huevos
Costo Número + símbolo moneda 25.99 PLN
Reglas:

Si no hay fecha → usa hoy ({{$today}})

Si no hay moneda → usa PLN por defecto

Formato: 99.99 € (espacio entre número y símbolo)

## 🚀 Configuración Rápida

1. Prerrequisitos
   n8n (self-hosted o cloud)

Bot de Telegram

Google Sheets con hoja "Shopping"

API de OpenAI/Whisper (para audio)

2. Columnas de Google Sheets
   Crear hoja "Shopping" con estas columnas en orden:

Date | Shop | Items | Cost

3. Variables Necesarias

TELEGRAM_BOT_TOKEN=tu_token
GOOGLE_SERVICE_ACCOUNT=credenciales.json
OPENAI_API_KEY=opcional_para_audio

### 💡 Cómo Usar

Envía a tu bot de Telegram:

Texto:
"Compré en Walmart: leche $2.99, pan $1.50"

Audio:
Grabación diciendo: "Hoy en la farmacia compré aspirinas por 8.50 euros"
