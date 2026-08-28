# Money Elite GOD

Mini app/PWA para iPhone y GitHub Pages.

## Módulos
- Horas extra con cálculo de sueldo estimado.
- Gastos dinámicos: concepto, categoría, gasto aproximado, semana, gasto real posterior y estado Pagado/Pendiente.
- Totales planeados y reales automáticos con opción de ajuste manual semanal o mensual.
- Sueldo semanal inicialmente Pendiente; se captura manualmente o se asigna desde una nómina QR.
- Balance semanal y mensual usando sueldos recibidos menos gastos reales pagados.
- Deudas completamente separadas del módulo de Gastos; cada abono reduce el saldo pendiente.
- Escáner de nómina QR con detección de parámetros `id`/UUID y `tt`/total cuando están disponibles.
- Configuración privada guardada únicamente en localStorage del dispositivo.
- Respaldo completo JSON.

## GitHub Pages
1. Crea un repositorio público nuevo.
2. Sube todo el contenido de esta carpeta a la raíz del repositorio.
3. Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
4. Abre la URL desde Safari en iPhone → Compartir → Agregar a pantalla de inicio.

## Privacidad
Los datos financieros que captures no se escriben dentro del repositorio. Se almacenan en el almacenamiento local del navegador del dispositivo. El repositorio solo contiene el código de la aplicación.

## Cámara QR
La cámara requiere HTTPS; GitHub Pages ya utiliza HTTPS. El lector usa `BarcodeDetector` cuando el navegador lo ofrece. Si no está disponible, la app incluye captura manual del contenido QR.
