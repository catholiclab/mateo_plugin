---
name: mateo-proactive-updates
description: Explica y ofrece recordatorios o tareas recurrentes del asistente para recibir resúmenes periódicos de Mateo Finance (diario o semanal) y aclara qué avisos automáticos existen hoy. Úsala cuando el usuario pida "avísame", "recuérdame", un resumen recurrente o notificaciones cuando termine una sincronización, llegue un pago o falle un banco.
---

# Resúmenes y avisos periódicos

## Qué existe hoy

- **Tareas o recordatorios recurrentes del asistente** (la función depende de la plataforma: por ejemplo tareas programadas en ChatGPT, automatizaciones en Claude o flujos en Grok/Cursor cuando el plan lo permita): el usuario puede pedir una rutina periódica que ejecute un resumen con las herramientas de Mateo Finance. Es la forma recomendada cuando la plataforma lo ofrece.
- **Correo de hallazgos**: Mateo Finance envía por correo un informe después de cada sincronización a los usuarios de la beta. No depende del asistente de IA.
- **Eventos MCP** (avisos asíncronos desde Mateo Finance hacia el asistente, por ejemplo `sync.completed`, `payment.due_soon`, `bank.connection_issue`): están **planificados, no disponibles todavía**. No prometas ni intentes suscribirte a eventos; si el usuario los pide, explícale que por ahora existen la tarea recurrente (si su plataforma la soporta) y el correo.

## Cómo ofrecer una tarea recurrente

1. Pregunta la frecuencia y la hora: por ejemplo diario a las 08:00 o semanal el lunes. Considera la zona horaria del usuario (`account.timezone` del resumen; por defecto America/Santiago).
2. Propón el contenido, por ejemplo:
   - "Cada mañana: haz mi resumen de cuenta con Mateo Finance (saldos, gastos de los últimos 7 días, gráfico por categoría), y avísame primero si hay movimientos sin clasificar o pagos que vencen en los próximos 7 días."
   - "Cada lunes: resume mi semana y cómo voy con mi meta."
3. Indica que la tarea debe usar el flujo de la skill `mateo-account-briefing` (parte por `get_account_summary`, con respaldo en `get_change_summary` + `get_balances`) y que, **en ejecuciones automáticas, no debe escribir cambios**: no clasifica, no guarda metas ni pide sincronizaciones; solo avisa y deja la acción para cuando el usuario responda.
4. Pide confirmación del texto de la tarea y pídele al usuario que la cree o active desde la UI de su asistente (tareas programadas, automatizaciones, etc., según corresponda). Si tienes la capacidad de programar tareas en este entorno, úsala solo después de su confirmación; si no, entrega el texto listo para copiar y explica dónde crearla en su plataforma.

## Límites y avisos

- Las tareas recurrentes pueden no estar disponibles en todos los planes o productos; si el usuario no puede crearlas, ofrece el correo de hallazgos o pedir el resumen manualmente.
- No programes nada sin que el usuario lo pida o lo acepte.
- Los resúmenes automáticos contienen datos financieros: recuérdale que llegan a su cuenta del asistente y que puede pausarlos o borrarlos cuando quiera.
- Si en el futuro el servidor anuncia soporte de eventos, la guía oficial vivirá en https://app.mateofinance.com/instalar.