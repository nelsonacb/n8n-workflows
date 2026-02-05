# 🤖 Asistente Visual para Redes Sociales - Automatización n8n

### Asistente Visual para Redes Sociales

![Captura del Asistente Visual](./Asistente%20Visual%20para%20Redes%20Sociales%20Photo.png)

## 📌 Descripción

Workflow de n8n que genera imágenes desde prompts de texto usando IA (KIE.ai), las comprime automáticamente (TinyPNG) y las gestiona en la nube (Google Drive) respondiendo al usuario por Telegram.

## 🔧 Tecnologías

- **n8n**: Automatización del flujo
- **KIE.ai**: Generación de imágenes por IA (modelo flux-2/flex-text-to-image)
- **TinyPNG**: Compresión y optimización de imágenes
- **Google Drive**: Almacenamiento en la nube
- **Telegram Bot API**: Interfaz de usuario por chat

## ⚙️ Configuración Rápida

1. **APIs requeridas**:
   - Telegram Bot Token (@BotFather)
   - KIE.ai API Key (Bearer token)
   - TinyPNG API Key (codificada en Base64)
   - Google Service Account (para Drive)

2. **Credenciales en n8n**:
   - Configurar cada API en Credentials
   - Google Drive: Usar Service Account JSON

3. **Flujo del workflow**:
   Telegram → KIE.ai (generar) → TinyPNG (comprimir) → Google Drive (guardar) → Telegram (responder)

## 🔄 Secuencia del Workflow

Telegram Trigger → Procesar Prompt → KIE.ai (createTask) → Wait → KIE.ai (getTaskResult) →
Descargar Imagen → TinyPNG (/shrink) → Descargar Comprimida → Google Drive (Upload) →
Google Drive (Share) → Enviar a Telegram

## 🚨 Solución de Problemas

- **TinyPNG error**: Verificar "Binary Property Name" coincide (ej: `image`)
- **KIE.ai sin imagen**: Usar polling con `taskId` hasta `state: "success"`
- **Drive sin permiso**: Compartir carpeta con email del Service Account

## 📁 Estructura del Proyecto

- `workflow.json` - Exportación del flujo n8n
- `service-account.json` - Credenciales Google (en .gitignore)
- `README.md` - Esta documentación
