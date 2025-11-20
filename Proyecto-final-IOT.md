Uso de memoria
![Imagen de WhatsApp 2025-11-19 a las 20 59 18_d269d7a5](https://github.com/user-attachments/assets/e25fbfd4-ee05-4add-9853-92b797bb1951)

# 1. Librerías utilizadas (ESP32)

Librería | Descripción
--------|------|
WiFi.h | Permite la conexión del ESP32 a redes WiFi.
WebServer.h | Implementa un servidor HTTP embebido para exponer endpoints REST.
PubSubClient.h | Cliente MQTT para ESP32 (conexión, publish, subscribe).
math.h | Funciones matemáticas como sin, cos, PI.

En frontend (JavaScript en el HTML embebido):

Librería | Descripción
--------|------|
WebSocket nativo | Conexión directa a HiveMQ WebSockets.
Sin librerías externas | El cliente MQTT está implementado “a mano” con frames binarios MQTT.

# 2. MQTT – Tópicos y Payloads
## 2.1 Broker

* Host: broker.hivemq.com

* Puerto TCP: 1883 (ESP32)

* Puerto WebSockets: 8000 (Frontend)
2.2 Tópicos MQTT
1) car/instructions

Dirección: Suscripción (ESP32)
Quién publica: Página web (no directamente, pero a través del API → MQTT)
Formato del mensaje:

direction&duration


Campo | Tipo | Descripción
--------|------|--------|
direction | string | Movimiento: forward, backward, left, right, stop.
duration | int | Segundos (0–5).

2) car/sensor

Dirección: Publicación (ESP32)
Quién consume: Página web (suscripción via WebSockets → MQTT manual).

Payload JSON publicado periódicamente o al detectar bloqueo:

```
{
  "distance_cm": 32.11,
  "robot": {
    "x": 10.50,
    "y": -3.21,
    "heading": 90.0
  },
  "obstacle": {
    "x": 15.32,
    "y": -3.21,
    "angle": 90.0
  },
  "blocked": true,
  "message": "No puedes avanzar: objeto al frente a 1.5 cm"
}
```

Campo | Tipo | Descripción
--------|------|--------|
distance_cm | float | Distancia frontal medida.
robot | objeto | Posición absoluta del robot en el mapa.
obstacle | objeto | Punto donde se detectó una pared, con orientación.
blocked | bool (opcional) | True si el robot intentó avanzar pero estaba a ≤ 2 cm de un obstáculo.
message | string (opcional) | Mensaje de alerta mostrado en la UI.


# 3. Endpoints REST del API

Todos se sirven desde el ESP32 usando WebServer.

## 3.1 GET /

Devuelve la página HTML completa con el mapa, controles y cliente MQTT embebido.

## 3.2 GET /api/v1/healthcheck

**Descripción**

Permite conocer el estado del ESP32 y conexiones asociadas.

**Método: GET**
**Respuesta (200 OK)**

```
{
  "status": "ok",
  "wifi_connected": true,
  "mqtt_connected": true,
  "ip": "192.168.1.50",
  "uptime_ms": 123456
}
```

## 3.3 POST /api/v1/move
**Descripción**

Solicita un movimiento al robot.
Este endpoint:

Ejecuta localmente la función executeMove()

Publica también la instrucción en car/instructions

### Método: POST
**Tipo de payload:**

application/x-www-form-urlencoded

**Payload**

Campo | Tipo | Descripción
--------|------|--------|
direction | string | Movimiento (forward, backward, left, right, stop).
duration | int | Segundos (0–5).
**Ejemplo**
```
direction=forward&duration=2
```
**Ejemplo de respuesta (200 OK)**
```
{
  "direction": "forward",
  "duration": 2,
  "moved": true
}
```
**Respuesta si falta un argumento (400):**
```
{
  "error": "Missing direction or duration"
```
```

## 4. Resumen de comunicación ESP32 ↔ Web
**Frontend envía orden → API REST**
```
POST /api/v1/move (direction, duration)
```
**ESP32 publica instrucción en MQTT**
```
car/instructions = "forward|1"
```
**ESP32 ejecuta movimiento (o bloqueo)**
**ESP32 publica estado y pared detectada**
```
car/sensor = {...}
```
**Frontend actualiza:**

* Mapa

* Posición

* Obstáculos

* Mensajes de bloqueo
