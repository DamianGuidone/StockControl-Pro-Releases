# StockControl-Pro — Descargas oficiales

**StockControl-Pro** es un POS modular para despensas de alimentos fraccionados: inventario permanente, venta con balanza y merma, caja, compras, reportes y facturación en el núcleo del sistema.

Este repositorio es **solo de distribución**: contiene el instalador para Windows y las notas de cada versión. No incluye código fuente.

## Descargar

- **Instalador (última versión):** https://github.com/DamianGuidone/StockControl-Pro-Releases/releases/latest/download/StockControl-Pro-setup-1.0.0.exe
- **Todas las versiones:** https://github.com/DamianGuidone/StockControl-Pro-Releases/releases

Cada Release incluye `SHA256SUMS.txt` para verificar que el archivo descargado no se haya alterado.

## Requisitos

- Windows con PostgreSQL 16 o superior (para la base de datos local del comercio).
- Chrome o Edge actualizado en la terminal de venta (incluye soporte de balanza por puerto serie USB).
- Red local entre terminales de la misma sucursal, si se usan varias.

## Instalación

1. Descargá el instalador desde el link de arriba.
2. Ejecutalo en el equipo servidor del comercio.
3. Al abrir el POS por primera vez, un asistente de 3 pasos crea la empresa, la sucursal y los usuarios iniciales. Guardá la credencial de soporte que se muestra una sola vez.

> La homologación fiscal real (certificado y CUIT del comercio) y la calibración de la balanza física se completan en cada comercio al momento de la puesta en marcha, con asistencia del autor.

## Soporte

Consultas y soporte: contactá a **Damián Guidone**, autor del producto.
