# McOS-XFCE-Edition

Tema estilo macOS modernizado, ligero y de alto contraste para **XFCE** y **GTK 3.24**.

Esta versión actualiza un repositorio original de 2018 (era macOS Mojave) corrigiendo errores críticos de sintaxis, optimizando recursos vectoriales y raster, y adaptando los componentes principales de XFCE **sin exigir blur ni compositor externo**.

---

## Principios de diseño

- **GTK 3.24 exclusivamente**: sin propiedades ni selectores de GTK4 / Libadwaita (`:focus-visible`, `var(--*)`, `color-mix()`, etc.).
- **Ligereza y bajo consumo**:
  - Prohibidos `blur`, `backdrop-filter` y dependencias de `picom`.
  - Transparencia únicamente con `rgba()` plano, y **solo** en `xfce4-panel`, menús/popovers, Whisker Menu, tooltips y `xfce4-notifyd`. Las ventanas de aplicaciones, vistas, barras y sidebars son 100 % opacos.
  - Sin animaciones ni transiciones nuevas.
  - Headerbars, `menubar` y `toolbar` planos para minimizar el coste de repintado.
- **Legibilidad WCAG AA**: contraste mínimo `4.5:1` para texto normal y `3:1` para controles e iconos, verificado en todos los estados (`normal`, `hover`, `active`/`checked`/`selected`, `disabled` y `:backdrop`), incluyendo el peor caso sobre fondo `#000000` y `#FFFFFF` en las superficies translúcidas.
- **Assets optimizados**: SVGs sin metadatos de Inkscape/Sodipodi/RDF ni filtros `<filter>`, con `viewBox` limpio; PNGs de botones de ventana en `xfwm4/` renderizados al tamaño exacto (`24×26` px).
- **Acento único**: azul accesible `#2463c7` (hover `#1d52a8`, activo `#17438a`).

---

## Componentes incluidos

| Ruta | Contenido | Archivos | Peso |
| :--- | :--- | :---: | :---: |
| `McOS-XFCE-Edition/gtk-3.0/` | Hojas `gtk.css` (claro) y `gtk-dark.css` (oscuro independiente) + 224 SVGs optimizados (`checkbox`, `radio`, `title-buttons`, `scale-slider-marks`) | `228` | `845.4 KiB` |
| `McOS-XFCE-Edition/xfwm4/` | Decoración de ventanas con `themerc` (`button_layout=CHM\|O`), 16 botones PNG RGBA anti-aliased (`24×26`) + bordes de `2 px` y estados `*-toggled` en XPM | `64` | `54.1 KiB` |
| `McOS-XFCE-Edition/xfce-notify-4.0/` | `gtk.css` moderno para `xfce4-notifyd` (HUD oscuro `rgba` `0.92`, soporte `.osd`) + `gtkrc` heredado sin modificar | `2` | `3.6 KiB` |
| `McOS-XFCE-Edition/index.theme` | Metadatos FreeDesktop del tema | `1` | `< 1 KiB` |
| `McOS-XFCE-Edition/gtk-2.0/` | Legado opcional (no se mantiene en paralelo) | `159` | `123.7 KiB` |

- **Total activo** (`gtk-3.0` + `xfwm4` + `xfce-notify-4.0`): **`903.1 KiB`** (original en 2018 solo en `gtk-3.0`: `2,616.0 KiB`, reducción del **67.7 %**).
- `McOS-XFCE-Edition-II/`: copia original de 2018 conservada intacta como referencia histórica (incluye `COPYING` y `READ ME`).

---

## Principales mejoras frente a la versión de 2018

- **Correcciones críticas de GTK 3.24**: eliminadas llaves `}` huérfanas que abortaban el parser en `gtk.css`, comentario anidado roto, referencias `url()` rotas (incluido el archivo con espacio `titlebutton-maximize-backdrop@2 .svg` y el `before-vertical-active.svg` ausente en dark), selectores sin punto (`.sidebar`, `.conflict-row.activatable`), `;;`, `-gtk-gradient()` obsoletos y propiedades `-GtkTreeView-*` / `-GtkScrollbar-*` mal ubicadas en `*`.
- **Variante oscura real**: `gtk-dark.css` define sus propios `@define-color` oscuros (sin restos del tema claro) e incorpora los estilos de `xfce4-panel`, Whisker Menu, Thunar y `.sidebar` que antes faltaban por completo.
- **Superficies suaves y opacidad controlada**: claro frío suave (`#eceef2` / `#fbfcfd` / `#e3e7ef`) y pizarra oscuro suave (`#26282e` / `#1e2026` / `#23252b`), con `rgba` plano solo en panel (`0.88`), menús/Whisker (`0.94`), tooltips (`0.92`/`0.94`) y notificaciones (`0.92`).
- **Botones de ventana macOS**: círculos redondeados con brillo superior, sombra sutil sin blur y glifos `×` / `−` / `⤢` al pasar el mouse o pulsar, tanto en SVGs de `gtk-3.0` como en PNGs `24×26` de `xfwm4`.
- **Checkboxes y radios modernos**: 132 SVGs rediseñados estilo macOS (esquinas redondeadas limpias, tamaño exacto `16×16`/`32×32` y `40×40`/`80×80` en `selectionmode`).
- **Scrollbars overlay**: finas (`6 px`), invisibles en reposo y visibles al pasar el mouse o arrastrar (sin transiciones añadidas).
- **Foco de teclado visible**: `outline: 2px solid` en controles interactivos (`:focus`) y anillo nítido sin desenfoque en `entry:focus`.
- **Tipografía estilo San Francisco**: pila de fallback `"SF Pro Text", "Inter", "Cantarell", "Noto Sans", "DejaVu Sans", sans-serif` aplicada únicamente a la UI (nunca sobre `*`, para respetar fuentes monoespaciadas en terminales y editores).
- **Ajustes específicos XFCE**: Thunar (sin el escalado `0.75` en iconos de barra), LibreOffice (eliminado el selector genérico que pintaba botones activos en rojo), `.lightdm-combo .menu` (antes texto blanco sobre fondo blanco) y `xfwm4` completo con bordes de redimensionado de `2 px`.

---

## Instalación

1. Copia únicamente la carpeta `McOS-XFCE-Edition` a tu directorio de temas:

   ```bash
   mkdir -p ~/.themes
   cp -r McOS-XFCE-Edition ~/.themes/
   ```

   *(Opcional, para todos los usuarios: `sudo cp -r McOS-XFCE-Edition /usr/share/themes/`.)*

2. Actívalo en XFCE:
   - **Configuración → Apariencia → Estilo**: selecciona `McOS-XFCE-Edition`.
   - **Configuración → Gestor de ventanas → Estilo**: selecciona `McOS-XFCE-Edition` (los botones se colocan a la izquierda con `button_layout=CHM|O`).
   - **Configuración → Notificaciones → Tema**: selecciona `McOS-XFCE-Edition`.

3. **Variante oscura (opcional)**:

   Puedes forzar la variante oscura mediante la configuración de GTK (`~/.config/gtk-3.0/settings.ini`):

   ```ini
   [Settings]
   gtk-application-prefer-dark-theme=1
   ```

4. **Tipografía recomendada**:

   En **Configuración → Apariencia → Tipografías**, elige **Inter** o **Cantarell** (tamaño `9–10`) para una estética similar a San Francisco. La configuración del sistema tiene prioridad sobre el fallback CSS.

5. **Aplicaciones Flatpak (opcional)**:

   ```bash
   flatpak override --user --filesystem=$HOME/.themes:ro
   ```

---

## Depuración y verificación en vivo

Para comprobar cómo aplican las reglas en tu versión concreta de XFCE o ajustar selectores sin adivinar, usa `GtkInspector`:

```bash
# Thunar (sidebar, toolbar, path-bar, scrollbars overlay y focos)
GTK_DEBUG=interactive thunar

# Panel y Whisker Menu
xfce4-panel -q && GTK_DEBUG=interactive xfce4-panel

# Notificaciones
notify-send -h int32:value:60 "Prueba" "Cuerpo de notificación"
```

> **Nota sobre scrollbars overlay**: dependen de que el entorno no defina `GTK_OVERLAY_SCROLLING=0`. Si está desactivado, se mostrará la barra fina (`6 px`) con los mismos colores de alto contraste.

---

## Alcance y limitaciones conocidas

- **Sin GTK4 / Libadwaita**: solo se da soporte a GTK 3.24, `xfwm4` y `xfce-notify-4.0`.
- **Sin variantes `-hdpi` / `-xhdpi`**: los PNGs de `xfwm4` están generados únicamente a resolución `1×` (`24×26`).
- **Sin variante oscura en `xfwm4/`**: la decoración de ventanas del lado servidor se incluye en variante clara.
- **Sin multiacento**: acento azul único (`#2463c7`).
- **`gtk-2.0/`**: se mantiene tal cual como legado opcional; las distribuciones modernas han ido retirando GTK2 y `gtk-engine-murrine`.

---

## Validación realizada

- `Gtk.CssProvider` (**GTK 3.24.49**): `0` errores de parseo en `gtk.css`, `gtk-dark.css` y `xfce-notify-4.0/gtk.css`.
- Balance de llaves `0`, `0` referencias `url()` rotas, `0` assets huérfanos en `objects*`.
- `224/224` SVGs, `16/16` PNGs (`24×26`) y `47/47` XPMs cargados correctamente con `GdkPixbuf`.
- Escaneo automático WCAG AA: `0` pares explícitos `color`/`background-color` por debajo de `4.5:1` en los tres CSS.

---

## Licencia y créditos

Distribuido bajo la licencia **GNU General Public License v2 (GPLv2)** (consulta `McOS-XFCE-Edition-II/COPYING`).

Basado en el tema original **McOS-XFCE-Edition** (2018) y en el **GRAND GTK.CSS FILE** creado por **PAULXFCE (2017)** (ver `McOS-XFCE-Edition-II/READ ME`).
