# Comparables financieros para talleres mecanicos B2B y flotas

Fecha de trabajo: 2026-05-30. Fuentes locales en `balances_comparables/`.

## Lectura ejecutiva

Edenred debe usarse como comparable de plataforma/intermediacion, no como comparable puro de taller con stock propio. Para estudiar inventarios, repuestos, capital de trabajo y ciclo de caja, los mejores comparables son Monro, Halfords, Boyd Group y, con matices, Formula One Auto Centres. Driven Brands aporta una lectura de franquicias y tiendas propias, pero su mezcla de segmentos y los restatements informados reducen la limpieza del analisis. ZIGUP y Element Fleet Management son mejores para gestion de flotas/intermediacion que para inventario de repuestos.

## Ranking por uso

| Uso analitico | Mejores comparables | Comentario |
|---|---|---|
| Inventario/repuestos/neumaticos | Monro, Halfords, Formula One, Boyd | Monro y Halfords son los mas claros; Boyd agrega WIP de reparaciones; Formula One muestra stock bajo y AP alto. |
| Capital de trabajo/ciclo de caja | Monro, Halfords, Boyd, Formula One | Monro y Formula One tienen CCC negativo por financiacion de proveedores; Halfords es mas balanceado. |
| Taller propio/red propia | Monro, Halfords Autocentres, Boyd, Formula One, Kwik-Fit, ATS Euromaster | Kwik-Fit y ATS quedan como cualitativos hasta tener OCR/iXBRL util. |
| Franquicias mantenimiento automotor | Driven Brands | Mezcla franquicias, tiendas propias, car wash, collision y maintenance. |
| Fleet management/intermediacion | Element Fleet Management, ZIGUP, Edenred | Buenos para fees, gestion y receivables; malos para inventario de repuestos. |
| Retail autopartes/neumaticos + servicios | Halfords, AutoCanada | AutoCanada esta dominada por inventario de vehiculos; usar solo con cuidado para parts/service. |

## Tabla de modelos y comparabilidad

| Empresa | Pais | Cotiza | Modelo | Fuente local | Inventario propio | Comparable Edenred | Comparable taller B2B flotas |
|---|---|---:|---|---|---|---|---|
| Monro Inc. | EE.UU. | Si, NASDAQ: MNRO | Red propia de talleres/neumaticos | `Monro_FY2025_10-K.pdf` | Si: partes, aceite y neumaticos | Bajo/medio | Muy alto |
| Halfords Group | Reino Unido | Si, LSE: HFD | Retail + autocentres + mobile + B2B fleet | `Halfords_FY2025_Annual_Report.pdf` | Si: finished goods, neumaticos/autopartes; incluye inventario controlado por terceros | Medio | Muy alto |
| Boyd Group Services | Canada/EE.UU. | Si, TSX: BYD | Red propia de collision repair | `Boyd_Group_FY2024_Annual_Report.pdf` | Si: partes/materiales y work-in-process | Bajo | Alto |
| Formula One Auto Centres | Reino Unido | No | Red propia de autocentres | `Formula_One_Auto_Centres_FY2025_Accounts.pdf` + `.xhtml` | Si: stocks por centro, NRV y slow moving | Bajo | Alto |
| Driven Brands | EE.UU./global | Si, NASDAQ: DRVN | Franquicias + tiendas propias | `Driven_Brands_FY2025_10-K_mirror.pdf` | Si, pero mezclado: aceite, lubricantes, jabon, auto glass | Medio | Medio |
| ATS Euromaster | Reino Unido | No | Neumaticos/mantenimiento/flotas | `ATS_Euromaster_FY2024_Accounts.pdf` | Probable; PDF escaneado no extraible sin OCR | Bajo | Alto cualitativo |
| Kwik-Fit GB | Reino Unido | No | Red de talleres/neumaticos | `Kwik-Fit_GB_FY2025_Group_Accounts.pdf` | Probable; PDF escaneado no extraible sin OCR | Bajo | Alto cualitativo |
| ZIGUP / Redde Northgate | Reino Unido/Espana | Si, LSE: ZIG | Rental, claims, repair/fleet management | `ZIGUP_FY2025_Annual_Report.pdf` | Si, pero menor: vehiculos para reventa + repuestos/consumibles | Alto | Medio |
| Element Fleet Management | Canada/global | Si, TSX: EFN | Fleet management puro | `Element_Fleet_Management_FY2024_Report_to_Shareholders.pdf` | No relevante | Muy alto | Bajo para stock |
| AutoCanada | Canada | Si, TSX: ACQ | Concesionarias + parts/service/collision | `AutoCanada_FY2024_Annual_Financial_Statements.pdf` | Si, pero dominado por vehiculos; parts/accessories es pequeno | Bajo | Medio |

## Datos financieros y ratios

Cifras en millones de moneda reportada, salvo Formula One en GBP millones convertido desde cuentas en GBP. Los ratios usan promedio entre cierre actual y anterior cuando estaba disponible.

| Empresa | Moneda | Ventas | Costo usado | Inventario cierre | AR cierre | AP cierre | Capital trabajo | Rot. inv. | Dias inv. | DSO | DPO | Ciclo operativo | Ciclo efectivo |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Monro FY2025 | USD | 1,195.3 | 777.7 | 181.5 | 11.8 | 322.6 | -246.9 | 4.6x | 78.7 | 3.6 | 134.8 | 82.3 | -52.5 |
| Halfords FY2025 | GBP | 1,715.2 | 846.1 | 225.2 | 68.9 | 213.6 | -56.7 | 3.7x | 99.8 | 14.1 | 98.4 | 113.9 | 15.5 |
| Boyd FY2024 | USD | 3,070.3 | 1,673.8 | 73.1 | 120.6 | 306.9 | -164.4 | 22.1x | 16.5 | 15.8 | 70.5 | 32.3 | -38.1 |
| Formula One FY2025 | GBP | 94.1 | 31.2 | 2.8 | 0.4 | 14.6 | -5.7 | 12.2x | 30.0 | 1.8 | 167.6 | 31.8 | -135.8 |
| Driven Brands FY2024 | USD | 2,339.6 | 1,254.1* | 67.5 | 179.6 | 95.3 | 277.2 | 16.6x* | 21.9* | 25.8 | 23.7* | 47.7* | 24.1* |
| ZIGUP FY2025 | GBP | 1,812.6 | 1,414.7 | 28.5 | 378.1 | 202.6 | 59.4 | 42.4x | 8.6 | 80.5 | 50.3 | 89.1 | 38.8 |
| AutoCanada FY2024 | CAD | 5,351.7 | 4,469.4 | 947.3 | 173.6 | 177.5 | -282.6 | 4.3x | 85.8 | 13.5 | 17.0 | 99.3 | 82.3 |

*Driven: no presenta un COGS unico como taller puro. Use una aproximacion de expenses de tiendas propias + independently-operated + supply/other expenses. No mezclar este ratio con Monro/Halfords/Boyd sin advertencia.

## Notas contables utiles

- Monro: los inventarios consisten en partes automotrices, aceite y neumaticos; se miden al menor entre costo promedio ponderado y valor neto realizable. Es el comparable mas limpio para red propia de talleres con stock.
- Halfords: inventarios a menor entre costo y VNR, con costo promedio ponderado, rebates de proveedores y reconocimiento de inventario controlado aun si esta en terceros. Su nota de inventarios muestra GBP 225.2m y provision de GBP 11.5m.
- Boyd: inventario a menor entre costo FIFO y VNR. Desagrega partes/materiales USD 26.7m y work-in-process USD 46.5m; esto es especialmente util para talleres donde hay reparaciones abiertas al cierre.
- Formula One: stocks a menor entre costo y VNR, con allowance por obsoleto/slow-moving y stock sale-or-return; usa last cost como aproximacion del costo por centro.
- Driven Brands: inventario a menor entre costo y VNR; compra aceite, lubricantes, jabon y auto glass en volumen, neto de rebates. Comparable mixto, no puro.
- ZIGUP: inventario incluye vehiculos usados para reventa y spare parts/consumables. Buen comparable de gestion de flotas y accident management, no de taller con stock.
- AutoCanada: inventario incluye vehiculos nuevos/usados/demo y partes/accesorios; parts/accessories fue CAD 46.5m sobre inventario total CAD 947.3m. Sirve para posventa, pero el balance esta dominado por vehiculos.
- Element: ingresos incluyen fleet maintenance and accident management fees, vendor commissions y servicios de flotas, pero no tiene inventario operativo comparable a un taller.

## Conclusiones

Para estudiar un taller mecanico B2B orientado a flotas con repuestos propios, usaria como set principal: Monro, Halfords, Boyd y Formula One. Monro explica mejor el negocio de taller/neumaticos con inventario propio; Halfords permite ver la mezcla B2C/B2B, retail y autocentres; Boyd aporta la logica de reparaciones en curso; Formula One es muy util como taller privado UK con stock relativamente chico y fuerte financiamiento de proveedores.

Para Edenred, separaria otro set: Element, ZIGUP, Edenred y, parcialmente, Driven Brands. Ese set ayuda a entender revenue por fees, gestion de mantenimiento, intermediacion y cuentas por cobrar/contract assets, pero no debe usarse para inferir niveles normales de inventario de repuestos.

ATS Euromaster y Kwik-Fit deberian mantenerse como comparables cualitativos por modelo operativo. Para usarlos cuantitativamente hace falta OCR o una version iXBRL util; los PDFs locales son escaneados y la extraccion automatica no trajo texto.

