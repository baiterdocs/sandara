# Diseño «intuitivo» en sandara.pe (código personalizado de Wix)

Estos archivos documentan el código personalizado y la adaptación completa de la portada
instalados en Wix. Si cambias algo en Wix, actualiza aquí el código correspondiente.

| Archivo | Dónde va en Wix | Nombre en Wix |
|---|---|---|
| `intuitivo-head.html` | Head | Diseño intuitivo (CSS head) |
| `intuitivo-publicado.html` | Cuerpo - final | Diseño intuitivo |
| `intuitivo-portada.html` | Cuerpo - final | Diseño intuitivo — portada completa |

Los tres bloques se aplican en **Todas las páginas**, **Subir código una vez**, tipo **Esencial**.

## Qué hace

- Oculta el aviso negro del encabezado, retirado también desde el editor Wix.
- Portada con el video del sitio y el botón «Comprar plata peruana» enlazado a su galería.
- Tarjetas de colección para Plata peruana, Acero hipoalergénico y Atelier.
- Galerías en el orden Plata peruana, Acero hipoalergénico y Atelier, con cuatro productos por fila en escritorio y dos en móvil.
- Fichas de producto: botón «Agregar» con contorno negro.
- Texto en Nunito Sans en lugar de Avenir.
- Franja de confianza nativa de Wix en el pie. El código personalizado evita duplicarla.
- Conserva el carrito y las acciones nativas de Wix.
- Accesibilidad: nombres en español para botones y enlaces sin texto, un solo H1 por página.
- Espera a que Wix termine de cargar (hidratar) antes de tocar la página, para no provocar saltos.

Solo cambia presentación: no toca productos, carrito ni pagos.

## Instalar o actualizar

1. Wix > **Ajustes** > **Código personalizado**.
2. Si ya existen «Diseño intuitivo (CSS head)» y «Diseño intuitivo»: menú **⋯ > Editar las configuraciones**, borra el contenido y pega el archivo completo.
   Si no existen: **+ Agregar código personalizado**, pega el archivo, ponle el nombre de la tabla, **Todas las páginas**, **Subir código una vez** y la ubicación de la tabla.
3. **Aplicar** en cada uno.
4. Abre el editor del sitio y pulsa **Publicar** (el código personalizado no se ve en sandara.pe hasta publicar).
5. Comprueba sandara.pe en escritorio y móvil, incluyendo las tarjetas, el enlace a cada galería, el carrito y una sola franja de confianza en el pie.

## Dependencias frágiles

Usa ids de Wix como `comp-mwpi68gn` (aviso retirado), `comp-mwpwrhm8` (fondo del aviso), `comp-mwogvs3u` (botón de compra), las secciones de colección y `SITE_HEADER` y `SITE_FOOTER`.
Si alguien borra o duplica esos elementos en el editor, cambian los ids y hay que actualizarlos en los bloques correspondientes.

Referencia visual: `sim-intuitivo/index.html`.
