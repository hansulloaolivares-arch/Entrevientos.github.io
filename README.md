# Dashboard Ejecutivo — Condominio El Amanecer

Panel web ejecutivo alimentado en vivo desde Google Sheets mediante **Google Apps Script** (`?api=true`) y alojado en **GitHub Pages**, con actualización automática cada **1 hora**.

## Enlaces del proyecto
- **API Web App (Apps Script):** `https://script.google.com/macros/s/AKfycbwRgX87nCyQ1Sev2GbDoDA0LpYsEWfQ_c5gZ1Ti9awo9Dm67rQObBZ-kd0OXJCEKRYI/exec`
- **Google Sheets (Fuente de datos):** [Abrir planilla](https://docs.google.com/spreadsheets/d/1lcySRnqq8ViScL9iVtvpPbSU-Pp1RHLEUxwfM23O5uo/edit?resourcekey=&pli=1&gid=1345702602#gid=1345702602)

## Hojas utilizadas en Google Sheets
- **`Gastos comunes`**: Cálculo de recaudación histórica, deuda acumulada, adherencia y estado financiero por lote (excluyendo filas de resumen como `valor cuota`, `n°LOTE` y `TOTAL CUOTA`).
- **`Reparaciones`**: Registro de intervenciones, fechas, montos y desglose de egresos.
- **`SociosAlDia`**: Matriz mensual de cumplimiento por lote (`A1` a `A10`).

## Orden de KPIs
1. **Saldo Neto Operacional** (`Total Recaudado - Gasto en Reparaciones`)
2. **Gasto en Reparaciones**
3. **Deuda Acumulada**
4. **Total Recaudado**

## Actualización automática cada 1 hora
1. **En Google Apps Script (`Code.gs`):**
   - Ejecuta `setupHourlyTrigger()` una vez para activar el disparador de tiempo cada **1 hora** sobre `refreshDashboardData()`.
   - La implementación está publicada como **Aplicación web** con acceso **Cualquier persona** para permitir la lectura del JSON desde GitHub Pages.
2. **En GitHub / GitHub Pages:**
   - Sube `index.html` y `README.md` a la rama principal (`main`) de tu repositorio.
   - Activa **GitHub Pages** en **Settings → Pages** (Branch: `main`, Folder: `/ (root)`).
   - El frontend también ejecuta `setInterval(cargarDatos, 3600000)` para refrescar los datos cada **1 hora** mientras la página permanezca abierta.