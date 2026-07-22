# Política de seguridad

## Alcance

Esta política cubre:

- Workflows de n8n.
- Tokens de Telegram.
- Claves de Google Gemini.
- Archivos de audio.
- Datos de chats y usuarios.
- Configuración de Docker.
- Historial de Git.

## Reglas obligatorias

No se deben publicar:

- Tokens completos o parciales.
- Claves API.
- URLs que contengan secretos.
- Identificadores de credenciales de n8n.
- Identificadores de webhooks.
- Identificadores de instancia.
- Archivos `.env`.
- Ejecuciones exportadas.
- Audios reales.
- Identificadores reales de chats o usuarios.

## Gestión de secretos

Los secretos deben almacenarse en:

- El sistema de credenciales de n8n.
- Variables de entorno privadas cuando la arquitectura lo requiera.
- Un gestor de secretos autorizado.

Los secretos no deben almacenarse en:

- URLs exportadas.
- Nodos Code.
- Nodos Set.
- Sticky Notes.
- README.
- Capturas de pantalla.
- Historial de Git.

## Respuesta ante una filtración

Cuando un secreto aparece en un workflow, chat, commit o captura:

1. Considera el secreto comprometido.
2. Revócalo inmediatamente.
3. Genera uno nuevo.
4. Actualiza la credencial privada en n8n.
5. Revisa los registros de uso.
6. Elimina el secreto del archivo.
7. Limpia el historial de Git si fue publicado.
8. Confirma que el valor anterior ya no funcione.
9. Ejecuta una búsqueda completa antes de volver a publicar.

Eliminar el valor del último commit no garantiza que desaparezca del historial.

## Revisión antes de publicar

Ejecuta búsquedas como:

```powershell
Get-ChildItem -Recurse -File |
Select-String -Pattern "bot[0-9]+:|Bearer|api[_-]?key|password|secret|token|webhookId|instanceId|credentials"
```

Revisa manualmente cada coincidencia. Las palabras pueden aparecer en documentación sin contener un secreto real.

Comprueba archivos ignorados:

```bash
git status --ignored
```

Comprueba los archivos preparados:

```bash
git diff --cached --name-only
```

## Protección de datos

- Procesa únicamente audios necesarios.
- Evita conservar binarios después de completar la ejecución.
- Define límites de retención.
- Informa a los usuarios sobre el procesamiento automatizado.
- No utilices audios de terceros sin autorización.
- Restringe el acceso al historial de ejecuciones.
- Desactiva registros detallados cuando no sean necesarios.

## Reporte de vulnerabilidades

No publiques vulnerabilidades ni secretos en un issue público. Utiliza un canal privado definido por el responsable del repositorio.
