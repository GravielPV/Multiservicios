# Multiservicio JM · Control de pagos

Panel web en español con administración y proyección. Servir la carpeta `dist` con cualquier servidor estático; por ejemplo `python -m http.server 5173 --directory dist`.

## Desplegar en Vercel

Importa el repositorio `GravielPV/Multiservicios` en Vercel. La configuración `vercel.json` publica directamente la carpeta `dist`, sin instalación ni compilación. No requiere variables de entorno. Cada actualización de la rama conectada puede desplegarse automáticamente con la integración Git de Vercel.

Compartir el enlace permite abrir la aplicación, pero no comparte los registros: cada navegador conserva su propia cartera. Los datos guardados en el dominio anterior no se trasladan al dominio de Vercel. Exporta e importa los clientes para trasladarlos; el CSV no traslada el historial de cierres. No hay autenticación propia ni base de datos central; configura la protección de acceso en Vercel si la necesitas.

## Uso

1. Usa **Importar Excel** para cargar una exportación de Multiservi (`.xlsx`, `.xls` o `.csv`, hasta 10 MB).
2. Selecciona hoja, fila de encabezados y columnas: nombre, cuota, vencimiento y estado opcional.
3. Revisa y confirma la importación. Reemplazar sustituye la lista; agregar omite filas idénticas y agrega las distintas. Exporta una copia antes de reemplazar.
4. **Registrar pago** marca una cuota completa. **Editar** permite corregirla y preparar la cuota siguiente.
5. **Abrir proyección** separa atrasados, pendientes y pagados en tres columnas, ordenadas por vencimiento. Rota páginas cada 12 segundos y pausa mientras hay un detalle abierto. Muestra por defecto el nombre del trabajador y su empresa; el código queda como referencia secundaria. Permite ocultar nombres y activar pantalla completa.
6. Selecciona una fila o tarjeta para consultar empresa, días de pago, próxima fecha de pago de la empresa, cuota y quincena. En **Editar**, configura empresa y días separados por coma. Cambiar los días de una empresa actualiza los clientes actuales de esa empresa; los cierres guardados conservan su información.

## Empresas y empleados

La sección **Empresas y trabajadores** muestra el total de empresas registradas, empleados con préstamos y empleados sin empresa. Cada empresa tiene un ID estable, nombre, días de pago y contacto opcional. Su tarjeta muestra empleados únicos, cuotas registradas, cuotas pendientes por cobrar y atrasos de toda la cartera, independientemente del filtro de quincena.

Selecciona una empresa para ver sus trabajadores y sus cuotas, agregar un trabajador o editar sus datos. Los días de pago y cambios de nombre se aplican a los registros actuales relacionados; los cierres anteriores conservan sus copias. Los datos existentes se migran automáticamente y se mantienen los importes y pagos.

Cada registro financiero sigue representando una cuota. Para relacionar varias cuotas con el mismo empleado usa un **código de empleado único** en toda la cartera. Sin código, cada registro conserva una identidad distinta: no se combinan personas solo por tener el mismo nombre. El código puede importarse con la columna opcional `codigo_empleado` y se conserva al exportar CSV. Las empresas se relacionan por ID y los nombres importados se normalizan para evitar duplicados por mayúsculas, acentos o espacios. Las empresas no se eliminan al reemplazar las cuotas mediante una importación.

## Calendario de cierres

El panel cierra el 15 y el 30. Febrero cierra el último día, incluido el 29 en años bisiestos. El día 31 inicia la quincena siguiente. Los días de pago de cada empresa son independientes del cierre. Los días de pago que no existen en un mes se ajustan al último día.

El cierre se genera una vez que pasa su fecha al abrir el panel o mediante la actualización de cada minuto mientras permanece abierto. Conserva una copia para consultar en **Consultar período**, sin modificarla al registrar pagos posteriores. Los registros vencidos sin pagar se arrastran; las cuotas futuras esperan su quincena. **Toda la cartera** permite consultar también las cuotas futuras y las ya pagadas de períodos anteriores.

No hay tareas de servidor cuando el panel está cerrado: al volver a abrir, los cierres pendientes se generan con los registros disponibles, no con una reconstrucción contable de cambios pasados. El historial comienza al activar esta versión. Importaciones, ediciones o eliminaciones anteriores a un cierre pueden afectar qué registros están disponibles en ese momento. No genera automáticamente cuotas nuevas ni modifica el sistema Multiservi. Exportar CSV descarga la vista seleccionada con empresa y días de pago; no respalda todo el historial de cierres.

Verde: cuota pagada. Rojo: cuota sin pagar con fecha anterior al día actual. Amarillo: cuota sin pagar que vence hoy o después. Fechas calculadas en America/Santo_Domingo. Moneda DOP. Una cuota por registro; no se calculan intereses, abonos ni contabilidad del préstamo.

## Alcance de los datos

Incluye datos ficticios identificados como ejemplo. El primer cliente nuevo o una importación sustituye la demostración. Los registros se guardan en localStorage y se sincronizan entre pestañas del mismo origen y navegador. No existe sincronización entre equipos ni conexión automática con Multiservi. La vista local y el sitio publicado tienen almacenamientos separados. No es una base de datos compartida. Exportar CSV sirve como respaldo e importarlo permite restaurarlo.

Para ajustar la importación al archivo real de Multiservi se necesita una exportación de muestra y conocer si contiene cuotas, saldos o movimientos. El importe esperado es la cuota, no el saldo total del préstamo. Los estados desconocidos y fechas inválidas bloquean la importación completa indicando las filas que deben corregirse. Las fechas de texto aceptadas son AAAA-MM-DD y DD/MM/AAAA.

## Verificación

`npm ci` y `npm test`. Pruebas de lógica y DOM con JSDOM; no sustituyen una revisión visual en navegador.

SheetJS CE 0.20.3 está incluido en `dist/xlsx.full.min.js`, descargado del CDN oficial: https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js. Licencia Apache 2.0; ver `dist/SHEETJS-LICENSE.txt`. Las hojas se procesan en el navegador sin enviarse al servidor.
