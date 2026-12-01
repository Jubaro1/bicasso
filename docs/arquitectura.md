# Arquitectura de BiCasso

## Flujo de control

1. **Interfaz en PC (`software/canvas_dibujo.py`):** captura los trazos realizados dentro del recuadro de dibujo.
2. **Cinemática (`software/cinematica.py`):** calcula los 6 ángulos articulares a partir de las coordenadas `(x, y)` sobre la hoja.
3. **Comunicación serial (`software/comunicacion_serial.py`):** transmite las tramas de posición al microcontrolador.
4. **Firmware (`firmware/bicasso_6servos.ino`):** interpreta los comandos y acciona los 6 servomotores del brazo impreso en 3D.
