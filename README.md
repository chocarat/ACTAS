# ACTAS DE OBRA

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

PWA para redactar actas de obra desde el móvil o el ordenador: datos de obra, fotos, firmas y exportación a Word (.docx).

**Abrir la app:** https://chocarat.github.io/ACTAS/index.html

## Qué hace
- Gestiona obras (expedientes) y sus actas numeradas.
- Registra los asistentes y permite elegir varios firmantes en el pie del acta, cada uno con su cargo.
- Adjunta fotos desde la cámara o la galería.
- Permite marcar las fotos (mano alzada, flecha, círculo, recuadro) y hacer ráfagas de fotos.
- Lleva el seguimiento de las órdenes de todas las actas: recordatorio de las pendientes en cada acta nueva y hoja de órdenes con casilla de ejecutada.
- Muestra una vista previa en pantalla del acta antes de generar el Word.
- Exporta cada acta a .docx y la guarda en la carpeta compartida.
- Funciona sin conexión una vez instalada. Solo la generación del Word (acta u hoja de órdenes) y la vista previa necesitan internet, para cargar las librerías.
- Sincroniza con una carpeta (OneDrive / Intercambio) para trabajar en móvil y ordenador.

## Cómo funciona

### Sin servidor
No hay cuenta ni servidor propio. La app se descarga desde GitHub Pages y todos los datos se guardan en el navegador del dispositivo (IndexedDB). Lo que escribes no se sube a ningún sitio salvo a la carpeta que tú elijas. Es independiente del resto de apps de la suite, aunque comparten dominio.

### Obras y actas
Una **obra** (expediente) reúne los datos comunes: promotor, dirección facultativa, contratista, logos y formato. Cada **acta** pertenece a una obra, lleva su número correlativo y contiene fecha, asistentes, firmantes, observaciones, órdenes, fotos y firmas. La app mantiene un contador por obra para numerar las actas.

### Vista previa
El botón **Vista previa** genera el Word del acta y lo muestra en pantalla, a ancho completo y con zoom, sin guardar ni descargar nada. Desde la vista previa se puede cerrar o generar el Word. Es una representación aproximada: el aspecto exacto es el del archivo .docx abierto en Word.

### Carga ligera
La lista de obras y actas es solo un índice. Los datos completos de cada acta se cargan al abrirla y se guardan por separado. Así la app arranca rápido aunque haya muchas actas con fotos.

### Firmantes
Junto a cada asistente hay una casilla **firma**. Marcarla marca también «asiste». El pie del Word muestra primero al firmante de Ajustes, con su cargo tomado de la lista de asistentes (se busca por nombre, sin distinguir mayúsculas ni tildes), y después a los demás firmantes en dos columnas. La tabla de asistentes del Word no incluye columna de firma. La última orden va unida a la fecha y a la firma para que la firma no quede sola en una página.

### Órdenes y hoja de órdenes
Cada orden guarda su estado (pendiente o ejecutada, con fecha y, si procede, el acta en que se comprobó).
- En cada acta nueva aparece el cuadro **Órdenes de actas anteriores** para marcar las ejecutadas en la visita.
- La tarjeta **Hoja de órdenes** de la obra lista todas las órdenes con su referencia (acta, fecha y número) y permite marcarlas en cualquier momento.
- Inicio muestra cuántas órdenes tiene pendientes cada obra.
- **Generar hoja de órdenes (Word)** crea `Ordenes_EXPEDIENTE.docx` con una tabla de seguimiento (`[   ]` pendiente, `[ X ]` ejecutada con su fecha).
- Opcional (Ajustes → Formato del Word): incluir en el acta, después de «Órdenes y determinaciones», el apartado **Órdenes de actas anteriores**, con una tabla de las pendientes y de las ejecutadas en esa visita. Las ejecutadas dejan de aparecer en las actas siguientes.

La lista de actas guarda también el texto y el estado de las órdenes, de modo que la hoja se muestra sin abrir cada acta. Las actas anteriores a la versión 2.1 se convierten solas al formato nuevo.

### Fotos
Las fotos se reducen para que la app y el Word no pesen demasiado. Con una carpeta de guardado elegida, los originales a resolución completa se guardan en la carpeta del expediente, en una subcarpeta por acta (`Acta_001`, `Acta_002`…). Las fotos de una ráfaga que no se asignan a ninguna ficha se descartan de la app al cerrarla, pero los originales permanecen en la carpeta.

### Carpeta de guardado
En Ajustes se elige una carpeta, normalmente dentro de OneDrive. La app escribe en ella:
- Las actas exportadas en .docx, opcionalmente en una subcarpeta por expediente.
- Los originales de las fotos.
- La copia automática (`actas-autocopia.json`).
- La carpeta `Intercambio`, con un JSON por obra.

Si en ese momento no hay permiso para escribir, las fotos quedan pendientes dentro de la app y se vuelcan con **Guardar ahora**.

### Tres tipos de copia
| Copia | Contenido | Para qué sirve |
|---|---|---|
| Copia automática | Ajustes y lista de obras y actas | Recuperar la estructura |
| Exportar JSON | Copia completa, con todos los datos | Copia de seguridad total |
| Intercambio | Un JSON por obra (`obra-….json`) con la obra y sus actas | Pasar el trabajo entre dispositivos |

### Trabajar en varios dispositivos
La carpeta Intercambio es el punto de encuentro. Con **Sincronizar con la carpeta** la app lee los archivos `obra-….json` y trae las obras y actas nuevas o actualizadas. Cada dispositivo conserva su propia copia local, y el servicio de sincronización de archivos (OneDrive, FolderSync) se encarga de mover los JSON entre ellos.

## Instalación
En Chrome, abre la dirección y pulsa **Instalar** en la barra de direcciones (ordenador) o **Añadir a pantalla de inicio** (móvil).

## Archivos
| Archivo | Función |
|---|---|
| `index.html` | La app completa |
| `sw.js` | Funcionamiento sin conexión |
| `manifest.json` | Datos de instalación e iconos |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Iconos |
| `guia.pdf` | Guía de uso (botón ? de la app) |

## Historial de versiones
### v2.3 (17/12/2026)
- El apartado opcional de órdenes de actas anteriores pasa a ir después de «Órdenes y determinaciones» y se llama «Órdenes de actas anteriores». Incluye las pendientes y las ejecutadas en esa visita.

### v2.2 (17/12/2026)
- Vista previa en pantalla del acta antes de generar el Word.

### v2.1 (15/12/2026)
- Varios firmantes por acta (casilla «firma» en cada asistente), en dos columnas en el pie del Word.
- El cargo del firmante de Ajustes se toma de la lista de asistentes.
- La firma ya no queda sola en una página: la última orden va unida a la fecha y a la firma.
- Seguimiento de órdenes: casilla de ejecutada, cuadro de órdenes anteriores en cada acta, tarjeta «Hoja de órdenes» en la obra, aviso de pendientes en Inicio y Word de la hoja de órdenes.
- Opción en Ajustes para incluir el seguimiento de órdenes anteriores en el Word del acta.
- Las órdenes pasan de texto simple a objetos con identificador y estado (migración automática).

### v2.0
- Registro y ajustes ligeros.
- Datos de cada expediente cargados al abrirlo y guardados por separado.
- Intercambio con un JSON por expediente.
- Fotos no asignadas a fichas descartadas al cerrar la ráfaga (los originales quedan en la carpeta).

### v1.x
- Versiones iniciales (sin documentar).

## Autor y licencia
© 2026 Javier Peña Alcalde. Licencia MIT.
Usa [docx](https://github.com/dolanmiu/docx) (MIT) para generar el Word y [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) (Apache-2.0) para la vista previa.
