# Instalación y configuración

## 1. Preparar el entorno

Instala:

- Docker Desktop.
- Git.
- Un editor como Visual Studio Code.

Verifica Docker:

```bash
docker --version
docker compose version
```

## 2. Crear el archivo `.env`

Copia la plantilla:

### Windows CMD

```cmd
copy .env.example .env
```

### PowerShell

```powershell
Copy-Item .env.example .env
```

### Linux o macOS

```bash
cp .env.example .env
```

Abre `.env` y reemplaza únicamente los valores de configuración local.

No coloques tokens de Telegram ni claves de Gemini dentro del repositorio.

## 3. Iniciar n8n

```bash
docker compose up -d
```

Verifica:

```bash
docker compose ps
```

Consulta registros:

```bash
docker compose logs -f n8n
```

Abre:

```text
http://localhost:5678
```

## 4. Importar el workflow

1. Crea un workflow nuevo.
2. Selecciona **Import from File**.
3. Escoge el JSON sanitizado.
4. Mantén el workflow inactivo durante la configuración.
5. Guarda una copia local antes de hacer cambios.

## 5. Configurar Telegram

En n8n:

1. Abre el nodo de Telegram.
2. Crea o selecciona una credencial de Telegram.
3. Introduce el token únicamente en el formulario privado de credenciales.
4. Repite la selección en los nodos que interactúan con Telegram.
5. No escribas el token dentro de un nodo Set, Code, URL o Sticky Note.

La descarga del archivo debe configurarse de modo que el secreto no quede almacenado en el JSON exportado.

## 6. Configurar Gemini

1. Abre el nodo de análisis.
2. Crea una credencial de Google Gemini.
3. Introduce la clave en el formulario privado.
4. Selecciona un modelo compatible con análisis de audio.
5. Define una instrucción breve y comprobable.
6. Guarda el nodo.

Ejemplo de instrucción:

```text
Resume el audio en una o dos frases. No inventes información que no aparezca en el contenido.
```

## 7. Revisar el nodo MIME

Comprueba que el archivo binario use la propiedad esperada por el nodo de Gemini.

Ejemplo:

```javascript
for (const item of $input.all()) {
  if (!item.binary?.data) {
    continue;
  }

  const extension = String(item.binary.data.fileExtension || "").toLowerCase();

  const mimeByExtension = {
    m4a: "audio/mp4",
    oga: "audio/ogg",
    ogg: "audio/ogg",
    mp3: "audio/mpeg",
    wav: "audio/wav"
  };

  if (!mimeByExtension[extension]) {
    throw new Error(`Formato no soportado: ${extension || "desconocido"}`);
  }

  item.binary.data.mimeType = mimeByExtension[extension];
}

return $input.all();
```

Esta versión utiliza una lista blanca en lugar de aceptar cualquier extensión.

## 8. Probar el workflow

Antes de activarlo:

1. Ejecuta el workflow en modo de prueba.
2. Envía un audio corto sin datos sensibles.
3. Comprueba que se obtenga el archivo.
4. Revisa el tipo MIME.
5. Verifica la respuesta de Gemini.
6. Confirma que el mensaje se envíe al chat correcto.
7. Revisa el historial de ejecución.
8. Elimina cualquier dato de prueba antes de exportar.

## 9. Activar el workflow

Actívalo únicamente cuando:

- Todas las credenciales estén conectadas.
- La descarga funcione sin secretos incrustados.
- Los formatos permitidos estén validados.
- Exista un mensaje de error para fallos.
- Se hayan definido límites de uso.
- El token anterior haya sido revocado si estuvo expuesto.

## 10. Detener el entorno

```bash
docker compose down
```

Para eliminar también los datos locales:

```bash
docker compose down -v
```

El segundo comando elimina el volumen. No debe usarse si necesitas conservar workflows y credenciales locales.

## Solución de problemas

### El workflow no recibe mensajes

- Comprueba que el workflow esté activo.
- Verifica la credencial de Telegram.
- Revisa que no exista otra instancia usando el mismo webhook.
- Consulta los logs de n8n.

### El archivo no se descarga

- Comprueba que exista `file_path`.
- Revisa el método y el formato de respuesta.
- Confirma que la autenticación no esté caducada.
- Valida que el audio no supere los límites configurados.

### Gemini no reconoce el audio

- Revisa la propiedad binaria.
- Comprueba el tipo MIME.
- Prueba con OGG, MP3, WAV o M4A.
- Reduce la duración del archivo.
- Revisa los límites y permisos del servicio.

### El bot no responde

- Comprueba el `chat_id`.
- Valida que la salida del modelo contenga texto.
- Agrega un valor alternativo cuando la respuesta esté vacía.
- Revisa los errores del nodo de envío.
