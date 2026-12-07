# Multiservicio JM · Control de pagos

Panel web en español con administración y proyección. Servir la carpeta `dist` con cualquier servidor estático; por ejemplo `python -m http.server 5173 --directory dist`.

## Uso

1. Usa **Importar Excel** para cargar una exportación de Multiservi (`.xlsx`, `.xls` o `.csv`, hasta 10 MB).
2. Selecciona hoja, fila de encabezados y columnas: nombre, cuota, vencimiento y estado opcional.
3. Revisa y confirma la importación. Reemplazar sustituye la lista; agregar omite filas idénticas y agrega las distintas. Exporta una copia antes de reemplazar.
4. **Registrar pago** marca una cuota completa. **Editar** permite corregirla y preparar la cuota siguiente.
5. **Abrir proyección** muestra los tres colores y rota páginas cada 12 segundos. Muestra códigos por defecto; permite mostrar nombres y activar pantalla completa.

Verde: cuota pagada. Rojo: cuota sin pagar con fecha anterior al día actual. Amarillo: cuota sin pagar que vence hoy o después. Fechas calculadas en America/Santo_Domingo. Moneda DOP. Una cuota por registro; no se calculan intereses, abonos ni contabilidad del préstamo.

## Alcance de los datos

Incluye datos ficticios identificados como ejemplo. El primer cliente nuevo o una importación sustituye la demostración. Los registros se guardan en localStorage y se sincronizan entre pestañas del mismo origen y navegador. No existe sincronización entre equipos ni conexión automática con Multiservi. La vista local y el sitio publicado tienen almacenamientos separados. No es una base de datos compartida. Exportar CSV sirve como respaldo e importarlo permite restaurarlo.

Para ajustar la importación al archivo real de Multiservi se necesita una exportación de muestra y conocer si contiene cuotas, saldos o movimientos. El importe esperado es la cuota, no el saldo total del préstamo. Los estados desconocidos y fechas inválidas bloquean la importación completa indicando las filas que deben corregirse. Las fechas de texto aceptadas son AAAA-MM-DD y DD/MM/AAAA.

## Verificación

`npm ci` y `npm test`. Pruebas de lógica y DOM con JSDOM; no sustituyen una revisión visual en navegador.

SheetJS CE 0.20.3 está incluido en `dist/xlsx.full.min.js`, descargado del CDN oficial: https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js. Licencia Apache 2.0; ver `dist/SHEETJS-LICENSE.txt`. Las hojas se procesan en el navegador sin enviarse al servidor.
