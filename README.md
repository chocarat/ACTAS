# ACTAS DE OBRA

PWA para redactar actas de obra desde el móvil o el ordenador: datos de obra, fotos, firmas y exportación a Word (.docx).

**Abrir la app:** https://chocarat.github.io/ACTAS/index.html

## Qué hace
- Gestiona obras (expedientes) y sus actas numeradas.
- Adjunta fotos desde la cámara o la galería.
- Exporta cada acta a .docx y la guarda en la carpeta compartida.
- Funciona sin conexión una vez instalada.
- Sincroniza con una carpeta (OneDrive / Intercambio) para trabajar en móvil y ordenador.

## Cómo funciona

### Sin servidor
No hay cuenta ni servidor propio. La app se descarga desde GitHub Pages y todos los datos se guardan en el navegador del dispositivo (IndexedDB). Lo que escribes no se sube a ningún sitio salvo a la carpeta que tú elijas.

### Obras y actas
Una **obra** (expediente) reúne los datos comunes: promotor, dirección facultativa, contratista, logos y formato. Cada **acta** pertenece a una obra, lleva su número correlativo y contiene fecha, asistentes, observaciones, fotos y firmas. La app mantiene un contador por obra para numerar las actas.

### Carga ligera
La lista de obras y actas es solo un índice. Los datos completos de cada acta se cargan al abrirla y se guardan por separado. Así la app arranca rápido aunque haya muchas actas con fotos.

### Carpeta de guardado
En Ajustes se elige una carpeta, normalmente dentro de OneDrive. Ahí la app escribe:
- Las actas exportadas en .docx, opcionalmente en una subcarpeta por expediente.
- Las fotos originales, organizadas por expediente y acta. En la app se guardan versiones reducidas; el original queda en la carpeta.
- La copia automática (`actas-autocopia.json`).

### Tres tipos de copia
| Copia | Contenido | Para qué sirve |
|---|---|---|
| Copia automática | Ajustes y lista de obras y actas | Recuperar la estructura |
| Exportar JSON | Copia completa, con todos los datos | Copia de seguridad total |
| Intercambio | Un JSON por expediente (`obra-….json`) con la obra y sus actas | Pasar el trabajo entre dispositivos |

### Trabajar en varios dispositivos
La carpeta Intercambio es el punto de encuentro. Con **Sincronizar con la carpeta** la app lee los archivos `obra-….json` y trae las obras y actas nuevas o actualizadas. Cada dispositivo conserva su propia copia local, y el servicio de sincronización de archivos (OneDrive, FolderSync) se encarga de mover los JSON entre ellos.

### Fotos
Las fotos se toman en ráfaga y se asignan a las fichas del acta. Las que no se asignan se descartan de la app al cerrar la ráfaga, pero los originales permanecen en la carpeta compartida.

## Instalación
En Chrome, abre la dirección y pulsa **Instalar** en la barra de direcciones (ordenador) o **Añadir a pantalla de inicio** (móvil).

## Archivos
| Archivo | Función |
|---|---|
| `index.html` | La app completa |
| `sw.js` | Funcionamiento sin conexión |
| `manifest.json` | Datos de instalación e iconos |
| `guia.pdf` | Guía de uso (botón ? de la app) |

## Historial de versiones
### v2.0
- Registro y ajustes ligeros.
- Datos de cada expediente cargados al abrirlo y guardados por separado.
- Intercambio con un JSON por expediente.
- Fotos no asignadas a fichas descartadas al cerrar la ráfaga (los originales quedan en la carpeta).

### v1.x
- Versiones iniciales (sin documentar).
