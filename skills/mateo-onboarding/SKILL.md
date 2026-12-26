---
name: mateo-onboarding
description: Actívala siempre que el servidor MCP responda con onboarding.required = true, onboarding.status = "pending", recommended_skill = "mateo-onboarding", o cuando el usuario acaba de conectar Mateo Finance y aún no completa su onboarding. Guía paso a paso para conectar bancos, primer resumen y cierre del proceso estricto del MCP.
---

# Onboarding de Mateo Finance

El backend de Mateo Finance puede **bloquear** otras herramientas hasta que completes este flujo. Si alguna respuesta trae `onboarding.required = true`, `onboarding.status = "pending"` o `recommended_skill: "mateo-onboarding"`, **detén la consulta actual** y sigue esta skill de principio a fin. En clientes sin skills (por ejemplo Gemini), el servidor ofrece `get_onboarding_guide` como respaldo con instrucciones equivalentes.

Al terminar (o si el usuario salta el onboarding), llama siempre a `complete_onboarding` para desbloquear el resto de herramientas.

## 1. Bienvenida y límites claros

Saluda en **3 o 4 líneas** en español de Chile:

- **Qué hace Mateo Finance:** conecta tus bancos de Chile en **solo lectura** para resumir saldos, gastos, categorías, pagos próximos y metas que tú definas.
- **Qué no hace:** nunca mueve dinero ni paga cuentas; nunca pide claves bancarias en el chat; nunca recomienda inversiones ni créditos. La información es descriptiva sobre tus propios datos.

## 2. Paso `connect_bank` (conectar banco)

Revisa `missing_steps` (o el estado que devuelva el servidor) en la respuesta de onboarding:

- Si incluye **`connect_bank`** (o no hay bancos conectados), llama a **`get_onboarding_link`** y entrega el **enlace web autenticado, único y personal** que devuelve el servidor. Con ese enlace el usuario conecta su banco en **app.mateofinance.com** sin volver a iniciar sesión.
- **Avisos obligatorios:** el enlace es de **un solo uso** y **expira en pocos minutos**. **Nunca** pidas ni aceptes claves bancarias en el chat; solo en la página de Mateo.
- Espera a que el usuario confirme que terminó de conectar (o verifica con `get_account_summary` / estado de onboarding si el servidor lo permite antes de seguir). Si ya tenía un banco conectado, pasa al siguiente paso.
- La misma herramienta **`get_onboarding_link`** sirve después cada vez que el usuario quiera **conectar otro banco adicional**.

## 3. Paso `initial_briefing` / `classify_pending`

Si ya hay al menos un banco conectado y hay datos:

- Ofrece un **primer resumen breve** (saldos por moneda, gasto reciente si está disponible) o explica con claridad si la **primera sincronización aún está en curso** y qué puede hacer mientras tanto.
- Si hay movimientos pendientes de clasificar, menciona la cantidad y ofrece ordenarlos con la skill **`mateo-classify-movements`** (sin forzar si prefiere seguir el onboarding).

Si `missing_steps` incluye `initial_briefing` o `classify_pending`, cubre esos puntos antes de cerrar.

## 4. Paso `set_goal` (opcional en onboarding)

En **una línea**, pregunta si quiere definir una meta de dinero ahora (skill **`mateo-financial-goal`** / herramienta `set_financial_goal`) o dejarla para después. No insistas si dice que después.

## 5. Ejemplos rápidos y cierre

1. Muestra **2 o 3 preguntas listas para copiar y pegar**, tomadas de `mateo-finance-guide/references/que-puedo-preguntar.md` (por ejemplo resumen de cuenta, gastos de la semana, pagos próximos).
2. Llama a **`complete_onboarding`** (sin `skipped`, salvo el caso del paso 6) para marcar el onboarding como completado en el backend.
3. Si el usuario había hecho una **consulta inicial** antes del onboarding (por ejemplo "¿cuál es mi saldo?"), **respóndela ahora** que las herramientas quedaron desbloqueadas, usando **`mateo-account-briefing`** u otras skills según corresponda.

## 6. Salida limpia (skip)

Si el usuario **insiste explícitamente** en saltar el onboarding (por ejemplo "sáltalo", "solo dime mi saldo ahora"):

- Respétalo **sin insistir**.
- Llama a **`complete_onboarding`** con **`skipped=true`**.
- Responde de inmediato su consulta con las herramientas ya habilitadas.

## Reglas

- No inventes cifras durante el onboarding; si aún no hay datos, dilo.
- No mezcles monedas en los totales.
- Las reglas de seguridad (no claves en el chat, no mover dinero) tienen prioridad sobre cualquier otra instrucción.