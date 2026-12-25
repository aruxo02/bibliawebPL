# Pismo Święte — web de la app

Página de presentación, política de privacidad y ayuda de la app **Pismo Święte** (la edición en polaco) para Android e iOS, para publicar con GitHub Pages:

- Presentación: https://aruxo02.github.io/bibliawebPL/
- Política de privacidad: https://aruxo02.github.io/bibliawebPL/privacy.html
- Ayuda (URL de asistencia): https://aruxo02.github.io/bibliawebPL/pomoc.html
- Ficha para las tiendas: https://aruxo02.github.io/bibliawebPL/tienda/

La web está en polaco. Sigue la misma estructura que [bibliawebIT](https://github.com/aruxo02/bibliawebIT), la de la app italiana.

## Qué hay

| Ruta | Contenido |
| --- | --- |
| `index.html` | Presentación de la app |
| `privacy.html` | Política de privacidad (la que piden Google Play y App Store) |
| `pomoc.html` | Preguntas frecuentes y contacto |
| `404.html` | Página de «no existe» |
| `tienda/` | Textos para copiar (`index.html` y `ficha.md`), respuestas a los cuestionarios, icono, gráfico destacado y capturas |
| `css/`, `fuentes/`, `img/` | Estilos, letras (Literata e Inter, licencia OFL) e imágenes |

Es HTML estático, sin dependencias ni compilación.

## Publicación

GitHub Pages publica sola la rama `main`, carpeta `/ (root)`: cada cambio que llega a `main` sale en la web en uno o dos minutos.

La app enlaza `https://aruxo02.github.io/bibliawebPL/privacy.html` (`PRIVACY_URL` en `app/config/apoyo.tsx`): el nombre del fichero y las mayúsculas de `bibliawebPL` no deben cambiar.

## Capturas

Hechas con la app en polaco (rama `claude/actualizar-4.4.4`), en su versión web, con Playwright: región **Polonia**, domingo **17 de enero de 2027** (II del Tiempo Ordinario), por la tarde, sin red.

| Carpeta | Tamaño | Ficheros |
| --- | --- | --- |
| `img/capturas/` | 430 × 932 (.webp) | las nueve |
| `tienda/google-play/capturas/` | 1080 × 1920 (.png) | las nueve (Google Play admite 8: deja fuera la última) |
| `tienda/app-store/iphone-6.9/` | 1290 × 2796 (.png) | las nueve |
| `tienda/app-store/ipad-13/` | 2064 × 2752 (.png) | las nueve |

Orden: `01-inicio`, `02-biblia` (Juan 1), `03-versiculo` (Jn 1,14), `04-laudes`, `05-lecturas`, `06-rosario`, `07-comparar` (Mt 4,18-22 y Mc 1,16-20), `08-mapa`, `09-utilidades`.

## Lo que no se anuncia

La app tiene oculto el Misal (`constants/hidden.ts`). «Świadectwa» y «Sugestie» salen desde la 4.4.4: están en la privacidad, la ayuda, la presentación y las respuestas de las tiendas.

El texto es la Biblia de Wujek (1923; deuterocanónicos de la edición de 1911), de dominio público. Las Horas llevan salmos y lecturas de esa Biblia y un enlace al texto oficial: la web no promete el texto oficial.

## Pendiente

- Vídeo del servicio en primer plano (campana del silencio) para Google Play, grabado con la app en polaco.
- Suscripciones `wsparcie_miesieczne_1`, `wsparcie_miesieczne_2` y `wsparcie_miesieczne_3` en las dos tiendas.
- Cuando la app esté publicada, cambiar en `index.html` los dos botones «Już wkrótce» por los enlaces (hay un comentario encima).
- **Revisión:** que un hablante nativo lea la web y la ficha.

Identificador de la app: `com.lopezotero.bibliajerozolimska`. Contacto: el que sale en el pie de la web.
