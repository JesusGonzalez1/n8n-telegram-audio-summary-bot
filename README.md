# Bot de Resumen de Audios con Telegram, n8n y Gemini

Automatización desarrollada en **n8n** para recibir notas de voz y archivos de audio enviados a un bot de Telegram, procesarlos con un modelo de Google Gemini y devolver un resumen breve al mismo chat.

> Este repositorio debe contener únicamente una versión pública y sanitizada del workflow. No se deben publicar tokens, claves API, identificadores de credenciales, datos de usuarios ni metadatos de una instancia real de n8n.

## Objetivo

Reducir el tiempo necesario para revisar mensajes de voz mediante un flujo automático que:

1. Detecta un nuevo mensaje de Telegram.
2. Obtiene la referencia del archivo recibido.
3. Descarga el audio.
4. Normaliza el tipo MIME del archivo.
5. Envía el audio a Gemini para su análisis.
6. Devuelve un resumen corto al usuario.

## Arquitectura

```mermaid
flowchart LR
    A[Usuario envía audio] --> B[Telegram Trigger]
    B --> C[Obtener información del archivo]
    C --> D[Descargar audio]
    D --> E[Normalizar MIME]
    E --> F[Analizar audio con Gemini]
    F --> G[Enviar resumen a Telegram]
```

## Flujo de procesamiento

| Paso | Nodo | Responsabilidad |
|---|---|---|
| 1 | Telegram Trigger | Detecta mensajes nuevos enviados al bot. |
| 2 | Get a File | Obtiene el identificador y la ruta del archivo. |
| 3 | Download Audio | Descarga el contenido binario del audio. |
| 4 | Normalize Audio MIME | Ajusta el tipo MIME para formatos como M4A, OGA y OGG. |
| 5 | Analyze Audio | Solicita a Gemini un resumen breve del contenido. |
| 6 | Send Summary | Envía la respuesta generada al chat original. |

## Tecnologías

- n8n
- Telegram Bot API
- Google Gemini
- JavaScript
- Docker y Docker Compose
- JSON

## Estructura sugerida

```text
telegram-audio-summary-bot/
├── README.md
├── LICENSE
├── SECURITY.md
├── .env.example
├── docker-compose.yml
├── Workflow/
│   └── telegram-audio-summary-public-demo.json
└── Docs/
    ├── Architecture.md
    └── Setup.md
```

## Requisitos

- Docker Desktop, o una instalación funcional de n8n.
- Un bot de Telegram.
- Acceso autorizado a Google Gemini.
- Credenciales configuradas directamente en n8n.
- Git, si el proyecto se publicará en GitHub.

## Inicio local con Docker Compose

Crea el archivo local `.env` a partir de `.env.example`.

En Windows CMD:

```cmd
copy .env.example .env
```

En PowerShell:

```powershell
Copy-Item .env.example .env
```

Después inicia n8n:

```bash
docker compose up -d
```

Abre:

```text
http://localhost:5678
```

Consulta las instrucciones completas en [Docs/Setup.md](Docs/Setup.md).

## Configuración del workflow

1. Importa el workflow sanitizado en n8n.
2. Configura una credencial de Telegram en n8n.
3. Configura una credencial de Google Gemini en n8n.
4. Vuelve a seleccionar las credenciales en los nodos correspondientes.
5. Configura la descarga del archivo sin escribir el token dentro de la URL.
6. Ejecuta una prueba con un audio sintético o sin información confidencial.
7. Activa el workflow solamente después de completar las pruebas.

## Ejemplo de uso

El usuario envía una nota de voz:

```text
Necesito recordar que la reunión del equipo será el viernes a las nueve
y debemos revisar el avance del proyecto.
```

El bot puede responder:

```text
La reunión será el viernes a las 9:00 y se revisará el avance del proyecto.
```

## Manejo de formatos

El nodo de normalización prepara formatos frecuentes:

- `.m4a` → `audio/mp4`
- `.oga` → `audio/ogg`
- `.ogg` → `audio/ogg`

Otros formatos se intentan representar como:

```text
audio/<extensión>
```

En una versión de producción conviene validar una lista explícita de formatos permitidos y limitar el tamaño máximo de los archivos.

## Seguridad

No publiques:

- Tokens de Telegram.
- Claves de Gemini.
- Credenciales exportadas de n8n.
- Identificadores de webhooks.
- Identificadores de instancia.
- Datos reales de chats o usuarios.
- Ejecuciones, binarios o audios procesados.
- Archivos `.env`.

Si un token fue expuesto, debe revocarse y reemplazarse. Consulta [SECURITY.md](SECURITY.md).

## Limitaciones

- La calidad del resumen depende de la calidad del audio.
- El ruido, los silencios y varias voces pueden reducir la precisión.
- El workflow de demostración no implementa autenticación de usuarios.
- No se incluyen límites de duración, tamaño ni consumo.
- No se incluye almacenamiento permanente.
- No se incluye una ruta completa de manejo de errores.

## Mejoras futuras

- Validar tipos y tamaños de archivo.
- Agregar mensajes de error comprensibles.
- Implementar reintentos controlados.
- Registrar métricas sin almacenar contenido sensible.
- Permitir elegir entre resumen y transcripción.
- Agregar una lista de usuarios autorizados.
- Generar una salida JSON estructurada.
- Incorporar pruebas automatizadas del workflow.

## Estado del proyecto

Proyecto de portafolio. La versión pública representa la arquitectura y la lógica general sin exponer credenciales ni información privada.

## Licencia

Consulta el archivo `LICENSE` del repositorio.
