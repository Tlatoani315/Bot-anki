# Bot-Anki

> Crea mazos y tarjetas de Anki conversando con un bot de Telegram.

![Estado del proyecto](https://img.shields.io/badge/estado-en%20dise%C3%B1o-yellow)
![n8n](https://img.shields.io/badge/n8n-Automatizaci%C3%B3n-EA4B71?logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white)
![Anki](https://img.shields.io/badge/Anki-AnkiConnect-0288D1?logo=anki&logoColor=white)
![Render](https://img.shields.io/badge/Render-Despliegue-000000?logo=render&logoColor=white)

## Índice

- [Resumen](#resumen)
- [Características](#características)
- [Arquitectura](#arquitectura)
- [Tecnologías](#tecnologías)
- [Comandos](#comandos)
- [Flujo conversacional](#flujo-conversacional)
- [Memoria y almacenamiento](#memoria-y-almacenamiento)
- [Despliegue](#despliegue)
- [Seguridad](#seguridad)
- [Limitaciones](#limitaciones)
- [Pendientes por definir](#pendientes-por-definir)

## Resumen

**Bot-Anki** es un bot agéntico de Telegram que agiliza la creación de tarjetas de Anki para el estudio cotidiano o intensivo (trabajo, universidad, etc.). El usuario envía sus preguntas como quiera, el bot propone la estructura de las tarjetas y solo las guarda cuando se confirman.

> El proyecto está en fase de diseño: todavía no hay flujos implementados.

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
    T <--> N["n8n (Render)"]
    N <--> DB[(Base de datos local de n8n)]
    N <--> A[AnkiConnect]
    A <--> K[Anki]
```

| Componente | Función |
|---|---|
| Telegram | Interfaz de conversación con el usuario |
| n8n | Orquesta el flujo y la lógica del agente |
| Base de datos local de n8n | Guarda una parte de la conversación |
| AnkiConnect | API para consultar y modificar mazos y tarjetas |
| Anki | Almacena los mazos y las tarjetas |

## Tecnologías

| Categoría | Tecnología |
|---|---|
| Automatización | n8n |
| Mensajería | Telegram Bot API |
| Integración con Anki | AnkiConnect |
| Persistencia | Base de datos local de n8n (SQLite) |
| Despliegue | Render |
| Modelo de IA | Por definir |

## Comandos

| Comando | Acción |
|---|---|
| `/help` | Explica cómo funciona el bot, qué se puede hacer y cómo |
| `/mazos` | Muestra la lista numerada de mazos disponibles |
| `/mazo` | Crea un mazo nuevo |
| `/crear` o texto libre | Crea una tarjeta o un conjunto de tarjetas |

Al recibir un mensaje, el bot se activa, saluda (`Hola Tlat`) y atiende la opción elegida.

## Flujo conversacional

El diseño completo está en [`Flujo conversacional - AnkiBot.canvas`](<Flujo conversacional - AnkiBot.canvas>), que se puede abrir con Obsidian.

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

Para no depender de servicios adicionales ni generar costos, se usa la base de datos local de n8n. Solo se guarda una parte de la conversación, la necesaria para dar continuidad al flujo.

Las tarjetas y los mazos viven en Anki, no en la base de datos del bot.

## Despliegue

n8n se desplegará en [Render](https://render.com). Antes de implementarlo hay que resolver dos puntos:

1. **Conexión con AnkiConnect.** AnkiConnect es un complemento de Anki de escritorio y por defecto solo escucha en `127.0.0.1:8765`. n8n en Render no puede acceder directamente al Anki de tu computadora. Opciones:
   - Un túnel seguro hacia tu equipo (Anki debe estar abierto al usar el bot).
   - Ejecutar Anki con AnkiConnect en un servidor propio.
2. **Persistencia de los datos.** En Render el sistema de archivos es efímero: sin un disco persistente (de pago), la base de datos local de n8n se pierde al reiniciar o redesplegar, incluidos los flujos y las credenciales. Además, los servicios gratuitos se suspenden por inactividad, así que la primera respuesta puede tardar.

### Variables de entorno previstas

| Variable | Descripción |
|---|---|
| `N8N_ENCRYPTION_KEY` | Clave con la que n8n cifra las credenciales |
| `WEBHOOK_URL` | URL pública del servicio, usada por el webhook de Telegram |
| `ANKICONNECT_URL` | Dirección por la que n8n llega a AnkiConnect |

El token del bot de Telegram (obtenido con [@BotFather](https://t.me/BotFather)) se guardará en las credenciales de n8n.

## Seguridad

- El bot debe responder solo a los ID de chat autorizados.
- AnkiConnect no debe quedar expuesto a internet sin protección; configura su `apiKey` y usa un túnel autenticado.
- No subas tokens ni claves al repositorio, tampoco dentro de los flujos exportados de n8n.

## Limitaciones

- El orden de los mazos se cambia dentro de Anki; no se puede hacer desde el chat.
- AnkiConnect permite crear un mazo con su nombre, pero no ofrece una acción directa para asignarle descripción.

## Pendientes por definir

- [ ] Modelo o proveedor de IA del agente, y su costo
- [ ] Cómo se conectará n8n (Render) con AnkiConnect
- [ ] Cómo se conservarán los datos de n8n en Render
- [ ] Qué parte de la conversación se guarda y por cuánto tiempo
- [ ] Qué hacer con la descripción del mazo
- [ ] Licencia del proyecto
