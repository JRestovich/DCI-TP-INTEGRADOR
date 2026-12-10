## Información complementaria ##
Para el alcance del TP solo es necesario colocar las hojas de datos más relevantes que se usaron en el diseño de PCB.
Pero el alumno puede completarlo tanto como desee.

### Conectores de la placa original

- `4UCON_17311_JST_PH.pdf`: plano del fabricante 4UCON, dibujo 17311, revisión A. Para CN2, se usa la variante de 2 contactos (CKT. 2), paso 2 mm, acodada y SMD. La biblioteca del esquemático original menciona 17311 y usa la huella `JSTPH2`.
  Fuente: https://cdn-shop.adafruit.com/datasheets/17311.pdf

- `USB_C_Adafruit_4458_C12876_datasheet.png`: plano mecánico, asignación de contactos y patrón de PCB del conector USB-C vendido por Adafruit como producto 4458. Adafruit confirma expresamente que es el conector usado en el Micro Lipo Charger USB-C (4410). El nombre de huella Eagle es `USB_C_CUSB31-CFM2AX-01-X`.
  Fuente: https://cdn-shop.adafruit.com/product-files/4458/P4458_C12876_datasheet.png
  Identificación de uso en la placa: https://www.adafruit.com/product/4458

JP4 corresponde a cinco pads de expansión con paso 2,54 mm; no se agregó un datasheet especifico para este componente.

### Conector USB-C alternativo elegido en KiCad

- `HRO_TYPE-C-31-M-12.pdf`: plano de HRO Electronics, revision A, fecha 2020-12-08, correspondiente al modelo TYPE-C-31-M-12. La pagina 2 del PDF muestra el plano y la asignacion de contactos. Los terminales de soldadura extremos agrupan A1/B12 y B1/A12; el plano no declara una conexion interna entre esos dos terminales GND.
  Fabricante: https://www.krhro.com/Product-Details/726.html
  Copia del plano del fabricante alojada por el distribuidor: https://www.hestore.hu/prod_getfile.php?id=21618

### Conector USB-C seleccionado para compra: GCT USB4105-GF-A

- `GCT_USB4105.pdf`: plano del fabricante GCT, revisión B4, 18/12/2023. J2 tiene asignados el MPN `USB4105-GF-A` y el código DigiKey para cinta cortada `2073-USB4105-GF-ACT-ND`.
  Fuente: https://gct.co/files/drawings/usb4105.pdf
  Catálogo: https://www.digikey.com/en/products/detail/gct/USB4105-GF-A/11198441
- Se conserva la huella HRO y su modelo 3D. La compatibilidad mecánica sigue pendiente de verificar: GCT recomienda ranuras de 0,60 × 1,40 mm en el par de anclajes junto a la boca, mientras que el PCB tiene 0,60 × 1,20 mm. La selección de compra no implica que el reemplazo esté validado para fabricación.
