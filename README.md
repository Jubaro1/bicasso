# BiCasso

Brazo robótico dibujante impreso en 3D impulsado por **6 servomotores**, controlado en tiempo real desde un recuadro de dibujo en el computador.

## Descripción

**BiCasso** traduce los trazos y garabatos hechos a mano alzada en un recuadro en el computador a movimientos coordinados de un brazo robótico físico, replicando el dibujo directamente sobre papel.

### Características principales
- **6 grados de libertad (6 servomotores):** base, hombro, codo, inclinación de muñeca, rotación de muñeca y actuador porta-lápiz.
- **Estructura impresa en 3D:** piezas diseñadas para impresión en PLA/PETG con ensamblaje modular.
- **Dibujo en tiempo real:** recuadro de dibujo en pantalla reflejado directamente en la punta del brazo.
- **Comunicación serial:** enlace directo PC–microcontrolador para el envío continuo de trayectorias.

## Estructura del proyecto

```text
bicasso/
├── docs/
│   ├── arquitectura.md
│   ├── cableado.md
│   └── calibracion.md
├── firmware/
│   └── bicasso_6servos.ino
├── hardware/
│   ├── electronica/
│   │   └── diagrama_servos.txt
│   └── impresion_3d/
│       ├── antebrazo.stl
│       ├── base.stl
│       ├── brazo.stl
│       ├── hombro.stl
│       ├── muneca.stl
│       └── portalapiz.stl
├── software/
│   ├── canvas_dibujo.py
│   ├── cinematica.py
│   ├── comunicacion_serial.py
│   ├── config.json
│   ├── main.py
│   └── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Servomotores

| Canal | Articulación | Función |
| :---: | :--- | :--- |
| S1 | Base | Giro horizontal sobre el área de trabajo |
| S2 | Hombro | Elevación y alcance del eslabón principal |
| S3 | Codo | Extensión y flexión del antebrazo |
| S4 | Muñeca (Pitch) | Mantiene el marcador perpendicular al papel |
| S5 | Muñeca (Roll) | Orientación del porta-lápiz |
| S6 | Porta-lápiz | Control de sujeción y elevación del lápiz |

## Uso

1. Cargar `firmware/bicasso_6servos.ino` en el microcontrolador.
2. Instalar dependencias de Python:
   ```bash
   pip install -r software/requirements.txt
   ```
3. Configurar el puerto serial en `software/config.json` y ejecutar:
   ```bash
   python software/main.py
   ```

## Licencia

Distribuido bajo licencia MIT. Ver [LICENSE](LICENSE).
