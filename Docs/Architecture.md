# Arquitectura del sistema

## Descripción general

El sistema utiliza un flujo dirigido por eventos. Telegram inicia la ejecución cuando el bot recibe un mensaje compatible. El workflow obtiene el archivo, prepara sus metadatos, envía el audio a un modelo de análisis y entrega la respuesta al chat original.

## Componentes

### 1. Telegram Trigger

Responsabilidades:

- Escuchar mensajes nuevos.
- Proporcionar el identificador del chat.
- Proporcionar la referencia del archivo.
- Iniciar una ejecución independiente por mensaje.

Datos mínimos esperados:

```json
{
  "message": {
    "chat": {
      "id": 123456789
    },
    "voice": {
      "file_id": "SYNTHETIC_FILE_ID"
    }
  }
}
```

También pueden recibirse referencias mediante `audio.file_id` o `document.file_id`.

### 2. Obtención de información del archivo

Consulta los metadatos necesarios para localizar el audio. La versión pública no debe contener tokens dentro de URLs ni identificadores reales.

Salida conceptual:

```json
{
  "result": {
    "file_path": "voice/example.oga"
  }
}
```

### 3. Descarga del audio

Recupera el archivo como contenido binario para que pueda ser procesado por los nodos posteriores.

Requisitos:

- Respuesta en formato binario.
- Nombre de propiedad binaria consistente.
- Tiempo de espera controlado.
- Límite de tamaño.
- Manejo explícito de errores HTTP.

### 4. Normalización del tipo MIME

Algunos archivos de Telegram pueden llegar con extensiones que requieren un tipo MIME explícito.

Reglas utilizadas:

```javascript
if (extension === "m4a") {
  mimeType = "audio/mp4";
} else if (extension === "oga" || extension === "ogg") {
  mimeType = "audio/ogg";
} else {
  mimeType = `audio/${extension}`;
}
```

Para producción se recomienda sustituir la última regla por una lista blanca de formatos soportados.

### 5. Análisis con Gemini

El modelo recibe el archivo binario y una instrucción para producir una respuesta breve.

Entrada conceptual:

```json
{
  "instruction": "Resume este audio de manera corta y concisa.",
  "input_type": "binary"
}
```

Salida conceptual:

```json
{
  "summary": "Resumen generado a partir del audio."
}
```

### 6. Respuesta a Telegram

El sistema obtiene el identificador del chat original y envía el texto generado por el modelo.

## Diagrama de secuencia

```mermaid
sequenceDiagram
    actor U as Usuario
    participant T as Telegram
    participant N as n8n
    participant G as Gemini

    U->>T: Envía nota de voz
    T->>N: Evento de mensaje
    N->>T: Solicita información del archivo
    T-->>N: Ruta del archivo
    N->>T: Descarga el audio
    T-->>N: Archivo binario
    N->>N: Normaliza el tipo MIME
    N->>G: Envía audio e instrucción
    G-->>N: Devuelve resumen
    N->>T: Envía resumen al chat
    T-->>U: Muestra la respuesta
```

## Flujo de datos

| Etapa | Entrada | Salida |
|---|---|---|
| Trigger | Mensaje de Telegram | Datos del mensaje |
| Archivo | `file_id` | `file_path` |
| Descarga | `file_path` | Binario de audio |
| Normalización | Binario y extensión | Binario con MIME |
| IA | Audio binario | Texto resumido |
| Respuesta | Chat ID y texto | Mensaje enviado |

## Decisiones técnicas

### Procesamiento binario

El audio se conserva como contenido binario durante la descarga y el análisis. Esto evita convertirlo innecesariamente a texto o Base64 dentro de nodos intermedios.

### Normalización MIME

Se agrega una etapa de JavaScript para aumentar la compatibilidad con el nodo de análisis.

### Respuesta al chat original

El identificador del chat debe obtenerse desde el evento inicial y no desde datos proporcionados por fuentes no confiables.

### Credenciales separadas

Las credenciales deben administrarse en la interfaz de n8n o en un sistema autorizado de secretos. No forman parte del workflow público.

## Riesgos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Exposición de tokens | Usar credenciales privadas y rotar valores filtrados. |
| Archivos excesivamente grandes | Aplicar límites de tamaño y duración. |
| Formato incompatible | Validar MIME y extensión antes del análisis. |
| Costos inesperados | Limitar frecuencia, duración y usuarios. |
| Contenido sensible | Evitar registros de audio y definir retención mínima. |
| Fallo del modelo | Agregar reintentos y mensaje alternativo. |
| Uso no autorizado | Implementar lista de usuarios o chats permitidos. |

## Arquitectura futura recomendada

```mermaid
flowchart TD
    A[Telegram Trigger] --> B{Usuario autorizado}
    B -- No --> C[Rechazar solicitud]
    B -- Sí --> D{Archivo válido}
    D -- No --> E[Enviar error de formato]
    D -- Sí --> F[Descargar audio]
    F --> G{Tamaño permitido}
    G -- No --> H[Enviar error de tamaño]
    G -- Sí --> I[Normalizar MIME]
    I --> J[Analizar con Gemini]
    J --> K{Respuesta válida}
    K -- No --> L[Reintento controlado]
    K -- Sí --> M[Enviar resumen]
```
