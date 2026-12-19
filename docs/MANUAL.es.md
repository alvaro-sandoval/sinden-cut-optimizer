# Optimizador de Cortes SINDEN — Manual de usuario

**Idioma:** [English](./MANUAL.md) | **Español** | [Português](./MANUAL.pt.md) | [Français](./MANUAL.fr.md) | [Deutsch](./MANUAL.de.md) | [Italiano](./MANUAL.it.md)

_Guía completa de cada pantalla, botón, casilla, aviso y opción_

## Contenido

- [1. Espacio de trabajo y primeros pasos](#primeros-pasos) — Cómo se organizan las 3 columnas, divisores ajustables, unidades y tu primer cálculo.
- [2. Barra superior y menú principal](#barra-superior) — Cada botón de la cabecera y todas las opciones del menú de tres puntos (⋮).
- [3. Tablas de Piezas y Láminas](#tablas-entradas) — Captura rápida, casillas de activación, reordenamiento, columnas ocultas (+N) y menús por fila.
- [4. Panel de Opciones de corte](#opciones-corte) — Ancho de corte de la sierra (kerf) y los 6 interruptores del proyecto.
- [5. Avisos, colores de fila y validación](#avisos-y-colores) — Qué significa cada color, triángulo de advertencia, icono y aviso — antes y después de calcular.
- [6. Diagrama de corte y candados de láminas](#visor-y-candados) — Zoom, desplazamiento, Ver todas, rotación, paletas y cómo fijar láminas buenas con candado.
- [7. Resumen y Secuencia guiada de cortes](#resumen-y-cortes) — Significado de cada métrica de aprovechamiento, retazos y corte guiado paso a paso.
- [8. Ventana de Configuración](#configuracion) — Referencia detallada de las pestañas General, Optimización y Rendimiento.
- [9. Importar, Exportar y Etiquetas QR](#importar-exportar-etiquetas) — Carga desde Excel/CSV, reportes listos para taller (PDF, PNG, SVG, Excel) y etiquetas adhesivas calibradas.
- [10. Atajos de teclado, privacidad y actualizaciones](#atajos-y-soporte) — Todos los atajos rápidos, trabajo 100 % sin conexión, registro de diagnóstico y actualizaciones.

---

<a id="primeros-pasos"></a>
## 1. Espacio de trabajo y primeros pasos

_Cómo se organizan las 3 columnas, divisores ajustables, unidades y tu primer cálculo._

El Optimizador de Cortes SINDEN calcula planos de corte en guillotina 2D para tableros y láminas (madera, MDF, melamina, acrílico, vidrio, metal) 100 % sin conexión en tu equipo. Todos los cálculos y archivos se guardan internamente en milímetros (mm), pero puedes trabajar libremente en milímetros (mm), centímetros (cm) o pulgadas (in).

> **Espacio de trabajo en tres columnas con divisores ajustables** — Izquierda: Piezas, Láminas y Opciones de corte. Centro: Diagrama interactivo. Derecha: Resumen y Secuencia de cortes.

| Zona | Qué contiene | Cómo ajustarla |
| --- | --- | --- |
| Columna izquierda (Entradas) | Paneles plegables de Piezas, Láminas y Opciones. | Arrastra el divisor vertical entre Izquierda y Centro. Haz doble clic (o pulsa Enter con foco) para restablecer. |
| Columna central (Diagrama) | Barra de herramientas, láminas a escala, medidas, etiquetas, retazos y corte resaltado. | Siempre conserva un ancho mínimo visible para que el plano nunca desaparezca. |
| Columna derecha (Resultados) | Paneles plegables de Resumen (pestañas Total / Configuración) y Secuencia de cortes. | Arrastra el divisor vertical entre Centro y Derecha. Los anchos se recuerdan automáticamente. |

- Empieza en 3 pasos: (1) Escribe las medidas de tus tableros en Láminas, (2) Escribe las piezas que necesitas en Piezas, (3) Pulsa el botón verde Calcular en la barra superior.
- ¿Quieres probarlo enseguida? En el diagrama vacío del centro pulsa Cargar ejemplo para abrir un caso de prueba de 40 piezas.
- Las instalaciones nuevas abren en inglés por defecto y en mm. Tanto el idioma que elijas como tu unidad (mm, cm o in) se recuerdan la próxima vez que abras el programa.

> [!TIP]
> **Cómo escribir medidas en pulgadas (in):** Cuando seleccionas pulgadas en Configuración, puedes escribir decimales (24.5 o 0.125) o fracciones (24 1/2, 24-1/2, 3/8, 5/16"). Las fracciones se convierten automáticamente al salir de la celda y el Resumen muestra áreas en in² y ft².

---

<a id="barra-superior"></a>
## 2. Barra superior y menú principal

_Cada botón de la cabecera y todas las opciones del menú de tres puntos (⋮)._

> **Distribución de la barra superior** — Izquierda: Nombre del proyecto y acciones principales. Derecha: Deshacer/Rehacer, Idioma, Tema, Configuración, Manual (?) y Menú (⋮).

### Botones de la barra superior

| Botón / Control | Descripción |
| --- | --- |
| **Calcular (verde)** | Calcula el plano completo desde cero usando las piezas activas, láminas activas, opciones y configuración. Si hay láminas con candado, pide confirmación antes de quitarlos. |
| **Recalcular (N libres)** | Aparece solo cuando pusiste candado en al menos una distribución. Mantiene intactas las láminas con candado y reoptimiza únicamente las piezas restantes en las láminas libres. |
| **Guardar / Guardar como…** (`Ctrl+S / Ctrl+Mayús+S`) | Guarda el proyecto en archivo abierto .json (piezas, láminas, opciones, configuración de optimización y último cálculo). Un punto junto al nombre indica cambios sin guardar. Pulsa la flecha para Guardar como… |
| **Deshacer** (`Ctrl+Z`) | Revierte el último cambio del proyecto (hasta 100 pasos), incluyendo ediciones de celdas, reordenar filas, importaciones, vaciar tablas y Nuevo proyecto en blanco. |
| **Rehacer** (`Ctrl+Y / Ctrl+Mayús+Z`) | Vuelve a aplicar un cambio que acababas de deshacer. |
| **Idioma (EN / ES)** | Cambia al instante toda la interfaz, los textos del diagrama, las exportaciones y este manual entre los idiomas disponibles. |
| **Tema (Claro / Oscuro / Windows)** | Alterna entre tema Claro, tema Oscuro o seguir automáticamente la apariencia de Windows. |
| **Configuración (engranaje)** | Abre la ventana de Configuración (Unidades, orden de dimensiones, decimales, reglas de optimización, acomodo de piezas, refilado y núcleos). |
| **Manual de usuario (?)** (`F1`) | Abre este manual integrado sin conexión en cualquier momento. |
| **Menú principal (⋮)** | Despliega las opciones de archivo, importar/exportar, etiquetas, diagnóstico, actualizaciones y apoyo. |

| Opción del menú (⋮) | Para qué sirve |
| --- | --- |
| Nuevo proyecto en blanco | Limpia el proyecto actual para empezar uno nuevo. Pide confirmación si hay cambios sin guardar y aun así se puede deshacer con Ctrl+Z. |
| Cargar proyecto (Ctrl+O) | Abre un archivo .json guardado de SINDEN y restaura piezas, láminas, opciones, configuración de optimización y último resultado (reinicia el historial de deshacer). |
| Importar… | Abre el importador desde Excel (.xlsx), CSV/TSV o pegado directo desde Excel para Piezas o Láminas. |
| Exportar… | Abre la ventana de exportación para guardar reportes PDF, imágenes PNG, vectores SVG o libros de Excel (.xlsx). |
| Imprimir etiquetas de piezas | Abre el generador de etiquetas adhesivas con código QR (hojas PDF + página de prueba al 100 %). |
| Manual de usuario (F1) | Abre este manual integrado. |
| Reportar un problema | Exporta un archivo de texto local con las últimas acciones y errores técnicos para ayudar a diagnosticar fallos. No envía nada por internet. |
| Acerca de | Muestra la versión instalada, información de licencia y el botón Buscar actualizaciones (solo consulta internet cuando lo pulsas). |
| ♥ Apoyar el proyecto | Abre una ventana breve de agradecimiento con un botón de donación voluntaria por PayPal (se abre en tu navegador). Cada 100 aperturas del programa aparece un recordatorio cordial sin bloquear tu trabajo. |

---

<a id="tablas-entradas"></a>
## 3. Tablas de Piezas y Láminas

_Captura rápida, casillas de activación, reordenamiento, columnas ocultas (+N) y menús por fila._

Tanto Piezas como Láminas funcionan como tablas rápidas de captura. Al pulsar Enter avanzas a la siguiente celda y en la última fila se agrega una nueva fila automáticamente. La insignia en la cabecera de cada panel muestra el total de unidades activas (suma de cantidades de filas marcadas y válidas).

| Columna / Control | Dónde aparece | Función |
| --- | --- | --- |
| Casilla maestra (cabecera) | Piezas y Láminas | Activa o desactiva todas las filas de esa tabla a la vez. |
| Casilla de cada fila | Piezas y Láminas | Incluye (marcada) o excluye temporalmente (desmarcada) esa fila del cálculo sin borrarla. Las filas desactivadas no llevan color de resultado. |
| Largo / Ancho | Piezas y Láminas | Medidas en la unidad activa (mm, cm o in). Puedes invertir el orden a Ancho × Largo en Configuración. Admite punto o coma decimal, y fracciones en pulgadas. |
| Cant. (Cantidad) | Piezas y Láminas | Número entero (mínimo 1). Al pasar el mouse o enfocar aparecen flechas arriba/abajo; también funcionan las teclas ↑ y ↓. La rueda del mouse está bloqueada para evitar cambios por accidente. |
| Prior. (Prioridad) | Solo Piezas (si está activa) | Entero del 1 al 99 donde 1 es la prioridad MÁS ALTA (se ubica primero en las primeras láminas). Usa flechas arriba/abajo. |
| Etiqueta | Solo Piezas (si está activa) | Nombre libre (ej. Costado izq., Puerta A) visible en el diagrama, la secuencia de cortes, las exportaciones y las etiquetas QR. |
| Material | Piezas y Láminas (si está activa) | Nombre del material con autocompletado de los ya escritos. Cada pieza solo se coloca en láminas con exactamente el mismo material. |
| Cantos | Solo Piezas (si está activa) | Selector de los 4 bordes (Arriba, Derecha, Abajo, Izquierda). Se dibujan como marcas gruesas en el diagrama, los PDF y las etiquetas QR. |
| Veta | Solo Piezas (si está activa) | Controla si la pieza puede girarse 90°: Libre (puede girar), A lo largo (veta horizontal) o A lo ancho (veta vertical). |

### Botones de tabla y de cada fila

| Botón / Control | Descripción |
| --- | --- |
| **Agregar fila (+)** | Añade una fila vacía al final de Piezas o Láminas. |
| **Importar rápido** | Abre la ventana de Importar apuntando directamente a esa tabla (Piezas o Láminas). |
| **Vaciar tabla (tacho)** | Borra todas las filas tras mostrar una ventana de confirmación indicando cuántas filas se eliminarán. Se puede deshacer con Ctrl+Z. |
| **Arrastrar fila** | Arrastra verticalmente para reordenar las filas. También puedes usar Subir / Bajar en el menú de fila. |
| **Duplicar fila** | Crea una copia idéntica justo debajo (en el menú ⋮ de cada fila). |
| **Intercambiar Largo ↔ Ancho** | Invierte Largo y Ancho de esa fila en un clic (en el menú ⋮ de cada fila). |

> [!NOTE]
> **Columnas ocultas (indicador +N) al angostar la columna izquierda:** Cada fila se mantiene siempre en una sola línea limpia. Si reduces el ancho de la columna izquierda con opciones activas, las columnas se ocultan en este orden: Veta → Cantos → Etiqueta → Material → Prioridad (la casilla, Largo, Ancho y Cant. nunca se ocultan). Aparece una insignia +N en la cabecera y un pequeño indicador en cada fila (resaltado si algún campo oculto tiene valor). Haz clic en el indicador o en el menú ⋮ de la fila para editar esos campos sin ensanchar el panel.

---

<a id="opciones-corte"></a>
## 4. Panel de Opciones de corte

_Ancho de corte de la sierra (kerf) y los 6 interruptores del proyecto._

El panel Opciones, al pie de la columna izquierda, agrupa las reglas de corte que se guardan dentro de cada archivo de proyecto.

> **Cantos (4 lados) y Dirección de veta** — Cantos marca qué bordes llevan tapacanto; Veta fija la orientación de la pieza respecto al dibujo de la lámina.

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| Ancho de corte (kerf) | 0 mm | Espesor que come la hoja de sierra en cada corte (ej. 3 mm o 1/8 in). Se guarda en mm y se adapta a tu unidad activa. |
| Ajustar en una hoja | Apagado | Limita el resultado a un máximo de 1 lámina. Las piezas que no quepan en esa única hoja se reportan como sin colocar. |
| Etiquetas de piezas | Apagado | Muestra la columna Etiqueta en Piezas para nombrar cada pieza y ver ese nombre en el diagrama, exportaciones y etiquetas QR. |
| Materiales | Apagado | Muestra la columna Material en Piezas y Láminas. Cada material se optimiza por separado y aparece en el título de cada lámina. |
| Cantos | Apagado | Muestra el selector de 4 bordes en Piezas para marcar los lados con tapacanto en el diagrama, los PDF y las etiquetas. |
| Dirección de veta | Apagado | Muestra la columna Veta en Piezas (Libre / A lo largo / A lo ancho). Las piezas con veta fija no se giran contra el sentido de la lámina. |
| Prioridad por pieza | Apagado | Muestra la columna Prior. (1 = más alta, 99 = más baja). Apagado, todas las piezas tienen igual prioridad y trabaja el motor principal más rápido (PackingSolver). Encendido con prioridades distintas, coloca primero las de prioridad 1 y rellena los huecos restantes. |

> [!WARNING]
> **Convención de prioridad (1 = primero):** El número más bajo tiene MAYOR prioridad: las piezas con prioridad 1 se ubican primero en las primeras láminas, luego las 2, 3, etc. Deja Prioridad por pieza apagada si no necesitas forzar un orden concreto, ya que así el motor principal logra el mejor aprovechamiento de tablero.

---

<a id="avisos-y-colores"></a>
## 5. Avisos, colores de fila y validación

_Qué significa cada color, triángulo de advertencia, icono y aviso — antes y después de calcular._

> **Estados visuales de las filas en la tabla Piezas** — Advertencia previa (borde punteado) frente a los colores tras calcular (verde, ámbar, rojo o sin color si está desactivada).

### Significado de iconos y colores

| Botón / Control | Descripción |
| --- | --- |
| **Advertencia previa al cálculo (borde punteado + triángulo amarillo)** | Aparece en vivo ANTES de pulsar Calcular si una pieza activa tiene un problema evidente: medida vacía o cero, no hay lámina activa de ese material, o no cabe en la zona útil de ninguna lámina (descontando refilado y respetando veta). Pasa el mouse para leer el motivo exacto. Sigue permitiendo pulsar Calcular. |
| **Fila verde (todas colocadas, ej. 4/4)** | Se colocaron todas las unidades pedidas de esa pieza en el último cálculo. |
| **Fila ámbar (colocación parcial, ej. 2/4)** | Cupieron solo algunas unidades y faltaron otras. El motivo aparece en línea y al pasar el cursor. |
| **Fila roja (ninguna colocada, ej. 0/4)** | No se pudo colocar ninguna unidad de esa pieza. Revisa el motivo en la fila o en el aviso superior del Resumen. |
| **Barra de progreso y botón Cancelar** | Aparece bajo la barra superior mientras el motor calcula. Muestra el avance (%) y los núcleos en uso. Cancelar detiene el proceso de inmediato sin perder tu último resultado válido. |

| Motivo de pieza sin colocar | Por qué ocurrió | Cómo resolverlo |
| --- | --- | --- |
| Más grande que la lámina | La pieza supera la zona útil de todas las láminas activas (tras restar el refilado y respetando la veta). | Agrega una lámina más grande, reduce el refilado en Configuración o deja la veta en Libre. |
| Sin lámina de este material | Materiales está activo y no existe ninguna lámina activa escrita con el mismo material. | Agrega una lámina activa con ese material o corrige diferencias de escritura. |
| No cabe en una hoja | Ajustar en una hoja está encendido y la única hoja se llenó. | Apaga Ajustar en una hoja en Opciones o reduce cantidades. |
| Sin láminas disponibles | Se agotaron todas las unidades de tablero ingresadas en la tabla Láminas. | Aumenta la cantidad (Cant.) de láminas disponibles. |

> [!NOTE]
> **Por qué desaparecen los colores al editar cualquier dato:** En cuanto cambias una pieza, lámina, opción o ajuste de cálculo, todos los colores verde/ámbar/rojo desaparecen al instante y el Diagrama/Resumen muestran el aviso de que las entradas cambiaron. Así nunca confundes un resultado viejo con tus datos editados. Pulsa Calcular para actualizar.

Truco: cuando en la parte superior del panel Resumen aparece el aviso «N piezas no se colocaron», haz clic sobre cualquier pieza de esa lista para desplegar Piezas (si estaba plegado), desplazarte directo a su fila y resaltarla.

---

<a id="visor-y-candados"></a>
## 6. Diagrama de corte y candados de láminas

_Zoom, desplazamiento, Ver todas, rotación, paletas y cómo fijar láminas buenas con candado._

### Barra de herramientas del diagrama

| Botón / Control | Descripción |
| --- | --- |
| **Bloquear / Desbloquear vista** | Congela el zoom y el arrastre del lienzo para no moverlo por accidente. NO fija distribuciones al calcular (para eso usa el candado de cada lámina). |
| **Restablecer vista** | Devuelve el zoom por defecto y centra la lámina en pantalla. |
| **Ver todas las láminas** | Muestra todas las distribuciones a la vez en vista general. Haz clic en cualquier tarjeta o usa las flechas para enfocar una sola. |
| **Ajustar al ancho** | Escala el diagrama para aprovechar todo el ancho disponible de la ventana central. |
| **Acercar (+) / Alejar (−)** | Cambia el aumento. También puedes usar Ctrl + rueda del mouse para hacer zoom donde apunta el cursor, o la rueda sola para desplazarte entre láminas. |
| **Tamaño de texto (+ / −)** | Agranda o achica las letras de medidas y etiquetas dentro del dibujo. |
| **Paleta de colores** | Alterna entre las paletas de color disponibles (adaptadas a modo claro y modo oscuro). |
| **Mostrar / Ocultar medidas** | Activa o esconde las medidas de piezas y cotas exteriores en rojo. |
| **Mostrar / Ocultar etiquetas** | Muestra u oculta las etiquetas de las piezas (útil cuando hay muchas piezas pequeñas). |
| **Rotar vista 90°** | Gira la lámina entre vista horizontal y vertical. Todos los textos de medidas, etiquetas y retazos permanecen siempre horizontales y legibles. |
| **Exportar rápido** | Acceso directo a la ventana de exportación (PDF, PNG, SVG, Excel). |
| **Etiquetas QR rápido** | Acceso directo al generador de etiquetas adhesivas con QR. |

> **Fijar distribuciones con candado y recalcular solo las libres** — Las láminas con candado no se tocan; Recalcular vuelve a optimizar únicamente las piezas restantes en las láminas libres.

### Candados de distribuciones (proteger láminas que ya te gustaron)

| Botón / Control | Descripción |
| --- | --- |
| **Distribución libre** | Haz clic en el candado abierto de cualquier lámina para fijar ese plano exacto. |
| **Distribución con candado** | Queda protegida. Al pulsar Recalcular (N libres) en la barra superior, esa lámina se mantiene igual y solo se reacomodan las piezas restantes. |

> [!NOTE]
> **Láminas iguales (insignia ×N) y aviso de ahorro sin candados:** Cuando Apilar láminas iguales está activo, las láminas con el mismo corte se agrupan en una sola tarjeta con la insignia ×N (ej. ×3 significa cortar ese plano 3 veces). Al usar Recalcular con candados puestos, el programa compara en segundo plano contra un cálculo libre: si quitando los candados se ahorrarían láminas o bastante material, te muestra un aviso arriba para que decidas si mantenerlos o pulsar Calcular desde cero.

---

<a id="resumen-y-cortes"></a>
## 7. Resumen y Secuencia guiada de cortes

_Significado de cada métrica de aprovechamiento, retazos y corte guiado paso a paso._

La columna derecha contiene dos paneles plegables: Resumen (con las pestañas Total y Configuración) y Secuencia de cortes.

| Métrica del Resumen | Qué indica |
| --- | --- |
| Barra e insignia de aprovechamiento (%) | Porcentaje del área total de láminas aprovechado en piezas útiles frente a retazos/desperdicio. |
| Láminas usadas | Total de tableros físicos necesarios (contando las repeticiones ×N). |
| Área de piezas | Superficie total de piezas colocadas en mm², cm² o in². Pasa el mouse para ver la equivalencia en m² (o ft² cuando trabajas en pulgadas). |
| Área de retazos / desperdicio | Superficie no ocupada por piezas, desglosada debajo en Retazos aprovechables (mayores al mínimo configurado), Desperdicio angosto y Sierra y refilado. |
| Cortes totales y Longitud de corte | Cantidad de cortes en guillotina y distancia lineal total que recorre la sierra. |
| Piezas cortadas | Piezas colocadas sobre el total solicitado (ej. 40 / 40). |
| Retazos generados | Cantidad total de rectángulos sobrantes en todas las láminas. |

> **Modo guiado de cortes paso a paso** — Al elegir cualquier corte —o pulsar Iniciar— se resalta la línea discontinua #N directamente sobre el diagrama.

- Cada fila de Secuencia de cortes muestra: # (número de paso), Pieza (medida que se está cortando), Corte (eje y posición exacta desde el borde) y Resultado (pieza o retazo obtenido).
- Haz clic en cualquier fila para resaltar ese corte exacto en el diagrama central con su insignia #N.
- Pulsa Iniciar para activar el modo guiado paso a paso: aparece una tarjeta con el corte actual y botones Anterior, Siguiente y Detener, avanzando automáticamente a la siguiente lámina al terminar la actual.
- La pestaña Configuración dentro de Resumen muestra un resumen rápido de la unidad, kerf, acomodo y reglas aplicadas al cálculo.

---

<a id="configuracion"></a>
## 8. Ventana de Configuración

_Referencia detallada de las pestañas General, Optimización y Rendimiento._

| Pestaña | Ajuste | Opciones y efecto |
| --- | --- | --- |
| General | Unidad de visualización y entrada | Milímetros (mm), Centímetros (cm) o Pulgadas (in). Internamente todo se guarda exacto en mm. La unidad elegida se recuerda al volver a abrir el programa. En pulgadas admite decimales y fracciones (24 1/2, 3/8). |
| General | Orden de dimensiones | Largo × Ancho o Ancho × Largo. Actualiza las columnas de las tablas, textos del diagrama y exportaciones. |
| General | Decimales visibles | 0, 1, 2 o 3 decimales para mostrar medidas y áreas calculadas (los campos editables conservan hasta 4 decimales para no recortar lo que escribes). |
| General | Idioma | Cambia al instante el idioma del programa y del manual (inglés por defecto en instalaciones nuevas; preparado para sumar más idiomas). |
| General | Apariencia (Tema) | Claro, Oscuro o Seguir el tema de Windows. |
| Optimización | Apilar láminas iguales | Automático (agrupa planos idénticos con ×N), Sí o No (muestra cada lámina por separado). |
| Optimización | Prioridad de optimización | Menos desperdicio (busca menos láminas y retazos grandes aprovechables) o Menos cortes (busca árboles de corte más simples con menos pasadas de sierra). |
| Optimización | Acomodo de piezas | Automático (deja el retazo más grande posible, en el lado que sea), Arrinconar contra el lado largo (deja una franja larga sobrante en el lado largo opuesto) o Arrinconar contra el lado corto (deja un gran bloque rectangular en el lado corto opuesto). |
| Optimización | Dimensión mínima de retazo | Lado más corto que debe tener un sobrante para contarse como retazo aprovechable y no como desperdicio angosto. |
| Optimización | Refilado por lado (Arriba / Abajo / Izq. / Der.) | Margen que se recorta de los bordes del tablero en bruto antes de cortar piezas (útil si el tablero viene golpeado en las orillas). Se descuenta de la zona útil. |
| Rendimiento | Núcleos de procesador | Cantidad de hilos paralelos para calcular (por defecto la mitad de los núcleos disponibles). Usar varios núcleos prueba distintos órdenes de piezas a la vez en trabajos grandes. |

> **Modos de Acomodo de piezas (lados físicos de la lámina)** — Lado largo y Lado corto siempre se refieren a los bordes físicos del tablero, aunque gires la vista en pantalla.

> [!TIP]
> **El Acomodo de piezas nunca gasta láminas de más:** En los tres modos (Automático, lado largo y lado corto) el programa calcula primero la cantidad de láminas y luego reacomoda solo la lámina con más sobrante de cada material (y sus copias iguales ×N), así que cambiar de modo no cambia la cantidad de tableros. En Automático se queda con el retazo más grande; con la prioridad Menos cortes, primero mandan los cortes.

Usa el botón Restablecer valores por defecto (abajo a la izquierda de Configuración) para volver todos los ajustes a su estado inicial.

---

<a id="importar-exportar-etiquetas"></a>
## 9. Importar, Exportar y Etiquetas QR

_Carga desde Excel/CSV, reportes listos para taller (PDF, PNG, SVG, Excel) y etiquetas adhesivas calibradas._

### Formatos compatibles

| Botón / Control | Descripción |
| --- | --- |
| **Importar (Excel .xlsx, CSV/TSV o Pegar)** | Elige el destino (Piezas o Láminas) y la unidad de origen (mm, cm o in). Arrastra un archivo o pega celdas directo desde Excel. Las columnas se detectan solas y se pueden ajustar en la vista previa. |
| **Exportar reporte PDF** | PDF vectorial listo para imprimir: encabezado editable, logotipo opcional (PNG/JPG), página de Resumen opcional, 1 / 2 / 4 / 6 láminas por hoja, orientación (Auto / Horizontal / Vertical), dibujo arriba o centrado, tamaño de letra, tabla de cortes, fecha y numeración. |
| **Exportar imagen PNG** | Imagen nítida sobre fondo blanco de la lámina activa o de todas las láminas en resolución Normal (1600 px) o Alta (2400 px). |
| **Exportar vector SVG** | Diagrama vectorial escalable de la lámina activa o de todas, ideal para CAD, editores vectoriales o impresiones grandes sin pérdida. |
| **Exportar Excel (.xlsx)** | Libro con formato y hasta 3 hojas elegibles: Resumen general, Piezas y láminas, y Secuencia numerada de cortes con retazos. |
| **Imprimir etiquetas de piezas (PDF con QR)** | Genera una etiqueta por cada pieza cortada con código QR vectorial, medidas, número de lámina, material, esquema de cantos y orden de trabajo opcional. |
| **Página de prueba al 100 % (calibración)** | Disponible incluso antes de calcular. Imprime la rejilla de etiquetas con cruces de esquina y reglas físicas exactas de 100 mm × 50 mm. |

> [!NOTE]
> **Al importar sobre una tabla con datos: Unir o Reemplazar:** Si la tabla destino ya tiene filas escritas, al pulsar Importar el programa pregunta si deseas Unir (agregar al final), Reemplazar (borrar las actuales y dejar solo lo importado) o Cancelar. Las opciones adicionales detectadas (Etiquetas, Materiales, Cantos, Veta, Prioridad) se activan automáticamente y toda la importación se puede deshacer de una sola vez con Ctrl+Z.

> **Calibración de hojas adhesivas con la Página de prueba (100 %)** — Imprime a escala 100 % (Tamaño real), pon la hoja de prueba sobre tu hoja adhesiva a contraluz y corrige el desplazamiento X/Y en pasos de 0.5 mm.

- Incluye 7 formatos comerciales A4 y Carta tipo Avery (3×7, 3×8, 2×7, 2×4, 3×10, 2×5 y Carta 3×7) más un modo Personalizado completo.
- Haz clic en cualquier casilla del esquema de la primera hoja para empezar a imprimir en la etiqueta #N y reutilizar hojas ya empezadas sin desperdiciarlas.
- Ordena las etiquetas como necesites: Lámina por lámina, Por pieza, Por material o Por tamaño.
- Tu ajuste de impresora X/Y (en mm, admite valores negativos) queda guardado automáticamente en ese computador.

---

<a id="atajos-y-soporte"></a>
## 10. Atajos de teclado, privacidad y actualizaciones

_Todos los atajos rápidos, trabajo 100 % sin conexión, registro de diagnóstico y actualizaciones._

| Atajo | Acción |
| --- | --- |
| F1 | Abrir o cerrar este Manual de usuario. |
| Ctrl + S | Guardar el proyecto actual (o abrir Guardar como… si es nuevo). |
| Ctrl + Mayús + S | Guardar el proyecto como un archivo .json nuevo. |
| Ctrl + O | Cargar un archivo .json de proyecto existente. |
| Ctrl + Z | Deshacer el último cambio del proyecto (hasta 100 pasos). |
| Ctrl + Y  o  Ctrl + Mayús + Z | Rehacer un cambio deshecho. |
| Ctrl + Rueda del mouse | Acercar o alejar el diagrama centrado donde está el cursor. |
| Rueda del mouse (diagrama) | Desplazarse cómodamente entre las láminas. |
| Enter (dentro de tablas) | Pasar a la siguiente celda; en la última fila, agregar una fila nueva. |
| Flechas ↑ / ↓ (Cant. / Prior.) | Subir o bajar el número entero de 1 en 1. |
| Escape | Cerrar cualquier ventana emergente o menú abierto. |

> [!NOTE]
> **100 % sin conexión y privacidad:** Todos los cálculos de corte, importaciones, exportaciones a PDF/Excel y códigos QR se ejecutan localmente en tu computador. Nada se sube a la nube. El programa solo se conecta a internet cuando tú pulsas Buscar actualizaciones (en Acerca de) o Donar con PayPal (que abre tu navegador).

| Herramienta de soporte | Dónde está | Qué debes saber |
| --- | --- | --- |
| Exportar registro de diagnóstico | Menú (⋮) → Reportar un problema | Guarda un archivo de texto local con las últimas acciones y errores técnicos. No incluye etiquetas ni nombres de proyecto, pero sí las medidas de cálculos recientes: revísalo antes de compartirlo. |
| Buscar actualizaciones | Menú (⋮) → Acerca de | Consulta en GitHub si existe una nueva versión firmada para Windows. Guarda siempre tu proyecto antes de instalar una actualización. |
| Apoyo voluntario | Menú (⋮) → ♥ Apoyar el proyecto | El Optimizador de Cortes SINDEN es gratuito y lo seguirá siendo. Las donaciones son completamente voluntarias a través de PayPal en tu navegador. |
