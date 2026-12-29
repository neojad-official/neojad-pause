<p align="center"><img src="https://neojad.fr/wp-content/uploads/2026/09/LOGO-NEOJAD-TOUCHE-VFINALE-300x300.png" width="160" alt="NeoJad Pause lotus"></p>

# NeoJad Pause — remote MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-neojad-official-neojad-pause-0bce63bc/badge.svg)](https://www.tensorblock.co/mcp/servers/github-neojad-official-neojad-pause-0bce63bc)


**Guided 3-minute wellbeing pauses (calm, sleep, energy, breathing, focus) for AI assistants, in English, French and Spanish.**

[English](#english) · [Français](#français) · [Español](#español)

| | |
|---|---|
| Server URL | `https://neojad.fr/wp-json/neojad/v1/pause-mcp` |
| Transport | Streamable HTTP (JSON-RPC 2.0), MCP protocol 2025-06-18 |
| Authentication | None |
| Tools | `guide_three_minute_pause`, `list_pause_types` (both read-only) |
| Publisher | NEOJAD FRA (France) — https://neojad.fr |
| Documentation & privacy | https://neojad.fr/neojad-pause |
| Contact | contact@neojad.fr |

> General wellbeing only. NeoJad Pause is not a medical device and not medical or mental-health care. In distress, contact a health professional or emergency services.

---

## English

### What it does
NeoJad Pause returns a timed, step-by-step 3-minute pause that the user can follow right away. It is meant to be used only when the user explicitly asks for a short pause, relaxation or breathing exercise. Each pause ends with an optional, clearly labelled link to the NEOJAD TOUCH app (iPhone and Android), from the same publisher.

### Add it to your assistant
Add `https://neojad.fr/wp-json/neojad/v1/pause-mcp` as a **custom connector / remote MCP server** (no authentication). Examples (menu names may vary):
- **Claude**: Customize → Connectors → Add custom connector.
- **Mistral Le Chat**: Connectors → Add connector → Custom MCP connector.
- **Grok**: Settings → Connect apps → Add a custom connector.
- **Any MCP client** (JSON config):

```json
{
  "mcpServers": {
    "neojad-pause": { "type": "http", "url": "https://neojad.fr/wp-json/neojad/v1/pause-mcp" }
  }
}
```

### Tools
| Tool | Inputs | Returns |
|---|---|---|
| `guide_three_minute_pause` | `need`: calm \| sleep \| energy \| breath \| focus (default calm) · `language`: en \| fr \| es (default en) · `client`: name of the calling assistant (optional, used only to tag the information link) | A 180-second pause in timed steps, a non-medical note, an optional link to the NEOJAD TOUCH app |
| `list_pause_types` | `language`: en \| fr \| es | The available pause types |

Both tools are annotated `readOnlyHint: true`, `destructiveHint: false`.

### Example prompts
- "I'm stressed before a meeting, guide me through a 3-minute pause."
- "Give me a 3-minute pause to wind down before sleep."
- "I need a quick 3-minute breathing break to refocus."

### Privacy
No account, no cookies, no database. The tools use only the pause type, the language and the name of the calling assistant. As with any website, the hosting provider may keep standard technical logs (such as IP address) for security purposes. Full policy: https://neojad.fr/neojad-pause

---

## Français

### À quoi ça sert
NeoJad Pause renvoie une pause guidée de 3 minutes, minutée étape par étape, à suivre tout de suite. Elle ne doit être utilisée que lorsque l'utilisateur demande explicitement une courte pause, une relaxation ou un exercice de respiration. Chaque pause se termine par un lien facultatif et clairement indiqué vers l'application NEOJAD TOUCH (iPhone et Android), du même éditeur.

### L'ajouter à votre assistant
Ajoutez `https://neojad.fr/wp-json/neojad/v1/pause-mcp` comme **connecteur personnalisé / serveur MCP distant** (sans authentification) dans Claude, Mistral Le Chat, Grok ou tout client MCP.

### Outils
- `guide_three_minute_pause` — `need` : calm, sleep, energy, breath, focus ; `language` : fr, en, es ; `client` : nom de l'assistant (facultatif).
- `list_pause_types` — liste des types de pause.

Exemples : « J'ai besoin d'une pause de 3 minutes », « Une pause de 3 minutes pour me préparer au sommeil ».

Bien-être général uniquement : ce n'est ni un dispositif médical, ni un soin, ni un service de santé mentale. En cas de détresse, contactez un professionnel de santé ou les services d'urgence. Comme tout site web, l'hébergeur peut conserver des journaux techniques standard (dont l'adresse IP) à des fins de sécurité. Confidentialité : https://neojad.fr/neojad-pause

---

## Español

### Qué hace
NeoJad Pause devuelve una pausa guiada de 3 minutos, cronometrada paso a paso, para seguir al momento. Solo debe usarse cuando el usuario pide expresamente una pausa corta, relajación o un ejercicio de respiración. Cada pausa termina con un enlace opcional y claramente indicado a la app NEOJAD TOUCH (iPhone y Android), del mismo editor.

### Añádelo a tu asistente
Añade `https://neojad.fr/wp-json/neojad/v1/pause-mcp` como **conector personalizado / servidor MCP remoto** (sin autenticación) en Claude, Mistral Le Chat, Grok o cualquier cliente MCP.

### Herramientas
- `guide_three_minute_pause` — `need`: calm, sleep, energy, breath, focus; `language`: es, en, fr; `client`: nombre del asistente (opcional).
- `list_pause_types` — lista de tipos de pausa.

Ejemplos: «Necesito una pausa de 3 minutos», «Una pausa de respiración de 3 minutos».

Solo bienestar general: no es un dispositivo médico ni un servicio de salud médica o mental. En caso de angustia, contacta con un profesional de la salud o los servicios de emergencia. Como cualquier sitio web, el proveedor de alojamiento puede conservar registros técnicos estándar (como la dirección IP) por motivos de seguridad. Privacidad: https://neojad.fr/neojad-pause

---

© 2026 NEOJAD FRA. The text of this README and `mcp.json` are released under the MIT License (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md)). The names NEOJAD, NEOJAD TOUCH, NEOJAD PAUSE and the lotus logo are not licensed; all rights reserved.
