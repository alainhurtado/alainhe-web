# alainhe.com — sitio personal (v2, Cuaderno de observación)

Sitio estático de 5 páginas, listo para publicarse gratis en GitHub Pages.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Inicio (OBSERVAR) |
| `ciudad.html` | Ciudad y datos |
| `trabajo.html` | Trabajo (CRITERIO) |
| `fotografia.html` | Fotografía (CALLE) |
| `sobre-mi.html` | Sobre mí, con el formulario de contacto |
| `img/` | Monograma AHE y fotos provisionales |
| `CNAME` | Le dice a GitHub que el dominio es alainhe.com |
| `.nojekyll` | Hace que GitHub publique los archivos tal cual |

## 1. Formulario de contacto

Ya está activo: la clave de Web3Forms está en `sobre-mi.html`. Los mensajes llegan al correo configurado en Web3Forms. La opción "Solicitar CV" se elige sola cuando alguien entra desde los botones de Currículum.

## 2. Poner tus fotos

Las fotos de `img/` son provisionales: cada una dice qué va ahí. Para cambiar una, guarda tu foto **con el mismo nombre** (en .jpg) y reemplaza el archivo.

| Archivo | Va en | Estado |
|---|---|---|
| `inicio-01-foto-de-calle.jpg` | Inicio · Ver / 01 | Cartagena, 2026 |
| `ciudad-01-mapa-de-movilidad.jpg` | Ciudad · Ver / 02 | Medellín, 2026 |
| `trabajo-01-cafe-sifon.jpg` | Trabajo · Ver / 03 (vertical 4:5) | Café en sifón |
| `fotografia-01` a `07` | Galería, serie Colombia 2026 | 7 fotos en 3 filas |
| `fotografia-17` a `19` | Galería, serie CDMX 2025 | Bellas Artes, Torre Latino y Reforma, en 1 fila (va primero) |
| `fotografia-08` a `16` | Galería, serie Asia 2025 | Shanghai, Wuzhen, Kuala Lumpur, Longji, Yangshuo, Singapur y Malaca, en 4 filas |
| `sobre-mi-01-retrato.jpg` | Sobre mí | Valle de Cocora, 2026 |
| `sobre-mi-02-callejon-asia.jpg` | Sobre mí · Ver / 04 | Ho Chi Minh · 2025 |

Exporta a unos 1600 px de ancho para que carguen rápido. Si una foto tiene otra proporción, se recorta sola al centro.

## 3. Publicar en GitHub Pages

1. Crea un repositorio público (por ejemplo `alainhe-web`) y sube **todo el contenido de esta carpeta**, incluidos `CNAME` y `.nojekyll`.
2. En el repositorio: **Settings → Pages → Deploy from a branch → main / (root)** y guarda.
3. En esa misma página, en **Custom domain**, escribe `alainhe.com` y guarda.

## 4. Conectar el dominio en Squarespace

Squarespace → Dominios → alainhe.com → **DNS → DNS Settings → Custom Records → Add record**:

| Tipo | Host | Valor |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | TU-USUARIO.github.io |

- Borra solo los registros **A o CNAME** de `@` y `www` que choquen con estos.
- **No toques los registros MX ni TXT**: son los de tu correo.
- Los cambios pueden tardar hasta 24 horas. Cuando GitHub marque el dominio como verificado, activa **Enforce HTTPS**.

## Pendientes

- Enlaces de los proyectos (repositorios): agrégalos cuando los tengas.
- GitHub en el pie de página: se puede agregar cuando tengas tu perfil.
- `[Describe aquí un caso…]` en Trabajo, `[Tu observación…]` en Sobre mí y `[Nombre de la serie]` en Fotografía.

## Títulos y descripciones de las fotos (visor)

Al dar clic en una foto de `fotografia.html` se abre un visor con título, descripción y lugar. Se editan en la etiqueta `<img>` de cada foto:

```html
<img src="img/fotografia-02-guitarrista.jpg" data-titulo="Serenata de banqueta" data-lugar="Colombia · 2026" data-desc="Tu descripción aquí" ...>
```

- `data-titulo`: título que aparece en grande.
- `data-desc`: descripción. Si queda vacía (`data-desc=""`), solo se ven título y lugar.
- `data-lugar`: lugar y año.
- No uses comillas dobles `"` dentro del texto; usa « » o comillas simples.

## Imágenes ligeras y vista previa

- La galería muestra versiones ligeras desde `img/m/` (máx. 1000 px) y el visor abre la original de `img/` (atributo `data-full`). Si agregas una foto a la galería, pon las dos versiones.
- `img/og-alainhe.jpg` (1200×630) es la imagen que aparece al compartir el enlace en WhatsApp, LinkedIn, etc.
- `img/apple-touch-icon.png` es el ícono al guardar el sitio en la pantalla de inicio del celular.
