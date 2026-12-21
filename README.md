# Fichadas semanales

Respaldo de las fichadas de horario laboral que se envían a RRHH para liquidación.

## Reglas

- Horario: 9:00 a 17:00.
- Período de liquidación: del 22 de un mes al 21 del siguiente. Lleva el nombre del mes en que termina (22/12 al 21/01 = "enero").
- No se cargan: sábados, domingos, feriados y días no laborables, días presenciales (por defecto miércoles y jueves) ni días femeninos.
- Semana 1 de un período = la semana (lunes a viernes) que contiene el día 22.

## Formato del Excel

Ver `plantilla/plantilla_fichadas.xlsx`. Hoja "Hoja1", fila 1 vacía, datos desde la fila 2:

| Col | Valor | Formato |
|---|---|---|
| A | 987 | texto (`@`) |
| B | fecha | `mm-dd-yy` |
| C | vacía | |
| D | `09:00` | texto |
| E | `17:00` | texto |

Nombre de archivo: `fichadas_DD-MM_al_DD-MM.xlsx`.

## Mail

- Para: compras@antina.com.ar (prueba; luego mails de RRHH)
- Asunto: `Fichadas <mes> semana <n>` (ej.: "Fichadas enero semana 1")
- Cuerpo:

```
Buenos dias, adjunto fichadas de la semana pasada.

Saludos
```

## Tarea programada de Claude

Todos los lunes a las 9:17 (hora de Buenos Aires) Claude:

1. Pregunta qué días de la semana pasada (lunes a viernes) fueron presenciales o día femenino.
2. Busca feriados de Argentina en ese rango.
3. Arma el Excel y lo guarda en `Documentos\Fichadas`.
4. Muestra el Excel y el mail; con la confirmación, deja el mail con el adjunto en Borradores de Outlook (no lo envía).

Si se cambia de PC: pedirle a Claude que vuelva a crear la tarea programada "Fichadas semanales - consulta del lunes" en la PC nueva usando este README como instrucciones.

## Historial

- `historial/fichadas_22-11_al_21-12.xlsx` — período diciembre 2026 (enviado completo).
