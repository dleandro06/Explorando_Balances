# Glosario de ratios comparables

Este glosario explica las columnas y abreviaturas usadas en `ratios_comparables.csv`.

## Columnas

| Termino | Explicacion |
|---|---|
| `empresa` | Nombre de la compania comparable analizada. |
| `periodo` | Ejercicio fiscal del balance o reporte anual usado. |
| `moneda` | Moneda de las cifras: `USD` dolares estadounidenses, `GBP` libras esterlinas, `CAD` dolares canadienses. |
| `modelo` | Tipo de negocio principal usado para clasificar la comparabilidad. |
| `ventas` | Ingresos del periodo. En los reportes puede aparecer como sales, revenue o turnover. |
| `costo_usado` | Costo usado para calcular rotacion y dias de inventario. Normalmente es cost of sales. En Driven Brands es una aproximacion porque no reporta un costo de ventas unico comparable. |
| `inventario_cierre` | Inventarios al cierre. Puede incluir repuestos, neumaticos, aceite, partes, materiales, trabajo en proceso, vehiculos o consumibles segun la empresa. |
| `ar_cierre` | Cuentas por cobrar comerciales al cierre. Es dinero que clientes, aseguradoras, flotas u otros terceros le deben a la empresa. |
| `ap_cierre` | Cuentas por pagar comerciales al cierre. Es dinero que la empresa debe a proveedores. |
| `capital_trabajo` | Activos corrientes menos pasivos corrientes. Si es negativo, la empresa financia parte del negocio con proveedores, deuda corriente u otros pasivos corrientes. |
| `rotacion_inventario` | Costo usado dividido por inventario promedio. Indica cuantas veces rota el inventario durante el ano. |
| `dias_inventario` | Inventario promedio dividido por costo usado, multiplicado por 365. Estima cuantos dias permanece el inventario antes de convertirse en venta o costo. |
| `dso` | Dias promedio de cobranza. Cuentas por cobrar promedio dividido por ventas, multiplicado por 365. |
| `dpo` | Dias promedio de pago a proveedores. Cuentas por pagar promedio dividido por costo usado, multiplicado por 365. |
| `ciclo_operativo` | Dias de inventario mas `dso`. Estima dias desde comprar o mantener inventario hasta cobrar la venta. |
| `ciclo_efectivo` | Ciclo operativo menos `dpo`. Estima dias netos de caja que la empresa debe financiar. Si es negativo, cobra o rota antes de pagar a proveedores. |
| `nota` | Advertencia o aclaracion sobre la calidad del dato y la comparabilidad. |

## Abreviaturas

| Abreviatura | Significado |
|---|---|
| `AR` | Accounts receivable: cuentas por cobrar comerciales. |
| `AP` | Accounts payable: cuentas por pagar comerciales. |
| `DSO` | Days Sales Outstanding: dias de cuentas por cobrar. |
| `DPO` | Days Payable Outstanding: dias de cuentas por pagar. |
| `CCC` | Cash Conversion Cycle: ciclo de efectivo. En el CSV aparece como `ciclo_efectivo`. |
| `COGS` | Cost of goods sold o cost of sales: costo de ventas. En el CSV aparece como `costo_usado`. |
| `FY` | Fiscal year: ejercicio fiscal. |
| `GBP` | Libra esterlina. |
| `USD` | Dolar estadounidense. |
| `CAD` | Dolar canadiense. |
| `NRV` | Net realizable value: valor neto realizable. Precio estimado de venta menos costos necesarios para vender o completar el bien. |
| `VNR` | Valor neto realizable; equivalente en espanol de `NRV`. |
| `WIP` | Work-in-process: trabajo en proceso. En talleres, reparaciones abiertas o no terminadas al cierre. |
| `B2B` | Business to business: ventas o servicios a empresas, por ejemplo flotas. |
| `B2C` | Business to consumer: ventas o servicios a consumidores finales. |
| `fleet` | Flota de vehiculos de una empresa u organizacion. |
| `parts/accessories` | Partes y accesorios: repuestos, autopartes e insumos de posventa. |
| `supplier finance` | Financiacion de proveedores o supply chain finance. Programa que permite extender plazos de pago o que proveedores cobren anticipadamente a traves de una entidad financiera. |
| `trade receivables` | Cuentas por cobrar comerciales. |
| `trade payables` | Cuentas por pagar comerciales. |
| `current assets` | Activos corrientes: activos esperados de convertirse en caja o consumirse dentro de un ano. |
| `current liabilities` | Pasivos corrientes: obligaciones esperadas de pagarse dentro de un ano. |

