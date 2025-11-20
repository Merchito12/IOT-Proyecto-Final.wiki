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


```

# 4. Limitaciones del Sistema

Durante el desarrollo del robot 2WD con mapeo y comunicación MQTT se identificaron limitaciones técnicas que afectaron la estabilidad y el rendimiento general del sistema.

## 4.1 Conexión MQTT con certificados

Se intentó establecer una conexión MQTT segura mediante TLS con AWS IoT Core. Sin embargo, aparecieron varias dificultades:

- Errores de permisos al cargar certificados.
- Fallos de compatibilidad del ESP32 con algunos certificados X.509.
- Timeouts durante el handshake TLS por limitaciones de memoria.
  
Debido a esto, se decidió migrar a **HiveMQ**, utilizando una conexión sin certificados para asegurar estabilidad durante el desarrollo.

---

## 4.2 Conexiones generales del circuito

Durante las pruebas del robot se presentaron fallos intermitentes en el cableado y el puente H:

- Motores que dejaban de funcionar aleatoriamente.
- Señales del sensor que no llegaban al microcontrolador.
- Variaciones de voltaje durante el movimiento.

Esto se debió a vibraciones, pines mal asegurados y uso de protoboard.  
Para evitarlos en futuras versiones se recomienda:

- Soldar conexiones críticas.  
- Usar cables con terminales más robustos.  
- Separar líneas de alimentación y señales.

---

## 4.3 Librerías desactualizadas

Se detectaron librerías de WiFi y MQTT incompatibles con versiones recientes del core ESP32.  
Fue necesario reemplazarlas para:

- Mejorar estabilidad en la conexión.  
- Evitar conflictos de dependencias.  
- Garantizar el funcionamiento adecuado del código.

---

# 5. Implementaciones Futuras

Tras completar la versión funcional del sistema, se definieron dos extensiones principales para versiones mejoradas del robot.

## 5.1 Agente Autónomo con IA

Se propone integrar un sistema de **aprendizaje automático** para autonomía total del robot.  
El objetivo es permitir que el robot:

- Resuelva laberintos de manera autónoma.  
- Evite obstáculos sin intervención humana.  
- Aprenda rutas óptimas mediante técnicas como Q-Learning.  
- Tome decisiones en tiempo real analizando el entorno.

Esto requeriría:

- Sesiones de entrenamiento previas en simulación.  
- Registro de estados y recompensas.  
- Sensores adicionales (IMU, encoders).

---

## 5.2 Sistema de Recolección de Basuras

Se propone implementar un sistema de **aspirado** que permita al robot recolectar partículas o residuos del suelo.

Beneficios:

- Actuar como una micro-aspiradora autónoma.  
- Detectar zonas con mayor suciedad.  
- Integrarse con el sistema de navegación para limpieza dirigida.

Para su implementación serían necesarios:

- Un motor de succión independiente.  
- Control de consumo energético.  
- Un compartimento para almacenar residuos.

---

# 6. Implementación Adicional Realizada

Además del movimiento y la comunicación MQTT, se añadió una funcionalidad extra de **mapeo inteligente básico** utilizando el sensor ultrasónico.

## 6.1 Detección y restricción de movimiento

El sistema bloquea el avance si detecta un objeto muy cercano.  
El ESP32:

1. Impide avanzar hacia adelante.  
2. Permite únicamente giros seguros (izquierda/derecha).  
3. Publica un mensaje de bloqueo vía MQTT (`car/sensor`) para alertar al usuario.

Esto evita colisiones y mejora la interacción con el entorno.

---

## 6.2 Mapeo basado en el sensor

Al detectar un obstáculo, el ESP32:

- Envía al frontend la posición del robot.  
- Publica la posición estimada del obstáculo.  
- Actualiza un mapa en tiempo real sin necesidad de SLAM completo.

Así, el usuario visualiza tanto obstáculos como el recorrido hecho por el robot.

---

## 6.3 Propósito de esta implementación

Esta funcionalidad sirve como base para futuros sistemas autónomos, permitiendo:

- Identificación de rutas óptimas.  
- Mejor adaptación a entornos desconocidos.  
- Integración con algoritmos de IA o navegación avanzada.

---

# Diagrama de Secuencia – Comunicación Completa del Robot 2WD

```mermaid
sequenceDiagram
    autonumber

    participant U as Usuario
    participant F as Frontend (HTML/JS)
    participant API as ESP32 - API REST (WebServer)
    participant MQTT as Broker MQTT (HiveMQ)
    participant ESP as ESP32 - Motor/Sensor

    U->>F: Click "forward"
    F->>API: POST /api/v1/move (direction=forward, duration=1)
    API->>MQTT: Publish "forward|1" en topic car/instructions
    MQTT-->>ESP: Mensaje MQTT (forward|1)
    ESP->>ESP: executeMove("forward")
    ESP->>ESP: Mover motores (adelante)
    ESP->>ESP: actualizarPosicion()

    loop Cada 3 segundos
        ESP->>ESP: leerDistancia()
        ESP->>MQTT: Publish en topic car/sensor (JSON: distancia, robot, obstáculo)
        MQTT-->>F: Mensaje MQTT (sensor data)
        F->>F: Actualizar mapa, brújula, alertas
    end
