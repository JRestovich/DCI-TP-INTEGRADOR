Revisión de los archivos guardados: 2026-12-10.

**Nota sobre el código de evaluación:**

- ✅ **PASA:** el punto está cumplido.
- ⬜ **NO APLICA:** el requisito no corresponde a este diseño o es un punto opcional sin implementar; el motivo se indica en Comentarios.
- ❌ **NO PASA:** el punto falta, no cumple el requisito o está pendiente de verificación.

Los puntos opcionales sin implementar llevan ⬜ y no se cuentan como trabajo obligatorio pendiente. Los opcionales implementados y cumplidos llevan ✅. Las filas de comentarios libres no se evalúan.

## Documentación y organización

| PASA | DOCUMENTACIÓN Y ORGANIZACIÓN | Comentarios | ¿Se pide en la asignatura? |
|------|------------------------------|-------------|-----------------------------|
| ✅ | ¿Puso en el directorio `/doc/propuesta` las imágenes y PDFs del circuito original? Use la información que proporcionó en el formulario. | Fotos y esquema presentes. Falta completar el README de la propuesta. | SI |
| ✅ | ¿En el directorio `/info` colocó las hojas de datos de los chips más importantes del circuito? En particular, las hojas de datos donde figuren los footprints. Como es un ejercicio, no coloque manuales extensos o archivos muy grandes. | Hojas de datos de MCP73831, HRO TYPE-C-31-M-12 y JST PH presentes, con planos de huellas. | SI |
| ✅ | ¿Organizó adecuadamente los directorios? Por ejemplo, ¿en el directorio del diseño KiCad solo puso los archivos KiCad o mezcló hojas de datos y otros archivos? | Documentación en doc, hojas de datos en info y diseño en pcb. | SI |

## Esquemático

| PASA | ESQUEMÁTICO | Comentarios | ¿Se pide en la asignatura? |
|------|-------------|-------------|-----------------------------|
| ✅ | ¿El rótulo tiene el título del diseño? | Título: Replica USB-C MicroLipoCharger. | SI |
| ✅ | ¿El título da una idea de qué trata el circuito? | El título identifica el cargador USB-C MicroLipo. | SI |
| ✅ | Si se trata de la modalidad "Réplica", ¿dice réplica en el título? | El título incluye Replica. | SI |
| ✅ | ¿El rótulo tiene el nombre del autor? | Autor: Joaquin Restovich. | SI |
| ✅ | ¿El rótulo tiene información de la licencia? ¿La licencia es de uso libre como OHL, BSD, GPL o CC BY 4.0? | CC BY-SA 3.0. Falta completar la documentación y el archivo de licencia en la raíz. | SI |
| ✅ | ¿Las referencias son consecutivas y sin saltos? Por ejemplo, R1, R2, R5, R6 (faltan R3 y R4). | Sin duplicados ni saltos. FID1–FID3 están en el esquemático y faltan en el PCB. | SI |
| ✅ | ¿Están todos los campos de valor de los componentes completados correctamente? | Valores contrastados con el original; fabricante y código completo en campos separados. | SI |
| ✅ | ¿Los campos de referencia y valor se ven claramente y no se superponen con otras cosas? | Revisión visual realizada. | SI |
| ✅ | ¿Los componentes importantes, como semiconductores y conectores fuera de lo común, tienen código de catálogo? | U1, J2 y CN1 tienen campos ocultos Manufacturer y MPN. | SI |
| ✅ | ¿Tiene bloques funcionales delimitados claramente? | Circuito simple; no requiere subdivisiones adicionales. Agujeros y fiduciales delimitados. | SI |
| ✅ | ¿Hay un texto con el nombre o descripción de cada bloque? | Grupos identificados como Fiducials y Holes; no se requieren más bloques. | SI |
| ✅ | ¿Tiene las notas aclaratorias necesarias? | Se conservan las notas del esquemático original de Adafruit. | SI |
| ✅ | ¿El ERC da cero errores? Si da errores, ¿no hay forma de eliminarlos? | Sin errores. Informe ERC no guardado. | SI |
| ✅ | ¿Colocó símbolos para los agujeros y los fiduciales? | Están H1-H4 y FID1-FID3, con huellas asignadas. | SI |
| ✅ | ¿Las conexiones más importantes del circuito están dibujadas o hizo abuso de etiquetas? | Conexiones principales cableadas; etiquetas para VBAT y expansión. | SI |
| ✅ | ¿Usó adecuadamente las referencias de tensión para evitar líneas innecesarias? | Símbolos +5V y GND. | SI |
| ✅ | ¿Usó adecuadamente las referencias de alimentación o colocó unas pocas y desde ahí salen conexiones a todo el esquemático? | Símbolos de alimentación distribuidos entre las ramas. | SI |
| ✅ | ¿Usó etiquetas locales para conectar dentro de la hoja o usó etiquetas globales innecesariamente? | Etiquetas locales; sin etiquetas globales ni jerárquicas. | SI |
| ✅ | ¿Hay señales o nodos que merezcan ser identificados con una etiqueta? Por ejemplo, líneas de clock, reset o líneas principales de comunicación entre bloques. | VBAT, D+, D− y GND identificados. | SI |
| ✅ | Si es de múltiples hojas, ¿separó en forma inteligente? ¿Hay más de dos niveles? En caso de ser una sola hoja, ¿entra adecuadamente o se nota la falta de espacio? | El diseño está contenido en una única hoja A4, sin jerarquía. | SI |
| ❌ | ¿Tiene uniones (junctions) en lugares donde no son necesarias? ¿Hizo un esfuerzo por evitar superponer puntos de conexión con uniones? | Pendiente revisar las diez uniones y los cruces de cables. | SI |
| ✅ | ¿Intentó seguir un flujo de izquierda a derecha siempre que fuera posible? | Entrada USB a la izquierda, cargador en el centro y conector de batería a la derecha. | SI |
| ✅ | ¿Intentó dibujar las ramas de arriba hacia abajo según las tensiones de alimentación positivas y negativas? | Alimentación arriba y GND abajo en U1 y capacitores. | SI |
| ⬜ | Si es un esquemático jerárquico, las alimentaciones no deben pasarse por etiquetas jerárquicas. | No aplica: no hay hojas jerárquicas. | SI |
| ✅ | ¿Los circuitos integrados tienen su disposición de pines ordenada para facilitar el diagrama o están según el pinout físico? | Pines de U1 agrupados por función. | SI |
| ⬜ | ¿Hay algún circuito integrado o componente que, si se dibujara como multiparte, tendría un gran impacto positivo en la prolijidad u organización? | No aplica: U1 tiene cinco pines; dividirlo no aporta claridad. | SI |

## PCB - Documentación

| PASA | PCB - DOCUMENTACIÓN | Comentarios | ¿Se pide en la asignatura? |
|------|----------------------|-------------|-----------------------------|
| ✅ | ¿El rótulo del PCB tiene información similar al esquemático? | Coinciden título, autor, revisión y licencia. Corregir «Limor Frie.» por «Limor Fried». | SI |
| ✅ | ¿Tiene notas adicionales con la terminación superficial elegida? | ENIG configurado y anotado en Dwgs.User. | SI |
| ✅ | ¿Tiene notas adicionales con las grillas utilizadas, o las principales que utilizó? | Contorno: 1 mm, con origen en la esquina superior izquierda documentado. Grillas rápidas anotadas; falta unidad en «0.1». | SI |
| ⬜ | Si es un multicapa, ¿colocó notas con la información del stackup? | No aplica: dos capas de cobre, sin capas internas. | SI |
| ✅ | ¿Colocó en las notas qué fabricante consideró? | JLCPCB, dos capas, FR-4 y ENIG anotados. | SI |
| ✅ | ¿Dibujó las cotas de las dimensiones principales del PCB (alto y ancho)? | Cotas de 33 × 22 mm en Dwgs.User. | SI |

## PCB - Borde

| PASA | PCB - BORDE | Comentarios | ¿Se pide en la asignatura? |
|------|-------------|-------------|-----------------------------|
| ✅ | ¿El borde del PCB lo dibujó usando la capa adecuada para tal fin? | Contorno rectangular cerrado en Edge.Cuts. | SI |
| ✅ | ¿El borde del PCB coincide con la grilla más grande que dice haber utilizado? Por ejemplo, 1 mm o 0,5 mm. | Grilla de 1 mm con origen (92,9625; 119,93) mm en la esquina superior izquierda, guardado y documentado. | SI |
| ✅ | ¿El tamaño del PCB tiene dimensiones coherentes? | 33 × 22 mm, con distribución acorde al tamaño. | SI |
| ❌ | ¿Dibujó el margen de seguridad al borde del PCB? Se sugiere por lo menos 0,5 mm. | Guía dibujada; ajustar el margen inferior de 0,43 mm y el derecho de 0,4625 mm a 0,5 mm. | SI |
| ❌ | ¿Dibujó un margen de seguridad para que los componentes y las estructuras de cobre no estén demasiado cerca del borde? | Guía dibujada; ajustar márgenes y revisar componentes y cobre. | SI |
| — | Comentarios libres del alumno: |  |  |

## PCB - Distribución

| PASA | PCB - DISTRIBUCIÓN | Comentarios | ¿Se pide en la asignatura? |
|------|--------------------|-------------|-----------------------------|
| ✅ | ¿La distribución de los componentes en el PCB es pareja? | Conectores y agujeros periféricos; cargador y pasivos agrupados por función. | SI |
| ✅ | ¿Los componentes están alineados prolijamente entre sí, siempre que se puede? | Pares LED/resistencia alineados; pasivos con orientaciones ortogonales. |  |
| — | Comentarios libres del alumno: |  |  |

## PCB - Rellenos de cobre

| PASA | PCB - RELLENOS DE COBRE | Comentarios | ¿Se pide en la asignatura? |
|------|------------------------|-------------|-----------------------------|
| ✅ | ¿Analizó el balance de cobre? | Comparación visual entre caras, con rellenos GND en ambas. | SI |
| ✅ | ¿Utilizó rellenos de cobre, en especial para las tierras involucradas? | Una zona GND por cara, rellenada y conectada a tierra. | SI |
| ✅ | ¿Aplicó alivios térmicos? | Alivios de 0,5 mm en las zonas. U1.2 excluido de conexión a zona, con GND por pista. DRC sin errores. | SI |
| ✅ | ¿Los límites de las zonas de rellenos se superponen entre sí y con el borde o aplicó las sugerencias vistas en clase (siempre que la situación lo permita)? | Contornos rectangulares simples, a 1 mm del borde en ambas caras. | SI |
| — | Comentarios libres del alumno: |  |  |

## PCB - Pistas

| PASA | PCB - PISTAS | Comentarios | ¿Se pide en la asignatura? |
|------|--------------|-------------|-----------------------------|
| ✅ | ¿Configuró los anchos de pistas que usará en el diseño? | Predefinidos: 0,20 / 0,25 / 0,50 / 0,75 mm. Utilizados: 0,25 y 0,50 mm. |  |
| ✅ | ¿Las pistas que ingresan a los pads tienen el ancho necesario para no deformarlos? | Señales USB de 0,25 mm en pads de 0,30 mm; alimentación de 0,50 mm en pads de 0,60 mm o mayores. | SI |
| ✅ | ¿Utilizó un ancho de pista acorde al tamaño de los pads, a las corrientes involucradas y que supere los límites de fabricación? | VBAT entre CN1 y J1 y alimentación de U1: 0,50 mm. GND por rellenos y pistas; señales de 0,25 mm. Superan el mínimo JLCPCB de 0,10 mm para 1 oz. | SI |
| ✅ | ¿Utilizó pistas a 45° siempre que pudo, en vez de pistas a 90° o a cualquier ángulo? | Ruteo horizontal, vertical o a 45°. | SI |
| ✅ | ¿El ruteo está prolijo? Por ejemplo, los trazos no tienen quiebres innecesarios, desprolijidades de trazos, segmentos sueltos, pistas descentradas, etc. | Revisión visual: sin quiebres ni segmentos extraños. | SI |
| ✅ | Para las pistas que llevan corrientes importantes, ¿realizó el cálculo del ancho necesario? | Calculadora KiCad, IPC-2221: 1 A, ΔT = 10 °C y cobre de 35 µm; ancho externo calculado de 0,3004 mm. Elegido: 0,50 mm. |  |
| ⬜ | Si tiene impedancia controlada, ¿aplicó el ancho necesario y documentó adecuadamente en PCB y en esquemático? | No aplica: no se utiliza impedancia controlada. |  |
| — | Comentarios libres del alumno: |  |  |

## PCB - Vías

| PASA | PCB - VÍAS | Comentarios | ¿Se pide en la asignatura? |
|------|------------|-------------|-----------------------------|
| ✅ | ¿Configuró las vías que utilizará en el diseño? | Tres vías F.Cu–B.Cu de 0,60/0,30 mm, con redes asignadas. | SI |
| ✅ | ¿Las vías tienen un tamaño adecuado? ¿Analizó los límites de fabricación y las recomendaciones de IPC? | Verificación satisfactoria con la calculadora de vías de KiCad. Diámetros 0,60/0,30 mm y anillo nominal de 0,15 mm; cumplen las capacidades de JLCPCB. | SI |
| — | Comentarios libres del alumno: |  |  |

## PCB - Clearance y DRC

| PASA | PCB - CLEARANCE Y DRC | Comentarios | ¿Se pide en la asignatura? |
|------|-----------------------|-------------|-----------------------------|
| ✅ | ¿Utilizó el mayor clearance posible que le permite el tipo de diseño? ¿Intentó subirlo? | Clearance general de 0,20 mm, condicionado por el USB-C y unificado para toda la placa. Probado y descartado 0,25 mm. | SI |
| ❌ | ¿Configuró adecuadamente las reglas de diseño? | Falta contrastar los mínimos, incluida la serigrafía, con el fabricante. | SI |
| ✅ | ¿Dejó al diseño con cero errores de DRC? | Cero infracciones, conexiones pendientes y errores de huellas; sin exclusiones DRC. | SI |
| — | Comentarios libres del alumno: |  |  |

## PCB - Serigrafía

| PASA | PCB - SERIGRAFÍA | Comentarios | ¿Se pide en la asignatura? |
|------|------------------|-------------|-----------------------------|
| ✅ | ¿Todas las referencias se leen correctamente y están prolijas? | Referencias de 1 mm en F.SilkS; sin infracciones de serigrafía en el último DRC. | SI |
| ✅ | ¿Ocultó las referencias de fiduciales y agujeros? | Referencias de H1–H4 ocultas. | SI |
| ✅ | Para optimizar costos, muchas veces solo se aplica serigrafía de un solo lado, cuando realmente no es necesario aplicarla de ambos lados, o se puede pasar todo a una cara. ¿Analizó este tema? | Serigrafía en ambas caras. En la cara superior no habia lugar suficiente para poner los datos de autor, vercion, etc. | SI |
| ✅ | ¿Agregó el nombre del circuito? | Texto MicroLipo USB-C en B.SilkS. | SI |
| ✅ | ¿Agregó una fecha o un número de versión? | Texto Rev 0.1 en B.SilkS. | SI |
| ✅ | ¿Agregó su nombre y/o apellido? | Texto J. Restovich en B.SilkS. | Opcional |
| ⬜ | ¿Agregó la leyenda "Diseñado en PAIS" o "Industria PAIS"? | No aplica: opcional sin implementar. | Opcional |
| — | Comentarios libres del alumno: |  |  |

## PCB - Verificación

| PASA | PCB - VERIFICACIÓN | Comentarios | ¿Se pide en la asignatura? |
|------|--------------------|-------------|-----------------------------|
| ✅ | ¿Tiene pines para testing? | Los pads de expansión J1 permiten medir +5V, D−, D+, GND y VBAT. | NO |
| ✅ | ¿Tiene leds para las tensiones o señales importantes? | LED1 y LED2 indican el estado de carga. | NO |
| ⬜ | ¿Los tamaños de agujeros para los pines tienen la holgura necesaria para que el pin no entre a presión? | No aplica: J1 son contactos de expansión, sin conector definido para montaje. | NO |
| ⬜ | ¿Tiene el verificador de capas? | No aplica: dos capas de cobre, sin capas internas. | Solo si es multicapa |
| ⬜ | ¿Tiene cupón de prueba? ¿Hace falta? | No aplica: no se requiere cupón de prueba. | NO |
