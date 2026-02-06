# 📧 Sistema Automatizado de Encuestas Post-Venta con n8n

![Captura del Sistema Automatizado de Encuestas Post-Venta con n8n](./Encuestas%20Automáticas%20con%20Seguimiento%20Photo.png)

Automatización completa para enviar encuestas de satisfacción a clientes después de una compra, con clasificación inteligente y personalización.

## 🚀 Características Principales

- **Trigger automático** desde Google Sheets con nuevas ventas
- **Clasificación inteligente** de clientes (VIP, Premium, General)
- **Emails personalizados** con HTML adaptado a cada tipo de cliente
- **Registro completo** de todos los envíos en Google Sheets
- **Modo prueba/producción** con toggle sencillo
- **Retraso configurable** (7 días por defecto)

## 🏗️ Arquitectura del Workflow

```mermaid
graph TD
    A[Google Sheets Trigger] --> B[Validar Datos]
    B --> C[Procesar y Clasificar]
    C --> D[Esperar 7 días]
    D --> E[Generar Contenido Email]
    E --> F{Switch Router}
    F -->|VIP| G[Email VIP]
    F -->|Premium| H[Email Premium]
    F -->|General| I[Email General]
    G --> J[Registrar en Google Sheets]
    H --> J
    I --> J
```
