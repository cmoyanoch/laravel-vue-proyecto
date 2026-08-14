---
name: notebooklm
description: Consulta Google NotebookLM con respuestas ancladas a fuentes y citas. Úsalo cuando el usuario pida preguntar a un notebook, gestionar fuentes, o generar contenido Studio (audio, informe, vídeo, infografía, presentación, tabla, flashcards, quiz, mapa mental). Requiere el servidor MCP notebooklm configurado en .cursor/mcp.json.
---

# NotebookLM MCP

Este proyecto instala el plugin [NotebookLM MCP](https://cursor.directory/plugins/mcp-notebooklm-mcp) (`@roomi-fields/notebooklm-mcp@3.0.1`) vía `.cursor/mcp.json`.

## Transporte

Si en la sesión hay herramientas MCP como `notebook_ask`, `source_add` o `server_health` (o `mcp__notebooklm__*`), úsalas. No inventes respuestas de NotebookLM: o llamas a las herramientas, o indicas que el servidor no está autenticado.

## Autenticación (una vez, en terminal)

NotebookLM necesita una sesión de Google guardada. Comprueba `server_health` y busca `authenticated: true`. Si no hay sesión, **no** lances el login interactivo desde una herramienta MCP (el timeout del cliente lo corta). Pide al usuario que ejecute en su máquina:

```bash
npx -y -p @roomi-fields/notebooklm-mcp@3.0.1 notebooklm-mcp-setup-auth
```

Se abre Chrome visible; tras el login, el servidor MCP reutiliza la sesión.

## Tareas habituales

1. Salud: `server_health`
2. Listar notebooks: `notebook_list` (o el alias legado equivalente)
3. Preguntar: `notebook_ask` con `source_format` `json` o `expanded` para citar pasajes
4. Fuentes: `source_add` / listado de fuentes del notebook activo
5. Studio: generación de audio, informe, vídeo, infografía, presentación, tabla, flashcards, quiz o mapa mental

Preguntas independientes: no pases `session_id`. Conversación: reutiliza un `session_id` estable.

## Cuota y lotes

Las cuentas gratuitas rondan ~50 consultas de chat al día. Para revisiones grandes, usa el patrón batch-to-vault del servidor en lugar de repetir las mismas preguntas.

## Límites en Cloud Agents

Este servidor es stdio local y automatiza un navegador con sesión de Google. En un agente en la nube no hay Chrome ni login interactivo: documenta el bloqueo y sigue con trabajo que no dependa de NotebookLM.
