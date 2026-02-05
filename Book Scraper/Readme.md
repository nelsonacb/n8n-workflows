# 📚 Book Scraper - Automatización n8n con OpenAI

### Book Scraper con OpenAI

![Captura del Book Scraper](./Book%20Scraper%20Photo.png)

## 📌 Descripción

Workflow de n8n que realiza web scraping de libros desde books.toscrape.com, extrae títulos y precios, procesa la información mediante OpenAI GPT-4o mini para generar resúmenes o análisis, y envía notificaciones personalizadas a través de Telegram.

## Características

Web Scraping automatizado de libros (títulos y precios)

Procesamiento inteligente con modelo OpenAI GPT-4o mini

Notificaciones instantáneas vía Telegram Bot

Estructura de datos organizada con nodo JavaScript

Fácil configuración y personalización

## Tecnologías Utilizadas

n8n - Automatización del flujo de trabajo

OpenAI API (GPT-4o mini) - Procesamiento de lenguaje natural

Telegram Bot API - Notificaciones y comunicación

Web Scraping - Extracción de datos estructurados

JavaScript - Transformación y organización de datos

## Configuración Requerida

Credenciales necesarias:
OpenAI API Key - Para acceder al modelo GPT-4o mini

Telegram Bot Token - Obtenido de @BotFather

Chat ID de Telegram - Identificador de conversación

## Endpoints principales:

Sitio objetivo: https://books.toscrape.com/

OpenAI API: https://api.openai.com/v1/chat/completions

Telegram API: https://api.telegram.org/bot<TOKEN>/sendMessage

## Estructura del Workflow

1. HTTP Request - Scraping inicial de books.toscrape.com
2. HTML Extract - Extracción de títulos y precios (selectors CSS)
3. JavaScript - Organización y limpieza de datos
4. OpenAI - Procesamiento con GPT-4o mini (análisis/resumen)
5. Telegram - Envío de notificación con resultados
