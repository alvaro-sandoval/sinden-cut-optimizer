<p align="center">
  <img src="assets/icon.png" alt="Optimizador de Cortes SINDEN" width="88" height="88" />
</p>

<h1 align="center">Optimizador de Cortes SINDEN</h1>

<p align="center">
  <strong>Aplicación gratuita de escritorio para Windows que optimiza el corte de piezas rectangulares sobre láminas (guillotina 2D).</strong><br />
  100% sin conexión · Sin cuentas · Sin suscripciones · 6 idiomas (EN, ES, PT, FR, DE, IT)
</p>

<p align="center">
  <a href="https://github.com/alvaro-sandoval/sinden-cut-optimizer/releases/latest"><strong>⬇️ Descargar v1.9.3 para Windows (.exe / .msi)</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/MANUAL.es.md"><strong>📖 Manual de usuario</strong></a>
  &nbsp;·&nbsp;
  <a href="README.en.md"><strong>🇺🇸 Read in English</strong></a>
</p>

---

![Vista principal del Optimizador de Cortes SINDEN](screenshots/01-vista-principal.png)

## ¿Por qué existe este programa?

Durante años me he beneficiado muchísimo de programas gratuitos en internet. **Optimizador de Cortes SINDEN** es mi forma de retribuir a la comunidad: un optimizador de corte 2D rápido, práctico y listo para taller (carpintería, melamina, MDF, vidrio, metalmecánica o acrílico), **totalmente gratuito para uso personal y comercial**, sin registros ni límites artificiales.

> **Nota sobre este repositorio:** aquí se publica el **instalador oficial para Windows** y la documentación de uso. El código fuente se mantiene privado.

---

## ⬇️ Descarga e instalación (Windows 10 / 11 — 64 bits)

Ve a la sección [**Releases (última versión)**](https://github.com/alvaro-sandoval/sinden-cut-optimizer/releases/latest) y descarga el instalador que prefieras:

| Archivo | Recomendado para | Tamaño aprox. |
|---|---|---:|
| **`SINDEN Cut Optimizer_1.9.3_x64-setup.exe`** | La mayoría de usuarios (instalador clásico rápido) | ~4,7 MB |
| **`SINDEN Cut Optimizer_1.9.3_x64_en-US.msi`** | Instalaciones en empresa o entornos Windows MSI | ~6,5 MB |

### Requisitos del sistema
- **Sistema operativo:** Windows 10 o Windows 11 (64 bits).
- **Conexión a internet:** No requiere (funciona 100% sin conexión).
- **Privacidad:** Sin inicio de sesión, sin telemetría y sin subir tus proyectos a la nube.

> **Aviso de Windows SmartScreen:** como es un programa gratuito independiente sin certificado comercial de pago, la primera vez que abras el instalador Windows puede mostrar la pantalla azul *"Windows protegió su PC"*. Haz clic en **"Más información"** y luego en **"Ejecutar de todas formas"** para completar la instalación. También publicamos los códigos de verificación **SHA-256** en cada lanzamiento.

### 🆕 Novedades en v1.9.3
- **Corrección del acceso directo al actualizar:** al actualizar desde dentro del programa (*Buscar actualizaciones*), el instalador ahora garantiza que el acceso directo **SINDEN Cut Optimizer** quede creado en el menú Inicio de Windows.
- **Cómo actualizar:** *Menú (⋮) → Acerca de → Buscar actualizaciones*. Guarda tu proyecto antes de instalar.

### Novedades en v1.9.2 (anterior)
- **Nombre instalado en inglés por defecto:** el programa ahora se instala en Windows como **SINDEN Cut Optimizer** (tanto en el menú Inicio como en los instaladores `.exe` y `.msi`). Al actualizar desde una versión anterior con el nombre en español, la entrada anterior se reemplaza automáticamente sin perder tus configuraciones ni proyectos.
- **Cómo actualizar:** *Menú (⋮) → Acerca de → Buscar actualizaciones*. Guarda tu proyecto antes de instalar.

### Novedades en v1.9.1 (anterior)
- **Manual integrado más cómodo:** se corrigió el ancho inicial de la ventana del Manual de usuario (ahora abre amplia, sin barra horizontal) y se agregó un botón de **Maximizar / Restaurar** junto a la `×` (también funciona con doble clic en la cabecera del manual).
- **Cómo actualizar:** *Menú (⋮) → Acerca de → Buscar actualizaciones*. Guarda tu proyecto antes de instalar.

![Manual de usuario integrado en modo oscuro](screenshots/11-manual-usuario.png)

### Novedades en v1.9.0 (anterior)
- **6 idiomas completos (inglés por defecto en instalaciones nuevas):** ahora disponible en **Inglés, Español, Portugués, Francés, Alemán e Italiano**, traducidos con vocabulario propio de carpintería y corte de tableros (y detección automática de encabezados al importar desde Excel/CSV en los 6 idiomas). Quien ya tenía español guardado conserva su preferencia.
- **Unidades en pulgadas (`in`) con fracciones:** además de `mm` y `cm`, ahora puedes trabajar en pulgadas decimales (`24.5`) o escribiendo fracciones (`24 1/2`, `24-1/2`, `3/8`, `5/16"`), con áreas en `in²` y equivalencia en pies cuadrados (`ft²`). La unidad elegida ahora se recuerda al volver a abrir el programa.
- **Manual de usuario completo integrado y en GitHub:** nuevo botón **`?`** en la barra superior (también en el menú `⋮` y con la tecla **`F1`**) que abre un manual minimalista 100 % sin conexión con buscador, modo claro/oscuro, figuras en miniatura de botones y esquemas visuales de todas las funciones. También disponible aquí en [`docs/MANUAL.es.md`](docs/MANUAL.es.md) ([English](docs/MANUAL.md) · [Português](docs/MANUAL.pt.md) · [Français](docs/MANUAL.fr.md) · [Deutsch](docs/MANUAL.de.md) · [Italiano](docs/MANUAL.it.md)).
- **Recordatorio cordial cada 100 aperturas:** cada 100 usos del programa aparece una breve ventana invitando a apoyar el proyecto con una donación voluntaria por PayPal (sin bloquear el trabajo ni abrir el navegador por sí sola).
- **Cómo actualizar:** desde la v1.7.0 usa *Menú (⋮) → Acerca de → Buscar actualizaciones*. Guarda tu proyecto antes de instalar.

### Novedades en v1.8.1 (anterior)
- **Donar es más fácil:** el botón *Donar con PayPal* ahora abre una página de donación que permite aportar **con tarjeta débito o crédito**, sin usar una cuenta PayPal.

### Novedades en v1.8.0 (anterior)
- **Apoyar el proyecto:** nueva opción al final del *Menú (⋮)* (y un enlace en *Acerca de*) para hacer una **donación voluntaria** por PayPal. El programa sigue siendo gratuito y completo; no hay ventanas emergentes ni recordatorios. El pago se hace en tu navegador: el programa no maneja datos de pago.
- **Cómo actualizar:** desde la v1.7.0 usa *Menú (⋮) → Acerca de → Buscar actualizaciones*. Guarda tu proyecto antes de instalar.

![Ventana "Apoyar el proyecto"](screenshots/09-apoyar-el-proyecto.png)

### Novedades en v1.7.0 (anterior)
- **Actualizaciones desde el propio programa:** en *Menú (⋮) → Acerca de* hay un nuevo botón **«Buscar actualizaciones»**. Si hay una versión nueva, la descarga, la instala y reinicia el programa; ya no hace falta llevar los instaladores de un computador a otro. Las actualizaciones están **firmadas** y se descargan solo de este repositorio.
- **Privacidad intacta:** el programa solo consulta internet cuando tú pulsas el botón; nunca busca actualizaciones por su cuenta. El resto del programa sigue funcionando 100% sin conexión.
- **Importante:** la v1.7.0 es la primera con esta función, así que debes instalarla **manualmente una vez**; desde ahí en adelante podrás actualizar con el botón. Guarda tu proyecto antes de instalar (el programa se cierra).

### Novedades en v1.6.0 (anterior)
- **Acomodo de piezas (reemplaza a "Orientación de corte"):** nueva opción en *Configuración → Optimización* para dejar el sobrante en **un solo retazo grande y aprovechable** en lugar de repartido en muchos pedazos. Puedes elegir:
  - **Automático:** sin preferencia (el comportamiento de siempre).
  - **Arrinconar contra el lado largo:** las piezas se juntan contra un lado largo de la lámina y el sobrante queda como una **franja a lo largo**, contra el otro lado largo.
  - **Arrinconar contra el lado corto:** las piezas se juntan contra un lado corto y el sobrante queda como un **bloque grande** contra el otro lado corto (de lado a lado si se puede).
- Se define por los **lados físicos de la lámina**, no por cómo la veas en pantalla, así que no depende del botón *Rotar vista*. **Nunca usa más láminas que el modo Automático:** solo reacomoda la lámina con más sobrante (normalmente la última) y las láminas con la misma distribución se siguen apilando con `×N`. Pensado sobre todo para trabajos de una lámina; normalmente suma solo décimas de segundo.
- **Sobrante más junto en casos chicos** (incluye los cambios de la v1.5.2, que no se publicó por separado): con 40 piezas o menos, el programa también prueba su motor propio y lo usa si deja menos lámina usada o el sobrante más agrupado.
- **Corrección con refilado:** en ciertos casos el reordenado de cortes podía mover piezas hacia la franja de refilado; ahora el refilado se respeta siempre.

### Novedades en v1.5.1
- **Corrección en exportar PDF:** al elegir 4 o 6 láminas por hoja y haber menos láminas que casillas, la cuadrícula ahora se acomoda correctamente en la página en lugar de dejar espacios vacíos o láminas mal distribuidas. Además, las láminas de una misma hoja quedan alineadas aunque alguna muestre la insignia de repetición ×N.

### Novedades en v1.5.0 (anterior)
- **Importar (Unir o Reemplazar):** cuando la tabla destino (*Piezas* o *Láminas*) ya tiene filas con datos, el programa pregunta si deseas **Unir** lo importado con lo existente o **Reemplazar** la tabla completa (siempre reversible con `Ctrl+Z`).
- **Ayuda visual en "Orientación de corte"** (en la v1.6.0 esta opción pasó a llamarse *Acomodo de piezas*): al pasar el mouse sobre *Óptima*, *Horizontal primero* o *Vertical primero* en Configuración, se muestra un dibujo esquemático que ilustra cómo se agrupan las tiras y dónde queda el sobrante.
- **Confirmación al vaciar tablas:** el botón de eliminar todas las filas en *Piezas* y *Láminas* ahora pide confirmación indicando cuántas filas se borrarán, manteniendo la posibilidad de deshacer con `Ctrl+Z`.

---

## ✨ Funciones principales

### 1. Motor de optimización local ultrarrápido y en paralelo
- Calcula directamente en tu computador aprovechando múltiples núcleos del procesador (configurable en **Configuración → Rendimiento**), con barra de progreso en vivo y botón **Cancelar** en cualquier momento.
- Evalúa varios órdenes de piezas en paralelo para que el resultado no dependa del orden en que las escribiste en la tabla.
- Concentra los sobrantes en **retazos largos y aprovechables** en lugar de picarlos en tiras inútiles.
- Respeta reglas reales de taller:
  - **Ancho de corte (kerf)** del disco o sierra.
  - **Refilado de bordes** independiente en los 4 lados (superior, inferior, izquierdo y derecho).
  - **Dimensión mínima de retazo** (separa en el resumen los retazos aprovechables del desperdicio angosto).
  - **Prioridad global** (*Menor desperdicio* o *Menos cortes*) y **Acomodo de piezas** (*Automático*, *Arrinconar contra el lado largo* o *Arrinconar contra el lado corto*).
  - **Ajustar en una hoja** para probar si todo cabe en una sola lámina.

### 2. Captura rápida, clara y a prueba de errores
- **Interfaz de 3 columnas ajustables:** arrastra los divisores entre *Entradas*, *Diagrama* y *Resumen* a tu gusto (doble clic para restaurar); el programa recuerda tu distribución.
- **Tablas de una sola línea por fila** para *Piezas* y *Láminas*: si achicas el panel, las columnas secundarias se ocultan ordenadamente sin perder datos y siguen editables desde cada fila.
- **Flechas arriba/abajo** en Cantidad y Prioridad, reordenamiento por arrastre, activar/desactivar filas sin borrarlas y botón de vaciar tablas con ventana de confirmación (reversible con `Ctrl+Z`).
- **Opciones avanzadas activables por proyecto:**
  - **Etiquetas de piezas** (ej. *Puerta*, *Lateral*, *Entrepaño*).
  - **Materiales** (agrupa piezas y láminas por material y muestra el material junto al título de cada lámina).
  - **Cantos** (marca cuáles de los 4 bordes llevan enchape o acabado).
  - **Dirección de veta** (*Libre*, *A lo largo*, *A lo ancho*).
  - **Prioridad por pieza** (opcional, del `1` al `99`, donde `1` es la prioridad más alta).
- **Validación en vivo antes de calcular:** avisa al instante si una pieza no cabe, no coincide con el material o tiene medidas inválidas.
- **Semáforo de colocación tras calcular:** filas en **verde** (todas colocadas), **ámbar** (colocadas parcialmente, ej. `35/40`) o **rojo** (ninguna colocada), más aviso interactivo en el Resumen que resalta la pieza faltante al hacer clic.
- **Milímetros, centímetros y pulgadas (`mm` / `cm` / `in`)** con conversión sin pérdida, soporte de fracciones en pulgadas (`24 1/2`, `3/8`), recuerdo automático de la unidad elegida y **sin redondear** lo que escribes en los campos editables.
- **Deshacer y rehacer** hasta 100 pasos (`Ctrl+Z` / `Ctrl+Y`).

### 3. Candados de distribuciones y secuencia de cortes guiada paso a paso

![Secuencia de cortes guiada paso a paso y candados de distribuciones](screenshots/02-secuencia-guiada-y-candados.png)

- **Candados por distribución:** si una o varias láminas ya quedaron exactamente como las quieres, ponles **candado** y pulsa **Recalcular (N libres)** para reoptimizar únicamente el resto de piezas y láminas. Si un candado te hace gastar láminas extra, el programa te avisa cuánto ahorrarías sin él.
- **Apilar láminas iguales (`×N`):** las láminas con distribución idéntica se muestran una sola vez con una insignia **`×N`** en la esquina superior derecha, mientras el resumen y las etiquetas siguen contabilizando todas las unidades reales.
- **Secuencia de cortes paso a paso:** tabla numerada (`#`, `Pieza`, `Corte`, `Resultado`) sincronizada con el diagrama. Al pulsar **Iniciar**, entras en el **modo guiado** (*Anterior* / *Siguiente*) que resalta cada corte directamente sobre la lámina para seguirlo sin errores en la sierra.
- **Resumen detallado del material:** desglosa porcentaje y área en `mm²`/`cm²`/`in²` (y equivalencia en `m²` o `ft²`) de piezas, retazos aprovechables, retazos angostos, pérdida por sierra y refilado, cortes totales y longitud total de corte.

### 4. Visor interactivo, tema oscuro y rotación con textos siempre legibles

![Modo oscuro y vista rotada con textos horizontales legibles](screenshots/03-modo-oscuro-y-rotar.png)

- **Ver todas las láminas juntas** o ajustar al ancho con **Justificar**; amplía/encoge todas a la vez con `Ctrl + rueda` y desplázate con la rueda del mouse.
- **Rotar vista (90° / 180° / 270°):** gira la lámina como prefieras verla en la mesa de corte manteniendo **todos los textos y cotas siempre horizontales y legibles**.
- **Tema Claro, Tema Oscuro y Automático** (sigue el tema de Windows).
- **4 paletas de colores** (*Estándar*, *Suave*, *Alto contraste* y *Monocromo*), ajuste de tamaño de texto y botones para ocultar/mostrar medidas o etiquetas.
- **Cambio de idioma en un clic:** 6 idiomas completos (Inglés, Español, Portugués, Francés, Alemán e Italiano) y **manual integrado** con buscador (`?` o `F1`).

### 5. Exportar reportes listos para el taller (PDF, PNG, SVG y Excel)

![Ventana de exportación con vista previa en vivo](screenshots/04-exportar-reportes.png)

- **PDF vectorial personalizable:** incluye página de resumen, una página por distribución o **2, 4 o 6 láminas por hoja**, orientación automática/horizontal/vertical, posición del dibujo (arriba o centrado), tabla numerada de cortes, encabezado editable, notas para el operario y **logotipo de tu empresa** (PNG/JPG).
- **Imagen PNG** (1600 px o alta resolución 2400 px) y **SVG vectorial** sobre fondo blanco, con vista previa instantánea antes de guardar.
- **Libro de Excel (`.xlsx`)** con hasta 3 hojas editables: *Resumen*, *Piezas y láminas* y *Secuencia de cortes y retazos*.
- **Guardar y cargar proyectos** en archivos `.json` abiertos y legibles.

### 6. Etiquetas adhesivas con código QR y página de prueba al 100%

![Imprimir etiquetas adhesivas con código QR y ajuste de impresora](screenshots/05-etiquetas-qr.png)

- Genera hojas de etiquetas listas para imprimir en **PDF** o **imágenes PNG**, con **código QR** que incluye pieza, etiqueta, medidas, lámina, material, cantos y número de orden de trabajo.
- **7 formatos comerciales Avery / estándar** (A4 y Carta) + modo **Personalizado** en milímetros.
- **Aprovecha hojas empezadas:** haz clic directamente en el esquema de la hoja para elegir desde qué casilla empezar a imprimir.
- **Calibración exacta de impresora:** desplazamiento horizontal/vertical en `mm` (admite negativos) y **Página de prueba a escala real (100%)** con reglas físicas de `100 mm` y `50 mm` para alinear cualquier impresora sin desperdiciar papel adhesivo.

### 7. Importar desde Excel, CSV o pegando directamente

![Importar piezas o láminas desde CSV, Excel o pegado directo](screenshots/06-importar-excel-csv.png)

- Arrastra un archivo **`.xlsx`**, **`.csv`** o **`.tsv`**, o simplemente **copia tus filas en Excel y pégalas** dentro del programa.
- Detecta automáticamente separadores, encabezados en los 6 idiomas y activa las columnas adicionales detectadas (etiquetas, material, cantos, veta o prioridad).
- Vista previa interactiva con mapeo de columnas, pregunta clara de **Unir** o **Reemplazar** cuando ya existen datos (reversible con `Ctrl+Z`) y reporte fila por fila si algún dato tiene errores.

### 8. Reglas completas de configuración

![Ventana de configuración de reglas de optimización](screenshots/07-configuracion.png)

Controla unidades, orden de dimensiones (*Largo × Ancho* o *Ancho × Largo*), decimales visibles (sin redondear tus campos de entrada), apilado de láminas iguales, prioridad, acomodo de piezas (con dibujo esquemático interactivo), retazo mínimo, refilado por lado y núcleos de procesador.

---

## 📊 Rendimiento: comparativa de 100 pruebas

Para medir la calidad del motor de **SINDEN v1.4.0**, se ejecutó una batería de **100 casos de prueba variados** (entre 23 y 124 piezas por proyecto, láminas de `2400 × 1200 mm`, kerf `0 mm`, prioridad *menos desperdicio*) comparándolo en igualdad de parámetros frente a **CutList Optimizer PRO**:

| Variable | SINDEN v1.4.0 (local) | CutList Optimizer PRO (nube) | Gana SINDEN | Empate | Gana CutList PRO | Balance global |
|---|---:|---:|---:|---:|---:|---|
| **Uso de lámina** (total / % prom.) | **754 láminas** (80,68%) | 770 láminas (79,37%) | 17 | 82 | 1 | **SINDEN (16 láminas menos)** |
| **Número de cortes** (total / prom.) | 7 519 (75,2) | **7 343 (73,4)** | 41 | 11 | 48 | **CutList PRO (176 cortes menos)** |
| **Tiempo de respuesta** (prom. / mediana) | **923 ms** (678 ms) | 9 268 ms (9 258 ms) | 100 | 0 | 0 | **SINDEN (10,0× más rápido)** |

*Notas:* En los 100 casos ambos colocaron el 100% de las piezas. SINDEN se ejecutó localmente en Windows con 8 núcleos; CutList Optimizer PRO corre en servidor web e incluye latencia de red. Resultados medidos en casos sin dirección de veta ni prioridad por pieza; con prioridades distintas por pieza, SINDEN utiliza su motor propio para respetar el orden estricto.

---

## ♥ Apoyar el proyecto

El Optimizador de Cortes SINDEN es gratuito y lo seguirá siendo. Si te ahorra material y tiempo, puedes apoyar su desarrollo con una [**donación voluntaria por PayPal**](https://www.paypal.com/donate/?hosted_button_id=9SQFTA57UALT6). ¡Gracias!

---

## 📄 Licencia y créditos

- **Optimizador de Cortes SINDEN** se distribuye como **software gratuito (freeware)**: puedes descargarlo, instalarlo y usarlo libremente para fines personales o comerciales sin costo. No se permite vender el instalador ni distribuirlo haciéndolo pasar por obra propia.
- El motor de optimización utiliza [**PackingSolver**](https://github.com/fontanf/packingsolver) de **Florian Fontan**, distribuido bajo licencia **MIT** (el texto completo de la licencia se incluye dentro del instalador y en [`LICENSE_PackingSolver.txt`](LICENSE_PackingSolver.txt)).

---

## 💬 Comentarios y reportes de errores

Si encuentras un error o quieres sugerir una mejora, abre un [**Issue**](https://github.com/alvaro-sandoval/sinden-cut-optimizer/issues) en este repositorio. El programa incluye en **Menú (⋮) → Acerca de → Exportar registro de diagnóstico** un archivo local opcional que puedes revisar y adjuntar para ayudar a diagnosticar cualquier fallo técnico.
