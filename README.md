# Formularios de campañas Takami

Esta es la página pública de los formularios de captura de datos (nombre, celular y correo) de las campañas de Takami.

- **Enlace de una campaña:** `https://takamico.github.io/formularios-campanias/?c=<identificador>`. Puedes agregar `&utm_source=instagram` para saber de qué canal llegó cada persona.
- **Textos:** salen de la hoja maestra *Campañas formularios Takami (hoja maestra)* en Google Drive. Mercadeo la edita allí. No edites `campanas.json` a mano: el flujo de n8n **Flujo publicar campanas formularios v1.0** lo genera desde la hoja.
- **Envíos:** van al webhook de n8n **Flujo formularios campanas v4.0**, que los valida y los guarda en Neon (esquema `mercadeo`).
- **Logos de marca:** van en `logos/<marca>.png`, en blanco con fondo transparente y unos 50 px de alto. La clave es la misma de la columna "Marca" de la hoja.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | El formulario, con el diseño Takami. |
| `campanas.json` | Los textos de las campañas activas. Lo genera n8n. |
| `logos/` | Logo de Takami y logos de las marcas. |

Mantiene: Analítica Takami.
