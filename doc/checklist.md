Revisión de los archivos guardados: 2026-12-09.

`[x]` = cumple y se pudo verificar. `[ ]` = pendiente, sin verificar o no aplicable, según se indica en Comentarios. Los casos no aplicables y los opcionales sin implementar no se cuentan como trabajo obligatorio pendiente. Las filas de comentarios libres no se evalúan.

## Documentación y organización

| PASA | DOCUMENTACIÓN Y ORGANIZACIÓN | Comentarios | ¿Se pide en la asignatura? |
|------|------------------------------|-------------|-----------------------------|
| [x] | ¿Puso en el directorio `/doc/propuesta` las imágenes y PDFs del circuito original? Use la información que proporcionó en el formulario. | Fotos de ambas caras y esquema de referencia presentes en doc/propuesta. El README de la propuesta sigue pendiente. | SI |
| [ ] | ¿En el directorio `/info` colocó las hojas de datos de los chips más importantes del circuito? En particular, las hojas de datos donde figuren los footprints. Como es un ejercicio, no coloque manuales extensos o archivos muy grandes. | MCP73831 y planos de USB HRO y conector original presentes. Falta incorporar la hoja del JST S2B-PH-SM4-TB usado en el diseño. | SI |
| [x] | ¿Organizó adecuadamente los directorios? Por ejemplo, ¿en el directorio del diseño KiCad solo puso los archivos KiCad o mezcló hojas de datos y otros archivos? | Documentación en doc, hojas de datos en info y diseño, bibliotecas y modelos 3D en pcb y sus subcarpetas. | SI |

## Esquemático

| PASA | ESQUEMÁTICO | Comentarios | ¿Se pide en la asignatura? |
|------|-------------|-------------|-----------------------------|
| [x] | ¿El rótulo tiene el título del diseño? | Título: Replica USB-C MicroLipoCharger. | SI |
| [x] | ¿El título da una idea de qué trata el circuito? | El título identifica el cargador USB-C MicroLipo. | SI |
| [x] | Si se trata de la modalidad "Réplica", ¿dice réplica en el título? | El título incluye Replica. | SI |
| [x] | ¿El rótulo tiene el nombre del autor? | Autor: Joaquin Restovich. | SI |
| [x] | ¿El rótulo tiene información de la licencia? ¿La licencia es de uso libre como OHL, BSD, GPL o CC BY 4.0? | El rótulo declara CC BY-SA 3.0. La documentación y el archivo de licencia de la raíz siguen pendientes. | SI |
| [ ] | ¿Las referencias son consecutivas y sin saltos? Por ejemplo, R1, R2, R5, R6 (faltan R3 y R4). | Hay un salto entre J1 y J3; revisar también la referencia aislada CN2 antes de la anotación final. | SI |
| [ ] | ¿Están todos los campos de valor de los componentes completados correctamente? | Los campos están presentes; confirmar los valores definitivos y las denominaciones genéricas CN5, JSTPH y SJ1. | SI |
| [ ] | ¿Los campos de referencia y valor se ven claramente y no se superponen con otras cosas? | Pendiente inspección visual final de referencias y valores del esquemático. | SI |
| [ ] | ¿Los componentes importantes, como semiconductores y conectores fuera de lo común, tienen código de catálogo? | U1 tiene MCP73831T-2ACI/OT. Completar los códigos de catálogo de J3 y CN2 en sus campos. | SI |
| [ ] | ¿Tiene bloques funcionales delimitados claramente? | Solo están delimitados los grupos mecánicos de agujeros y fiduciales; faltan bloques eléctricos funcionales. | SI |
| [ ] | ¿Hay un texto con el nombre o descripción de cada bloque? | Solo figuran Fiducials y Holes; faltan nombres de bloques de entrada, carga, programación e indicadores. | SI |
| [ ] | ¿Tiene las notas aclaratorias necesarias? | Revisar la nota 1.0K = 1000mA: 1 kΩ está fuera del rango de RPROG indicado en la hoja del MCP73831. Revisar también la corriente con JP1 cerrado. | SI |
| [ ] | ¿El ERC da cero errores? Si da errores, ¿no hay forma de eliminarlos? | No se encontró un informe ERC vigente. Ejecutar y registrar el ERC del esquemático final. | SI |
| [x] | ¿Colocó símbolos para los agujeros y los fiduciales? | Están H1-H4 y FID1-FID3, con huellas asignadas. | SI |
| [x] | ¿Las conexiones más importantes del circuito están dibujadas o hizo abuso de etiquetas? | Las conexiones del cargador se dibujan con cables; las etiquetas se usan principalmente para VBAT y el conector de expansión. | SI |
| [x] | ¿Usó adecuadamente las referencias de tensión para evitar líneas innecesarias? | Se utilizan símbolos +5V y GND para identificar las alimentaciones. | SI |
| [x] | ¿Usó adecuadamente las referencias de alimentación o colocó unas pocas y desde ahí salen conexiones a todo el esquemático? | Los símbolos de alimentación están distribuidos en las distintas ramas del circuito. | SI |
| [x] | ¿Usó etiquetas locales para conectar dentro de la hoja o usó etiquetas globales innecesariamente? | Hay etiquetas locales; no se encontraron etiquetas globales ni jerárquicas. | SI |
| [x] | ¿Hay señales o nodos que merezcan ser identificados con una etiqueta? Por ejemplo, líneas de clock, reset o líneas principales de comunicación entre bloques. | Se identifican VBAT, D+, D− y GND. | SI |
| [x] | Si es de múltiples hojas, ¿separó en forma inteligente? ¿Hay más de dos niveles? En caso de ser una sola hoja, ¿entra adecuadamente o se nota la falta de espacio? | El diseño está contenido en una única hoja A4, sin jerarquía. | SI |
| [ ] | ¿Tiene uniones (junctions) en lugares donde no son necesarias? ¿Hizo un esfuerzo por evitar superponer puntos de conexión con uniones? | Pendiente revisión visual de las diez junctions y de los cruces de cables. | SI |
| [x] | ¿Intentó seguir un flujo de izquierda a derecha siempre que fuera posible? | Entrada USB a la izquierda, cargador en el centro y conector de batería a la derecha. | SI |
| [x] | ¿Intentó dibujar las ramas de arriba hacia abajo según las tensiones de alimentación positivas y negativas? | En U1 y las ramas de capacitores se dispone la alimentación arriba y el retorno GND abajo. | SI |
| [ ] | Si es un esquemático jerárquico, las alimentaciones no deben pasarse por etiquetas jerárquicas. | No aplica: no hay hojas jerárquicas. | SI |
| [x] | ¿Los circuitos integrados tienen su disposición de pines ordenada para facilitar el diagrama o están según el pinout físico? | El símbolo de U1 agrupa los pines por función: VDD arriba, VSS abajo y señales a los lados. | SI |
| [ ] | ¿Hay algún circuito integrado o componente que, si se dibujara como multiparte, tendría un gran impacto positivo en la prolijidad u organización? | No aplica: U1 es un integrado de cinco pines; no se identificó una ventaja relevante en dividirlo en múltiples partes. | SI |

## PCB - Documentación

| PASA | PCB - DOCUMENTACIÓN | Comentarios | ¿Se pide en la asignatura? |
|------|----------------------|-------------|-----------------------------|
| [x] | ¿El rótulo del PCB tiene información similar al esquemático? | Coinciden título, autor, revisión y licencia. Corregir el texto del PCB Limor Frie. por Limor Fried. | SI |
| [ ] | ¿Tiene notas adicionales con la terminación superficial elegida? | ENIG está configurado, pero falta una nota en el plano del PCB. | SI |
| [ ] | ¿Tiene notas adicionales con las grillas utilizadas, o las principales que utilizó? | Falta documentar las grillas de posicionamiento, borde y ruteo. | SI |
| [ ] | Si es un multicapa, ¿colocó notas con la información del stackup? | No aplica al requisito de multicapa con capas internas: la placa tiene dos capas de cobre, F.Cu y B.Cu. Conviene documentar igualmente el apilado. | SI |
| [ ] | ¿Colocó en las notas qué fabricante consideró? | Esto se pide para que el docente conozca qué fabricante usó como referencia al momento de analizar los límites del diseño. Falta indicar el fabricante y servicio de referencia en el plano; en la revisión se consideraron capacidades de JLCPCB. | SI |
| [x] | ¿Dibujó las cotas de las dimensiones principales del PCB (alto y ancho)? | Dos cotas en Dwgs.User, coincidentes con el contorno: 32 × 22 mm. | SI |

## PCB - Borde

| PASA | PCB - BORDE | Comentarios | ¿Se pide en la asignatura? |
|------|-------------|-------------|-----------------------------|
| [x] | ¿El borde del PCB lo dibujó usando la capa adecuada para tal fin? | Contorno rectangular cerrado en Edge.Cuts. | SI |
| [ ] | ¿El borde del PCB coincide con la grilla más grande que dice haber utilizado? Por ejemplo, 1 mm o 0,5 mm. | Esquinas en (92.725; 119.225) y (124.725; 141.225) mm. No hay origen de grilla desplazado guardado; documentar el origen/grilla o ajustar su coincidencia. | SI |
| [x] | ¿El tamaño del PCB tiene dimensiones coherentes? | Por ejemplo, números redondos (salvo requisito especial) y espacios grandes sin aprovechar. Dimensiones enteras de 32 × 22 mm, con conectores y agujeros distribuidos en el perímetro. | SI |
| [ ] | ¿Dibujó el margen de seguridad al borde del PCB? Se sugiere por lo menos 0,5 mm. | La regla cobre-borde es de 0.5 mm, pero falta dibujar la guía interior de seguridad. | SI |
| [ ] | ¿Dibujó un margen de seguridad para que los componentes y las estructuras de cobre no estén demasiado cerca del borde? | Falta una guía de seguridad dibujada para componentes y cobre; la regla DRC no sustituye ese dibujo. | SI |
| — | Comentarios libres del alumno: |  |  |

## PCB - Distribución

| PASA | PCB - DISTRIBUCIÓN | Comentarios | ¿Se pide en la asignatura? |
|------|--------------------|-------------|-----------------------------|
| [x] | ¿La distribución de los componentes en el PCB es pareja? | Conectores en los extremos, U1 y capacitores en el centro, pasivos agrupados por función y agujeros periféricos. | SI |
| [x] | ¿Los componentes están alineados prolijamente entre sí, siempre que se puede? | Los pares LED1/R1 y LED2/R2 están alineados; los pasivos usan orientaciones ortogonales. |  |
| — | Comentarios libres del alumno: |  |  |

## PCB - Rellenos de cobre

| PASA | PCB - RELLENOS DE COBRE | Comentarios | ¿Se pide en la asignatura? |
|------|------------------------|-------------|-----------------------------|
| [ ] | ¿Analizó el balance de cobre? | No se encontró un análisis documentado del balance de cobre entre caras. | SI |
| [ ] | ¿Utilizó rellenos de cobre, en especial para las tierras involucradas? | El PCB guardado tiene cero zonas de cobre; faltan los rellenos de GND. | SI |
| [ ] | ¿Aplicó alivios térmicos? | No hay zonas de cobre con alivios térmicos configurados y verificados. | SI |
| [ ] | ¿Los límites de las zonas de rellenos se superponen entre sí y con el borde o aplicó las sugerencias vistas en clase (siempre que la situación lo permita)? | Pendiente definir las zonas y revisar sus límites según el criterio visto en clase. | SI |
| — | Comentarios libres del alumno: |  |  |

## PCB - Pistas

| PASA | PCB - PISTAS | Comentarios | ¿Se pide en la asignatura? |
|------|--------------|-------------|-----------------------------|
| [x] | ¿Configuró los anchos de pistas que usará en el diseño? | Anchos predefinidos de 0.20, 0.25, 0.50 y 0.75 mm. Las pistas actuales son de 0.25 mm. |  |
| [x] | ¿Las pistas que ingresan a los pads tienen el ancho necesario para no deformarlos? | Las pistas son de 0.25 mm, menores que los 0.30 mm de ancho de los pads más estrechos del USB. | SI |
| [ ] | ¿Utilizó un ancho de pista acorde al tamaño de los pads, a las corrientes involucradas y que supere los límites de fabricación? | La geometría pasa DRC, pero falta justificar el ancho de 0.25 mm para las corrientes de alimentación y batería y el servicio de fabricación. | SI |
| [x] | ¿Utilizó pistas a 45° siempre que pudo, en vez de pistas a 90° o a cualquier ángulo? | Los 111 segmentos guardados son horizontales, verticales o diagonales a 45°; no se detectaron otros ángulos. | SI |
| [ ] | ¿El ruteo está prolijo? Por ejemplo, los trazos no tienen quiebres innecesarios, desprolijidades de trazos, segmentos sueltos, pistas descentradas, etc. | Revisar y simplificar los pequeños quiebres: hay segmentos de aproximadamente 0.007 a 0.10 mm. El DRC no sustituye esta revisión. | SI |
| [ ] | Para las pistas que llevan corrientes importantes, ¿realizó el cálculo del ancho necesario? | No se encontró un cálculo documentado del ancho para la corriente máxima, incluyendo el estado de JP1. |  |
| [ ] | Si tiene impedancia controlada, ¿aplicó el ancho necesario y documentó adecuadamente en PCB y en esquemático? | No hay impedancia controlada definida ni cálculo documentado. Evaluar los requisitos de D+/D− antes de justificar su aplicabilidad. |  |
| — | Comentarios libres del alumno: |  |  |

## PCB - Vías

| PASA | PCB - VÍAS | Comentarios | ¿Se pide en la asignatura? |
|------|------------|-------------|-----------------------------|
| [x] | ¿Configuró las vías que utilizará en el diseño? | Tres vías pasantes F.Cu-B.Cu de 0.60 mm de diámetro y 0.30 mm de taladro, con redes asignadas. | SI |
| [ ] | ¿Las vías tienen un tamaño adecuado? ¿Analizó los límites de fabricación y las recomendaciones de IPC? | Las vías de 0.60/0.30 mm tienen anillo nominal de 0.15 mm. Falta documentar su comparación con los límites del fabricante y las recomendaciones IPC. | SI |
| — | Comentarios libres del alumno: |  |  |

## PCB - Clearance y DRC

| PASA | PCB - CLEARANCE Y DRC | Comentarios | ¿Se pide en la asignatura? |
|------|-----------------------|-------------|-----------------------------|
| [ ] | ¿Utilizó el mayor clearance posible que le permite el tipo de diseño? ¿Intentó subirlo? | Muchas veces implica colocar márgenes ajustados (menores) para determinados componentes, pero dejando al resto del PCB con márgenes más amplios. Default usa 0.20 mm; no hay evidencia de una revisión para ampliar separaciones donde exista espacio. | SI |
| [ ] | ¿Configuró adecuadamente las reglas de diseño? | Las reglas están cargadas y el DRC pasa. Falta contrastar y documentar todos los mínimos, incluida la serigrafía, con el servicio de fabricación elegido. | SI |
| [x] | ¿Dejó al diseño con cero errores de DRC? | pcb/DRC.rpt, 2026-12-09 20:30:54: cero infracciones, cero conexiones pendientes y cero errores de huellas; sin exclusiones DRC guardadas. | SI |
| — | Comentarios libres del alumno: |  |  |

## PCB - Serigrafía

| PASA | PCB - SERIGRAFÍA | Comentarios | ¿Se pide en la asignatura? |
|------|------------------|-------------|-----------------------------|
| [x] | ¿Todas las referencias se leen correctamente y están prolijas? | Referencias eléctricas visibles en F.SilkS, de 1 mm, reubicadas; el último DRC no informa infracciones de serigrafía. | SI |
| [x] | ¿Ocultó las referencias de fiduciales y agujeros? | Normalmente no son necesarias. H1-H4 y FID1-FID3 tienen el campo Reference oculto; U1 y las demás referencias eléctricas permanecen visibles. | SI |
| [ ] | Para optimizar costos, muchas veces solo se aplica serigrafía de un solo lado, cuando realmente no es necesario aplicarla de ambos lados, o se puede pasar todo a una cara. ¿Analizó este tema? | Se usa F.SilkS para referencias/pines y B.SilkS para identificación. Falta registrar el criterio de costo y fabricación para ambas caras. | SI |
| [x] | ¿Agregó el nombre del circuito? | Texto MicroLipo USB-C en B.SilkS. | SI |
| [x] | ¿Agregó una fecha o un número de versión? | Texto Rev 0.1 en B.SilkS. | SI |
| [x] | ¿Agregó su nombre y/o apellido? | Texto J. Restovich en B.SilkS. | Opcional |
| [ ] | ¿Agregó la leyenda "Diseñado en PAIS" o "Industria PAIS"? | Opcional: no se agregó una leyenda de país. | Opcional |
| — | Comentarios libres del alumno: |  |  |

## PCB - Verificación

| PASA | PCB - VERIFICACIÓN | Comentarios | ¿Se pide en la asignatura? |
|------|--------------------|-------------|-----------------------------|
| [x] | ¿Tiene pines para testing? | J1 expone +5V, D−, D+, GND y VBAT como puntos accesibles de medición; no hay test points dedicados. | NO |
| [x] | ¿Tiene leds para las tensiones o señales importantes? | LED1 y LED2 están conectados al circuito de indicación del estado de carga. | NO |
| [ ] | ¿Los tamaños de agujeros para los pines tienen la holgura necesaria para que el pin no entre a presión? | Los pads pasantes de J1 tienen taladro de 1 mm; falta contrastar la holgura con los pines reales y sus tolerancias. | NO |
| [ ] | ¿Tiene el verificador de capas? | No aplica: placa de dos capas de cobre, sin capas internas que verificar. | Solo si es multicapa |
| [ ] | ¿Tiene cupón de prueba? ¿Hace falta? | Opcional: no hay cupón de prueba; no se documentó una necesidad de incorporarlo. | NO |
