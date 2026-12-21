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

Ya está activo: la clave de Web3Forms está en `sobre-mi.html`. Los mensajes llegan a contacto@alainhe.com. La opción "Solicitar CV" se elige sola cuando alguien entra desde los botones de Currículum.

## 2. Poner tus fotos

Las fotos de `img/` son provisionales: cada una dice qué va ahí. Para cambiar una, guarda tu foto **con el mismo nombre** (en .jpg) y reemplaza el archivo.

| Archivo | Va en | Formato sugerido |
|---|---|---|
| `inicio-01-foto-de-calle.jpg` | Inicio · Ver / 01 | horizontal 4:3 |
| `ciudad-01-mapa-de-movilidad.jpg` | Ciudad · Ver / 02 | horizontal 4:3 |
| `trabajo-01-fila-ventanilla-o-tramite.jpg` | Trabajo · Ver / 03 | horizontal 4:3 |
| `fotografia-01-foto-de-calle.jpg` | Galería (grande) | 16:9 |
| `fotografia-02` a `05` | Galería | vertical 4:5 |
| `fotografia-06` y `07` | Galería | horizontal 3:2 |
| `sobre-mi-01-retrato.jpg` | Sobre mí | vertical 4:5 |
| `sobre-mi-02-autorretrato-u-objeto-personal.jpg` | Sobre mí · Ver / 04 | horizontal 4:3 |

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

- Enlaces de los proyectos (repositorios, paper): agrégalos cuando los tengas.
- GitHub en el pie de página: se puede agregar cuando tengas tu perfil.
- `[Describe aquí un caso…]` en Trabajo, `[Tu observación…]` en Sobre mí y `[Nombre de la serie]` en Fotografía.
