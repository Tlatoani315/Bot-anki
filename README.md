# Bot-Anki

> Automatiza la creación y sincronización de tarjetas para Anki con un flujo moderno, rápido y configurable.

![Estado del proyecto](https://img.shields.io/badge/estado-activo-success)
![Licencia](https://img.shields.io/badge/licencia-MIT-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![n8n](https://img.shields.io/badge/n8n-Automatizaci%C3%B3n-EA4B71?logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white)
![Anki](https://img.shields.io/badge/Anki-Flashcards-0288D1?logo=anki&logoColor=white)

## Índice

- [Resumen](#resumen)
- [Características](#características)
- [Arquitectura](#arquitectura)
- [Tecnologías](#tecnologías)
- [Inicio rápido](#inicio-rápido)
- [Configuración](#configuración)
- [Uso](#uso)
- [Pruebas](#pruebas)
- [Despliegue](#despliegue)
- [Solución de problemas](#solución-de-problemas)
- [Contribuir](#contribuir)
- [Licencia](#licencia)

## Resumen

**Bot-Anki** es un bot tipo agentico que permite agilizar la creación de tarjetas de anki para estudio cotidiano e intensivo tanto para el trabajo, universidad, etc.

### Beneficios principales

- Generación automatizada y asistida de tarjetas
- Importación compatible con Anki
- Configuración flexible mediante variables de entorno
- Diseño preparado para ejecución local o automatizada

## Características

- ✅ Extracción y procesamiento de contenido
- ✅ Creación de preguntas y respuestas
- ✅ Prevención de tarjetas duplicadas
- ✅ Exportación en formato compatible con Anki
- ✅ Registro detallado y mensajes de error claros

## Arquitectura

```text
┌──────────────┐      ┌────────────────┐      ┌─────────────┐
│  Entrada     │ ───▶ │  Procesamiento │ ───▶ │   Exportar  │
│  texto/archivo│     │  IA/reglas     │      │  a Anki     │
└──────────────┘      └────────────────┘      └─────────────┘
```

## Tecnologías

| Categoría | Tecnología |
|---|---|
| Lenguaje | Python 3.10+ |
| IA | `[Proveedor o modelo]` |
| Integración | AnkiConnect / archivo CSV |
| Configuración | `.env` |
| Pruebas | pytest |

## Inicio rápido

### Requisitos

- Python 3.10 o superior
- Git
- Anki con AnkiConnect *(si se usa sincronización directa)*
- Clave de API *(si el proveedor la requiere)*

### Instalación

```bash
git clone https://github.com/USUARIO/Bot-anki.git
cd Bot-anki
python -m venv .venv
```

#### Windows

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

#### Linux/macOS

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

## Configuración

Crea un archivo `.env` a partir de la plantilla:

```env
API_KEY=tu_clave
ANKI_HOST=127.0.0.1
ANKI_PORT=8765
DEFAULT_DECK=Bot-Anki
```

| Variable | Descripción | Predeterminado | Obligatoria |
|---|---|---|---|
| `API_KEY` | Credencial del proveedor de IA | — | Depende del proveedor |
| `ANKI_HOST` | Dirección de AnkiConnect | `127.0.0.1` | Sí |
| `ANKI_PORT` | Puerto de AnkiConnect | `8765` | Sí |
| `DEFAULT_DECK` | Mazo de destino | `Bot-Anki` | No |

> Nunca publiques claves reales ni subas `.env` al repositorio.

## Uso

### Desde la línea de comandos

```bash
python main.py --input ejemplo.txt --deck Bot-Anki
```

### Desde un archivo

```python
from bot_anki import crear_tarjetas

resultados = crear_tarjetas(
    entrada="Texto de estudio",
    mazo="Bot-Anki",
)

print(resultados)
```

## Pruebas

```bash
pytest
pytest --cov=src --cov-report=term-missing
```

## Despliegue

### Ejecución local

```bash
python main.py
```

### Automatización

Puedes programar el proceso con Windows Task Scheduler, cron o un flujo de CI/CD para ejecutar el bot de forma periódica.

## Solución de problemas

| Problema | Posible causa | Solución |
|---|---|---|
| No se puede conectar con Anki | Anki no está abierto o AnkiConnect no está instalado | Ejecuta Anki e instala/configura AnkiConnect |
| Error de autenticación | API o clave inválida | Revisa `.env` y la documentación del proveedor |
| Tarjetas duplicadas | La misma entrada ya fue procesada | Activa la deduplicación o elimina tarjetas existentes |
| Dependencias incompatibles | Versión incorrecta de Python | Usa Python 3.10+ y recrea el entorno virtual |

## Contribuir

Las contribuciones son bienvenidas.

1. Haz un fork del repositorio.
2. Crea una rama: `git switch -c feature/nueva-funcionalidad`.
3. Realiza cambios con pruebas.
4. Ejecuta los controles de calidad.
5. Abre un Pull Request descriptivo.

### Convenciones

- Sigue PEP 8
- Escribe mensajes de commit claros
- Incluye pruebas para cambios funcionales
- No incluyas secretos o datos personales

## Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [`LICENSE`](LICENSE) para más información.

---

<p align="center">
  Hecho con dedicación para mejorar el aprendizaje activo.
</p>
