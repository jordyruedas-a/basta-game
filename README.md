# ¡BASTA! · Casino de letras

Juego de "Basta" (Stop / Tutti Frutti) para dos equipos, en **un solo archivo** (`index.html`). Sin instalar nada: ábrelo en el navegador.


<!-- demo -->
## Así se ve

<p align="center"><img src="docs/media/demo.gif" alt="Las ruedas giran y paran en la misma letra" width="720"></p>

*Al tirar de la palanca las tres ruedas giran y se detienen en la misma letra; empieza la cuenta regresiva.*

| 1. Cómo jugar | 2. Configuración |
|---|---|
| <img src="docs/media/01-ayuda.png" alt="Ayuda"> | <img src="docs/media/02-configuracion.png" alt="Configuración de equipos, categorías y letras"> |
| **3. La palanca** | **4. Letra sorteada** |
| <img src="docs/media/03-palanca.png" alt="Máquina tragamonedas lista"> | <img src="docs/media/04-letra.png" alt="Tres ruedas con la misma letra"> |

**5. Ronda en curso:** reloj, letra y categorías; quien termina pulsa **¡BASTA!**.

<img src="docs/media/05-ronda.png" alt="Ronda en curso con temporizador y botón BASTA" width="720">
<!-- /demo -->

## Cómo funciona
1. Elige nombres de equipos, rondas, segundos por ronda, categorías y letras permitidas.
2. Tira de la palanca: las tres ruedas giran como una tragamonedas y **paran las tres en la misma letra** (el "jackpot" de letras).
3. Cuenta regresiva 3-2-1 y empieza el reloj. (Quién arranca se decide en persona, con piedra, papel o tijera.)
4. Quien termine grita **¡BASTA!** y se detiene el tiempo. Se suman los puntos de cada equipo y se confirma la ronda.
5. Al final: podio con confeti.

Atajos: `Espacio` palanca/siguiente, `Esc` cerrar ayuda. Incluye botón **Copiar diagnóstico** con un registro ligero de fallas para pegar en un chat.

## Detalles técnicos
- HTML + CSS + JS en un solo archivo; los sonidos se generan con WebAudio (sin archivos de audio).
- Ajustes guardados en `localStorage` (`basta-v2`).

## Licencia
MIT

## Diseño
Estilo casino: tragamonedas negra y dorada sobre fondo mostaza.

<!-- instalador -->
## Instalación en una PC nueva (sin Claude ni nada previo)

1. Descarga el repositorio (`Code` → `Download ZIP`, descomprime) o clónalo con `git clone`.
2. Haz doble clic en **`Instalar.bat`**.
3. Espera a que termine: prepara el entorno (Python/Node y librerías si hacen falta) y deja el proyecto listo para usarse.

Si algo falla, el instalador copia solo un **diagnóstico** al portapapeles (versión, sistema y registro de la instalación, sin datos personales). Pégalo en el chat para que te ayuden. El registro completo queda en `instalacion.log`.

Requisitos: Windows 10/11 con internet. Todo lo demás lo instala el propio `Instalar.bat` (usa `winget`).

<!-- readme-completo -->

## Requisitos

- Windows 10 u 11 con conexión a internet (para la primera instalación).

## Uso

Abre `index.html` (o el acceso directo). Elige equipos, categorías y letras; tira de la palanca; escribe en papel; grita ¡BASTA!

## Cómo funciona (diagrama)

```mermaid
flowchart LR
  A[Configurar equipos y categorias] --> B[Palanca: 3 ruedas]
  B -->|3 letras iguales| C[Cuenta 3-2-1]
  C --> D[Reloj de la ronda]
  D -->|BASTA o tiempo| E[Puntos por equipo]
  E -->|quedan rondas| B
  E -->|ultima| F[Podio]
```

## Estructura del repositorio

```text
├── .gitignore
├── index.html
├── Instalar.bat
├── LICENSE
└── README.md
```

## Pruebas

Probado con Playwright en PC y celular: las tres ruedas siempre paran en la misma letra; flujo completo sin errores de consola.

## Solución de problemas

- Si `Instalar.bat` falla, pega en el chat el diagnóstico que quedó en el portapapeles (o abre `instalacion.log`).
- Vuelve a ejecutar `Instalar.bat`: es seguro repetirlo, no duplica nada.
- Si las ruedas no giran, desactiva el modo de ahorro de energía del navegador.

## Diagnóstico

El instalador guarda un registro en `instalacion.log` (versión de Windows, pasos y errores) y, si algo falla, lo copia al portapapeles listo para pegar. No incluye contraseñas ni datos personales.
