<p align="center">
  <img src="assets/icon.png" alt="SINDEN Cut Optimizer" width="88" height="88" />
</p>

<h1 align="center">SINDEN Cut Optimizer</h1>

<p align="center">
  <strong>Programa gratuito para Windows que optimiza cortes rectos con guillotina: madera, melamina, MDF, vidrio, acrílico y lámina metálica.</strong><br />
  Funciona sin internet · Sin cuentas · Sin suscripciones · 6 idiomas (ES, EN, PT, FR, DE, IT)
</p>

<p align="center">
  <a href="https://github.com/alvaro-sandoval/sinden-cut-optimizer/releases/latest"><strong>⬇️ Descargar para Windows</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/MANUAL.es.md"><strong>📖 Manual de usuario</strong></a>
  &nbsp;·&nbsp;
  <a href="README.md"><strong>🇺🇸 Read in English</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.sinden.com.co"><strong>🌐 www.sinden.com.co</strong></a>
</p>

---

<p align="center">
  <img src="screenshots/08-interfaz-ingles.png" alt="Pantalla principal" width="900" />
</p>

| Secuencia de corte y candados | Reportes con vista previa | Etiquetas QR |
|---|---|---|
| <img src="screenshots/02-secuencia-guiada-y-candados.png" alt="Secuencia de corte y candados" /> | <img src="screenshots/04-exportar-reportes.png" alt="Reportes con vista previa" /> | <img src="screenshots/05-etiquetas-qr.png" alt="Etiquetas QR" /> |

---

## ¿Por qué existe este programa?

En **SINDEN** nos hemos beneficiado durante muchos años de programas gratuitos y de código abierto. **SINDEN Cut Optimizer** es nuestra forma de retribuir: un optimizador de cortes listo para el taller, **gratuito para uso personal y comercial**, sin registros ni límites artificiales. Es el compañero de nuestro [SINDEN Nesting Optimizer](https://github.com/alvaro-sandoval/sinden-nesting-optimizer) (piezas DXF de cualquier forma).

> **Sobre este repositorio:** aquí se publican el instalador para Windows y la documentación. El código fuente se mantiene privado.

---

## ⬇️ Descarga e instalación

En [**Releases**](https://github.com/alvaro-sandoval/sinden-cut-optimizer/releases/latest) descargue:

| Archivo | Para quién | Tamaño |
|---|---|---:|
| `SINDEN.Cut.Optimizer_…_x64-setup.exe` | La mayoría de usuarios | ~5 MB |
| `SINDEN.Cut.Optimizer_…_x64_en-US.msi` | Instalaciones de empresa (MSI) | ~7 MB |

**Requisitos:** Windows 10 u 11 de 64 bits. No necesita internet para trabajar.

> ⚠️ **Este programa no tiene certificado de Windows** (los certificados comerciales son de pago y el programa es gratuito). Al instalarlo puede aparecer la pantalla azul **«Windows protegió su PC»**: haga clic en **«Más información»** y luego en **«Ejecutar de todas formas»**. Descárguelo solo desde esta página; cada versión publica los códigos **SHA-256** para comprobar que el archivo es el original.

El programa calcula en su computador: no sube sus piezas ni sus proyectos a internet. Solo se conecta cuando usted pulsa «Buscar actualizaciones» o «Donar». Los cambios de cada versión están en [Releases](https://github.com/alvaro-sandoval/sinden-cut-optimizer/releases).

---

## ✨ Funciones principales

- **Optimización local y rápida** con varios núcleos, con ancho de corte, refilado en los 4 lados, retazo mínimo y acomodo de piezas.
- **Piezas y láminas** con etiquetas, materiales, tapacanto y veta; varios tamaños de lámina por material; validación antes de calcular.
- **Piezas necesarias y opcionales**: las de prioridad 1 entran todas; las demás solo ocupan huecos, sin abrir láminas nuevas.
- **Candados**: conserve las láminas que ya quedaron bien y vuelva a calcular el resto.
- **Secuencia de corte guiada**, numerada y sincronizada con el diagrama.
- **Importa** desde Excel, CSV o copiar y pegar.
- **Exporta** reporte PDF, PNG, SVG, Excel y etiquetas QR con página de calibración de impresora.
- **Milímetros, centímetros y pulgadas** (con fracciones), tema claro y oscuro, manual dentro del programa (`F1`).

---

## 📊 Rendimiento: comparación con 100 casos

100 casos de prueba (23 a 124 piezas, láminas de 2400 × 1200 mm, ancho de corte 0 mm, *menor desperdicio*) medidos con **SINDEN v1.4.0** frente a **CutList Optimizer PRO** con los mismos parámetros:

| Medida | SINDEN v1.4.0 (en el equipo) | CutList Optimizer PRO (en la nube) | Gana SINDEN | Empates | Gana CutList PRO | Resultado |
|---|---:|---:|---:|---:|---:|---|
| **Láminas usadas** (total / aprovechamiento) | **754 láminas** (80.68%) | 770 láminas (79.37%) | 17 | 82 | 1 | **SINDEN (16 láminas menos)** |
| **Número de cortes** (total / promedio) | 7,519 (75.2) | **7,343 (73.4)** | 41 | 11 | 48 | **CutList PRO (176 cortes menos)** |
| **Tiempo de respuesta** (promedio / mediana) | **923 ms** (678 ms) | 9,268 ms (9,258 ms) | 100 | 0 | 0 | **SINDEN (10 veces más rápido)** |

Ambos colocaron el 100 % de las piezas. SINDEN corrió en el equipo con 8 núcleos lógicos; CutList Optimizer PRO corre en la nube y su tiempo incluye la conexión. Los casos no tenían veta ni prioridades por pieza.

---

## ♥ Apoyar el proyecto

El programa es gratuito y lo seguirá siendo. Si le ahorra material y tiempo, puede apoyar su desarrollo con una [donación voluntaria por PayPal](https://www.paypal.com/donate/?hosted_button_id=9SQFTA57UALT6). ¡Gracias!

---

## 📄 Licencia y créditos

- **SINDEN Cut Optimizer** es **software gratuito (freeware)**: puede descargarlo, instalarlo y usarlo sin costo para fines personales o comerciales. No se permite vender el instalador ni distribuirlo como obra propia. Se entrega sin garantía: el usuario debe revisar los resultados antes de cortar.
- El motor de cálculo usa [**PackingSolver**](https://github.com/fontanf/packingsolver) de Florian Fontan (licencia MIT). La licencia está en [`LICENSE_PackingSolver.txt`](LICENSE_PackingSolver.txt) y dentro del instalador.
- Desarrollado por SINDEN con la ayuda de los asistentes de inteligencia artificial Claude (Anthropic) y Gemini (Google).

---

## 💬 Comentarios y errores

Abra un [Issue](https://github.com/alvaro-sandoval/sinden-cut-optimizer/issues) en este repositorio. En **Menú → Acerca de** puede consultar la versión; el registro de diagnóstico del programa ayuda a revisar cualquier fallo.
