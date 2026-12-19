# 🧾 Facturas para autónomos

Programa de facturación para autónomos de España en **un solo archivo HTML**: no hay que instalar nada, no necesita servidor y tus datos no salen de tu ordenador.

## Qué hace

- **Facturas con todos los datos obligatorios**: número, fecha, tus datos y los del cliente con NIF, conceptos, base imponible, tipo y cuota de IVA, y motivo de la exención si el IVA es 0 %.
- **Numeración automática** por serie y año (`A-2026-001`, `A-2026-002`…). Avisa si intentas repetir un número.
- **IVA** al 21, 10, 4 o 0 % y **retención de IRPF** al 15 o 7 % (o sin retención).
- **PDF**: el botón "Guardar como PDF" abre la ventana de impresión con la factura en A4, lista para elegir "Guardar como PDF".
- **Clientes guardados**, para no escribir sus datos cada vez.
- **Lista de facturas** con buscador, estado "Cobrada / Pendiente" y total pendiente de cobro.
- **Resumen por trimestre** con ingresos, IVA repercutido (modelo 303) e IRPF retenido (modelo 130), con los plazos.
- **Exportar a Excel** (.csv) y **copia de seguridad** (.json) para no perder nada.

## Uso

1. Descarga `index.html` y ábrelo con Chrome, Edge o Firefox.
2. Ve a **Mis datos y clientes**, rellena tus datos y añade un cliente.
3. En **Nueva factura**, añade los conceptos y pulsa **Guardar**. Luego pulsa **Guardar como PDF**.

Los datos se guardan en el navegador (localStorage). **Descarga una copia de seguridad de vez en cuando**: si borras los datos del navegador o cambias de ordenador, la puedes restaurar.

## Importante

- Es una herramienta de ayuda, **no un asesoramiento fiscal**. Revisa tus impuestos con un gestor.
- Los resúmenes trimestrales solo incluyen las facturas **emitidas**. Para los modelos 303 y 130 también cuentan tus gastos.
- La normativa **VERI\*FACTU** (Ley Antifraude) obligará a usar programas de facturación certificados que envían los registros a Hacienda. Esta herramienta **no** está certificada: antes de que te sea obligatorio, comprueba los plazos que te afectan y usa un programa homologado si hace falta.

## Licencia

MIT
