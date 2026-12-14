# ACTAS DE OBRA

PWA para redactar actas de obra desde el móvil o el ordenador: datos de obra, fotos, firmas y exportación a Word (.docx).

**Abrir la app:** https://chocarat.github.io/ACTAS/index.html

## Qué hace
- Gestiona obras (expedientes) y sus actas numeradas.
- Adjunta fotos desde la cámara o la galería.
- Exporta cada acta a .docx y la guarda en la carpeta compartida.
- Funciona sin conexión una vez instalada.
- Sincroniza con una carpeta (OneDrive / Intercambio) para trabajar en móvil y ordenador.

## Instalación
En Chrome, abre la dirección y pulsa **Instalar** en la barra de direcciones (ordenador) o **Añadir a pantalla de inicio** (móvil).

## Archivos
| Archivo | Función |
|---|---|
| `index.html` | La app completa |
| `sw.js` | Funcionamiento sin conexión |
| `manifest.json` | Datos de instalación e iconos |
| `guia.pdf` | Guía de uso (botón ? de la app) |

## Copias de seguridad
- La copia automática guarda solo ajustes y lista de obras.
- **Exportar JSON** genera una copia completa.
- Los datos se guardan en el navegador; no se suben a ningún servidor.

## Historial de versiones
### v2.0
- Registro y ajustes ligeros.
- Datos de cada expediente cargados al abrirlo y guardados por separado.
- Intercambio con un JSON por expediente.
- Fotos no asignadas a fichas descartadas al cerrar la ráfaga (los originales quedan en la carpeta).

### v1.x
- Versiones iniciales (sin documentar).
