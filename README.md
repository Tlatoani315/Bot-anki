# Bot-Anki

> Crea mazos y tarjetas de Anki conversando con un bot de Telegram.

![Estado del proyecto](https://img.shields.io/badge/estado-en%20dise%C3%B1o-yellow)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white)
![Anki](https://img.shields.io/badge/Anki-AnkiConnect-0288D1?logo=anki&logoColor=white)
![Render](https://img.shields.io/badge/Render-Despliegue-000000?logo=render&logoColor=white)

## Índice

- [Resumen](#resumen)
- [Características](#características)
- [Arquitectura](#arquitectura)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Comandos](#comandos)
- [Flujo conversacional](#flujo-conversacional)
- [Memoria y almacenamiento](#memoria-y-almacenamiento)
- [Configuración](#configuración)
- [Ejecución y despliegue](#ejecución-y-despliegue)
- [Pruebas](#pruebas)
- [Seguridad](#seguridad)
- [Limitaciones](#limitaciones)
- [Plan de trabajo](#plan-de-trabajo)
- [Pendientes por definir](#pendientes-por-definir)

## Resumen

**Bot-Anki** es un bot agéntico de Telegram, escrito en Python, que agiliza la creación de tarjetas de Anki para el estudio cotidiano o intensivo (trabajo, universidad, etc.). El usuario envía sus preguntas como quiera, el bot propone la estructura de las tarjetas y solo las guarda cuando se confirman.

> El proyecto está en fase de diseño: todavía no hay código implementado.

## Características

Funcionalidades planeadas:

- Listar los mazos disponibles, numerados para poder seleccionarlos
- Crear mazos nuevos, validando que el nombre no exista
- Crear una tarjeta o un conjunto de tarjetas en el formato que se indique (general o por tarjeta)
- Previsualizar las tarjetas y pedir cambios antes de guardarlas
- Cancelar el proceso en cualquier momento sin guardar nada

## Arquitectura

```mermaid
flowchart LR
    U[Usuario] <--> T[Telegram]
    T <--> H[Handlers y conversaciones]
    subgraph Bot [Aplicación Python]
        H <--> S[Servicios]
        S <--> IA[Cliente de IA]
        S <--> AC[Cliente de AnkiConnect]
        H <--> DB[(SQLite)]
    end
    AC <--> K[Anki + AnkiConnect]
```

La aplicación se divide en capas para poder cambiar una sin afectar a las demás:

| Capa | Responsabilidad |
|---|---|
| Handlers | Recibir los mensajes de Telegram y controlar el estado de cada conversación |
| Servicios | Lógica de mazos y tarjetas: validar, previsualizar, modificar y confirmar |
| Clientes | Comunicación con AnkiConnect y con el modelo de IA |
| Almacenamiento | Guardar en SQLite la parte necesaria de la conversación |

## Tecnologías

| Categoría | Tecnología |
|---|---|
| Lenguaje | Python 3.11+ |
| Bot de Telegram | `python-telegram-bot` |
| Peticiones HTTP (AnkiConnect) | `httpx` |
| Persistencia | SQLite (`sqlite3`, incluido en Python) |
| Configuración | `python-dotenv` |
| Pruebas | `pytest` |
| Despliegue | Render |
| Modelo de IA | Por definir |

## Estructura del proyecto

Estructura propuesta:

```text
Bot-anki/
├── src/
│   └── bot_anki/
│       ├── __main__.py        # Punto de entrada
│       ├── config.py          # Variables de entorno
│       ├── handlers/
│       │   ├── general.py     # Saludo, /help y /cancelar
│       │   ├── mazos.py       # /mazos y /mazo
│       │   └── tarjetas.py    # /crear y texto libre
│       ├── services/
│       │   ├── mazos.py
│       │   └── tarjetas.py
│       ├── clients/
│       │   ├── anki.py        # AnkiConnect
│       │   └── ia.py          # Modelo de IA
│       └── storage/
│           └── db.py          # SQLite
├── tests/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Comandos

| Comando | Acción |
|---|---|
| `/help` | Explica cómo funciona el bot, qué se puede hacer y cómo |
| `/mazos` | Muestra la lista numerada de mazos disponibles |
| `/mazo` | Crea un mazo nuevo |
| `/crear` o texto libre | Crea una tarjeta o un conjunto de tarjetas |
| `/cancelar` | Cancela el proceso en curso sin guardar nada |

Al recibir un mensaje, el bot se activa, saluda (`Hola Tlat`) y atiende la opción elegida.

## Flujo conversacional

El diseño completo está en [`Flujo conversacional - AnkiBot.canvas`](<Flujo conversacional - AnkiBot.canvas>), que se puede abrir con Obsidian. Cada flujo se implementará como una máquina de estados con `ConversationHandler`.

**En cualquier punto del flujo se puede cancelar el proceso.**

### Crear un mazo (`/mazo`)

```mermaid
flowchart TD
    A["/mazo"] --> B[Bot pide el nombre]
    B --> C{¿El mazo ya existe?}
    C -- Sí --> B
    C -- No --> D[Bot pide la descripción]
    D --> E[Usuario responde]
    E --> F{Resultado}
    F -- Éxito --> G[Confirma y regresa a las opciones]
    F -- Error --> H[Informa que no se pudo crear el mazo]
```

### Crear tarjetas (`/crear` o texto libre)

```mermaid
flowchart TD
    A["/crear o texto libre"] --> B[Bot pide el nombre del mazo]
    B --> C{¿Se encontró el mazo?}
    C -- No --> B
    C -- Sí --> D[Bot pide las tarjetas y el formato]
    D --> E[Usuario envía preguntas, cantidad y formato]
    E --> F[Bot muestra un ejemplo de la estructura]
    F --> G{Respuesta del usuario}
    G -- Aclaración o cambios --> H[El agente modifica las tarjetas]
    H --> F
    G -- Correcto --> I[Se crean las tarjetas en el mazo]
    G -- Cancelar --> J[Termina sin guardar nada]
```

## Memoria y almacenamiento

Se usa SQLite, una base de datos en un archivo local, sin servicios adicionales ni costos. Solo se guarda una parte de la conversación, la necesaria para dar continuidad al flujo.

Las tarjetas y los mazos viven en Anki, no en la base de datos del bot.

## Configuración

Las variables se definirán en un archivo `.env` (en Render, en las variables de entorno del servicio):

```env
TELEGRAM_BOT_TOKEN=tu_token
ALLOWED_CHAT_IDS=123456789
ANKICONNECT_URL=http://127.0.0.1:8765
ANKICONNECT_API_KEY=
DATABASE_PATH=bot_anki.db
WEBHOOK_URL=
```

| Variable | Descripción |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Token obtenido con [@BotFather](https://t.me/BotFather) |
| `ALLOWED_CHAT_IDS` | ID de los chats autorizados, separados por comas |
| `ANKICONNECT_URL` | Dirección de AnkiConnect |
| `ANKICONNECT_API_KEY` | Clave de AnkiConnect, si se configuró |
| `DATABASE_PATH` | Ruta del archivo SQLite |
| `WEBHOOK_URL` | URL pública en Render; vacía en ejecución local |

Las variables del modelo de IA se agregarán cuando se elija el proveedor.

## Ejecución y despliegue

### Local (primera etapa)

El bot corre en la misma computadora que Anki y consulta a Telegram periódicamente (*polling*), así que no necesita URL pública ni túnel. Solo responde mientras la computadora esté encendida y Anki abierto.

Requisitos: Python 3.11+, Git y Anki con el complemento AnkiConnect.

Cuando exista el código, se ejecutará así (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install -e .
python -m bot_anki
```

### Render (segunda etapa)

El bot recibirá los mensajes mediante *webhook*. Antes de desplegar hay que resolver:

1. **Conexión con AnkiConnect.** Por defecto solo escucha en `127.0.0.1:8765`, así que Render no puede acceder directamente al Anki de tu computadora. Se necesita un túnel seguro o ejecutar Anki en un servidor propio.
2. **Persistencia.** El sistema de archivos de Render es efímero: sin un disco persistente (de pago), el archivo SQLite se pierde al reiniciar o redesplegar. Los servicios gratuitos además se suspenden por inactividad y la primera respuesta puede tardar.

## Pruebas

Se usará `pytest`, simulando AnkiConnect y el modelo de IA para probar la lógica sin depender de ellos:

```powershell
pytest
```

La conexión con Telegram y Anki reales se verificará manualmente.

## Seguridad

- El bot responde solo a los chats de `ALLOWED_CHAT_IDS`.
- AnkiConnect no debe quedar expuesto a internet sin protección; configura su `apiKey` y usa un túnel autenticado.
- El archivo `.env` y la base de datos no se suben al repositorio.

## Limitaciones

- El orden de los mazos se cambia dentro de Anki; no se puede hacer desde el chat.
- AnkiConnect permite crear un mazo con su nombre, pero no ofrece una acción directa para asignarle descripción.

## Plan de trabajo

- [ ] Probar la conexión con AnkiConnect
- [ ] Crear la estructura del proyecto y la configuración
- [ ] Implementar el bot básico: saludo, `/help` y `/cancelar`
- [ ] Implementar `/mazos` y `/mazo`
- [ ] Implementar `/crear` con previsualización
- [ ] Integrar el modelo de IA
- [ ] Desplegar en Render

## Pendientes por definir

- [ ] Modelo o proveedor de IA del agente, y su costo
- [ ] Cómo se conectará Render con AnkiConnect
- [ ] Cómo se conservarán los datos en Render
- [ ] Qué parte de la conversación se guarda y por cuánto tiempo
- [ ] Qué hacer con la descripción del mazo
- [ ] Licencia del proyecto
