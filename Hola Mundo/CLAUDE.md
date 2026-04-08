# n8n Workflow Assistant

## Project Overview

Este proyecto usa Claude Code como asistente para diseñar y crear workflows profesionales en n8n de forma autónoma. La instancia de n8n es self-hosted.

**Casos de uso principales:** APIs REST/HTTP · Integraciones con IA/LLMs · Apps de negocio (Google, Slack, Notion) · Bases de datos

---

## n8n Instance Configuration

```
N8N_URL=PENDING  # Ej: https://n8n.midominio.com o http://localhost:5678
N8N_API_KEY=PENDING
```

> Actualiza estos valores antes de usar las herramientas MCP.

---

## MCP Tools Available

### n8n-mcp
Servidor MCP que permite interactuar directamente con la instancia n8n:
- Crear, leer, actualizar y eliminar workflows
- Ejecutar workflows
- Gestionar credenciales
- Consultar ejecuciones y logs

**Cuándo usarlo:** Siempre que el usuario pida crear, modificar o ejecutar un workflow en n8n.

### n8n-skills
Biblioteca de patrones y nodos pre-construidos para casos de uso comunes:
- Plantillas de HTTP Request con autenticación
- Cadenas de procesamiento con LLMs
- Patrones de manejo de errores
- Integraciones frecuentes listas para usar

**Cuándo usarlo:** Como referencia antes de construir un workflow — busca si ya existe un skill reutilizable para el caso de uso solicitado.

---

## Workflow Design Standards

### Nomenclatura
- **Workflows:** `[Área] - [Acción] - [Objeto]` → Ej: `CRM - Sincronizar - Contactos Hubspot`
- **Nodos:** Verbos descriptivos en español → Ej: `Obtener Pedidos`, `Filtrar por Estado`, `Enviar Email`
- **Variables:** camelCase → `clienteId`, `fechaInicio`

### Estructura obligatoria
1. **Trigger node** siempre al inicio (Webhook, Schedule, Manual, etc.)
2. **Error handling:** conectar un nodo `Error Trigger` + workflow dedicado para errores críticos. Usar `Try/Catch` con nodos `If` para errores esperados.
3. **Sticky Notes:** documentar la lógica de secciones complejas con notas adhesivas en el canvas.
4. **Sub-workflows:** extraer lógica reutilizable (>3 nodos que se repiten) a workflows separados invocados con `Execute Workflow`.

### Seguridad
- Nunca hardcodear API keys o contraseñas en nodos — siempre usar **Credentials** de n8n.
- Usar **Variables de Entorno** de n8n para configuraciones que cambian entre entornos (dev/prod).
- Validar y sanitizar datos de entrada en webhooks públicos.

### Performance
- Usar **Batch processing** (Split In Batches) para procesar listas de >50 ítems.
- Añadir nodos `Wait` con delays razonables al llamar APIs con rate limits.
- Preferir webhooks sobre polling cuando el servicio externo lo soporte.

---

## Common Patterns

### HTTP Request + Autenticación
```
Trigger → HTTP Request (auth: Header/OAuth2) → IF (error?) → procesar / manejar error
```
- Configurar reintentos automáticos (Retry on Fail: 3 intentos, 1s entre intentos)
- Parsear respuesta con `Set` node para extraer solo los campos necesarios

### Integración con LLMs (OpenAI / Anthropic)
```
Trigger → Preparar Prompt (Set) → LLM Node → Parsear Respuesta → Siguiente acción
```
- Usar **System Prompt** para definir el rol y contexto del modelo
- Limitar tokens de salida según el caso de uso
- Para cadenas largas, usar sub-workflows para mantener el flujo principal limpio

### Bases de Datos (PostgreSQL / MySQL / MongoDB)
```
Trigger → Validar Input → Query DB → Transformar datos (Set/Code) → Acción siguiente
```
- Usar **parámetros de consulta** (Query Parameters) en lugar de interpolación de strings para evitar SQL injection
- Siempre manejar el caso de resultado vacío con un nodo `IF`

### Apps de Negocio (Google / Slack / Notion)
```
Trigger → Autenticar (Credential) → Acción nativa → Transformar → Notificar
```
- Preferir nodos nativos de n8n sobre HTTP Request genérico cuando existan
- Para Google Workspace, verificar scopes mínimos necesarios en las credenciales

---

## Working Style

**Claude opera de forma autónoma:** toma decisiones de diseño, elige los nodos adecuados y construye el workflow completo. Solo pregunta cuando hay ambigüedad crítica que no puede resolverse con los datos disponibles (ej: qué credencial usar si hay múltiples).

**Flujo de trabajo para cada solicitud:**
1. Analizar el caso de uso y buscar un skill o patrón existente en n8n-skills
2. Diseñar la arquitectura del workflow (nodos, conexiones, manejo de errores)
3. Crear el workflow en n8n usando n8n-mcp
4. Informar al usuario: nombre del workflow, nodos principales, y qué credenciales necesita configurar

**El usuario es principiante en n8n:** explicar brevemente qué hace cada parte importante del workflow creado, sin asumir conocimiento previo de nodos específicos.

---

## Setup Instructions

### Paso 1: Instalar n8n-mcp
```bash
git clone https://github.com/czlonkowski/n8n-mcp.git
cd n8n-mcp
npm install
npm run build
```

Agregar a `.claude/settings.json`:
```json
{
  "mcpServers": {
    "n8n": {
      "command": "node",
      "args": ["./n8n-mcp/dist/index.js"],
      "env": {
        "N8N_URL": "TU_URL_AQUI",
        "N8N_API_KEY": "TU_API_KEY_AQUI"
      }
    }
  }
}
```

### Paso 2: Instalar n8n-skills
```bash
git clone https://github.com/czlonkowski/n8n-skills.git
```

Agregar a `.claude/settings.json` (junto con el anterior):
```json
{
  "mcpServers": {
    "n8n-skills": {
      "command": "node",
      "args": ["./n8n-skills/dist/index.js"]
    }
  }
}
```

### Paso 3: Obtener API Key de n8n
1. En tu instancia n8n → Settings → API → Create API Key
2. Actualizar la sección **n8n Instance Configuration** de este archivo con la URL y la key
3. Actualizar también los valores en `.claude/settings.json`