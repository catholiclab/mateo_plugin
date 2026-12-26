# mateo_plugin

Repositorio mínimo para publicar **Mateo Finance** (MCP + skills) en las tiendas de **ChatGPT**, **Claude** y **Grok Bot / Cursor**, más notas de envío para **Gemini**.

## Estructura

| Ruta | Uso |
|------|-----|
| `skills/` | **Fuente única** de las seis skills (`mateo-onboarding`, `mateo-finance-guide`, `mateo-account-briefing`, `mateo-classify-movements`, `mateo-financial-goal`, `mateo-proactive-updates`). |
| `chatgpt/` | Raíz del ZIP para OpenAI (manifiesto portable + `mcp.json` + assets + copia de `skills/`). |
| `claude/` | Carpeta que Anthropic lee en GitHub (`Plugin path = claude`). |
| `grokbot/` | Manifiesto Cursor/Grok Bot + `mcp.json` + assets + copia de `skills/`. |

Cada tienda exige rutas relativas dentro de su carpeta de envío; los ZIP y los portales **no resuelven** symlinks ni `../`. Por eso `skills/` se **copia** tal cual en `chatgpt/skills/`, `claude/skills/` y `grokbot/skills/`. Tras editar la fuente en `skills/`, vuelve a copiar (o regenera con tu propio script local; no vive en este repo).

Conector MCP remoto común: `https://app.mateofinance.com/mcp` (OAuth; scopes típicos `finance.read` y `categories.write` en ChatGPT).

---

## Descarga de paquetes `.zip` (GitHub Releases)

En cada push a `main` que toque `chatgpt/`, `claude/`, `grokbot/` o `skills/`, GitHub Actions vuelve a generar y publicar tres ZIP en el release rolling **`latest`**. Los `.zip` **no** se guardan en el repositorio; solo en Releases.

| Paquete | Descarga directa |
|---------|------------------|
| ChatGPT | [mateo-finance-chatgpt.zip](https://github.com/catholiclab/mateo_plugin/releases/latest/download/mateo-finance-chatgpt.zip) |
| Claude | [mateo-finance-claude.zip](https://github.com/catholiclab/mateo_plugin/releases/latest/download/mateo-finance-claude.zip) |
| Grok Bot / Cursor | [mateo-finance-grokbot.zip](https://github.com/catholiclab/mateo_plugin/releases/latest/download/mateo-finance-grokbot.zip) |

También puedes disparar el workflow manualmente en **Actions → Release plugin ZIPs → Run workflow**.

---

## ChatGPT (OpenAI)

**Opción recomendada — ZIP desde GitHub Releases**

1. Descarga [mateo-finance-chatgpt.zip](https://github.com/catholiclab/mateo_plugin/releases/latest/download/mateo-finance-chatgpt.zip).
2. Sube el archivo en el flujo de revisión / instalación de plugins de OpenAI (ChatGPT).

**Alternativa — empaquetar en local** (no commitees el ZIP):

```bash
cd chatgpt && zip -r ../mateo-finance-chatgpt.zip .
```

Requisitos habituales de revisión: verificación de identidad/marca, dominio `mateofinance.com`, OAuth con DCR en `mcp.json`, cuenta demo con bancos de prueba y casos en `plugin.json` → `extensions.com.openai.review`.

---

## Claude (Anthropic)

Puedes instalar el plugin de dos maneras:

### 1. Desde el repositorio (GitHub) — recomendado para el directorio público

1. Repo público: `https://github.com/catholiclab/mateo_plugin`.
2. En el portal de plugins de Claude, **Plugin path** = `claude` (sin ZIP).
3. Si el conector MCP no aparece solo, regístralo apuntando a `claude/.mcp.json` / URL `https://app.mateofinance.com/mcp`.
4. Revisa `claude/README.md` (requerido por Claude) y las seis skills en `claude/skills/`.

### 2. Con archivo `.zip`

1. Descarga [mateo-finance-claude.zip](https://github.com/catholiclab/mateo_plugin/releases/latest/download/mateo-finance-claude.zip).
2. Sube el ZIP en el flujo de plugins de Claude donde se acepte paquete local.

---

## Grok Bot / Cursor

### 1. Con archivo `.zip`

1. Descarga [mateo-finance-grokbot.zip](https://github.com/catholiclab/mateo_plugin/releases/latest/download/mateo-finance-grokbot.zip).
2. Instálalo o súbelo donde el cliente (Grok Bot / Cursor) acepte un paquete ZIP de plugin.

### 2. Desde el repositorio (Marketplace)

1. Envío en [Submit a plugin](https://grok.com/marketplace/submit-a-plugin): URL del repo `https://github.com/catholiclab/mateo_plugin` (carpeta `grokbot/` en el marketplace) o URL del MCP.
2. Marca **Grok Bot** y **Cursor** según corresponda.
3. Logo en `grokbot/assets/` y cuenta demo para revisión.

**Grok chat** en marketplace figura como *coming soon*; hoy el MCP manual suele configurarse en [grok.com/connectors](https://grok.com/connectors).

---

## Gemini (Google Connected Apps Platform)

**Diferencia clave:** la tienda de consumo de Gemini **no sube skills** del repo. Solo registras el **servidor MCP remoto** + **OAuth 2.1** (PKCE + DCR). Las reglas de las seis skills (empezar por el resumen, nunca pedir claves bancarias, no asesoría de inversión, no mover dinero, no mezclar monedas) deben vivir en las **`instructions` del servidor MCP** y en las descripciones de cada tool en el backend.

Los skills sí pueden empaquetarse aparte para **Gemini CLI** (`gemini-extension.json`) o **Gemini Enterprise** (ZIPs propios); este repo no incluye esos paquetes.

**Pasos de envío (resumen):**

1. Solicitar acceso preview en [Google Connected Apps](https://developers.google.com/connected-apps).
2. Registrar la app en Google Connected Console (MCP URL, OAuth, branding).
3. Probar con testers `@gmail.com`.
4. Enviar a revisión.

### Backlog (backend / producto Gemini)

- [ ] Servir `https://app.mateofinance.com/.well-known/google-connected-apps` con `200` sin redirects y cuerpo `{"verification_tokens":[...]}` (hoy `404`).
- [ ] Permitir redirect URIs de Google (`https://oauth-redirect.googleusercontent.com/r/*`, `/a/*`, sandbox/test) y verificar que `refresh_token` no rote al refrescar.
- [ ] Reforzar `instructions` del servidor MCP y descripciones de tools con las reglas clave de los skills.
- [ ] Logo SVG cuadrado ≥500 px + PNG 512×512; ficha en inglés/español (&lt;30 palabras, ≥3 capacidades, ≥3 prompts de ejemplo con `@MateoFinance`).

---

Licencia MIT en `LICENSE`. Sitio y soporte: [mateofinance.com](https://mateofinance.com).