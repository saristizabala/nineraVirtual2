# 🧒 Niñera Virtual — Sistema de Monitoreo Inteligente

Sistema de detección de objetos y zonas de riesgo para niños en el hogar,
con alertas en tiempo real vía Telegram.

## ¿Qué hace?
- Detecta objetos peligrosos y situaciones de riesgo usando visión por computador (YOLOv8)
- Envía alertas instantáneas a Telegram con imagen del evento detectado
- Permite configurar zonas de peligro personalizadas por el usuario
- Latencia de alerta menor a 2 segundos desde la detección

## Stack tecnológico
- Python · YOLOv8 (Ultralytics) · OpenCV
- Telegram Bot API
- Render (despliegue)

## Cómo ejecutarlo
```bash
pip install -r requirements.txt
python main.py
```

## Arquitectura
El sistema sigue un flujo: captura de video → detección con YOLOv8 → 
evaluación de zona de riesgo → envío de alerta vía Telegram.

## Contexto
Proyecto académico — Ingeniería de Sistemas, Universidad Central (2024)
