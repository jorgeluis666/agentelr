# La landing, para WordPress

`agentes-ia-whatsapp.html` es el contenido de la página de venta de los agentes de WhatsApp, lista
para pegar en WordPress. No es una página suelta: es un bloque que vive dentro del sitio, con la
cabecera y el pie que ya pone el Theme Builder de Divi.

## Por qué está hecha así

La página de Nexus (`limaretail.com/nexus/`) no usa módulos del constructor: es **un solo bloque de
HTML con su propio `<style>`**, con las reglas acotadas a esa página y clases cortas con prefijo
(`nx-`, `mx-`). Esta sigue la misma receta con el prefijo `ag-`, y además:

- Todo cuelga de `.ag-page`, así que ninguna regla puede escaparse al resto del sitio.
- Cada elemento lleva su propia clase (`ag-t1`, `ag-t2`, `ag-p`…) en vez de depender de la etiqueta,
  para ganarle a la tipografía de Divi sin necesitar el `page-id`, que no existe hasta crear la
  página. Si aun así algún texto sale con la fuente del tema, se antepone `body.page-id-NNN` a esa
  regla, que es lo que hace Nexus.
- No carga ninguna fuente: Divi ya sirve Open Sans en todo el sitio.

Las medidas salen de la propia página de Nexus, leídas de su hoja de estilos: contenido de 1200 px,
dos columnas con 70 px de hueco, titulares de sección a 46 px con peso 650, antetítulo de 12 px muy
espaciado, entrada de 18,5 px, botón azul `#2058d6` de radio 8.

## Cómo se pega

1. Páginas → Añadir nueva. Título: «Agentes IA para WhatsApp».
2. El enlace permanente: WordPress pasa el slug a minúsculas, así que `agentesIAwhatsapp` quedaría
   como `agentesiawhatsapp`. Conviene elegir a conciencia `agentes-ia-whatsapp`.
3. Usar el constructor de Divi → una sección, una fila, un módulo **Código**.
4. Pegar dentro el archivo completo, desde `<div class="ag-page">` hasta el `</div>` final.
5. En los ajustes de la sección y la fila, quitar el relleno y poner ancho completo: el bloque ya
   trae su propio ancho de 1200 px y su respiración vertical.
6. Publicar y mirarla en el móvil: las dos columnas del hero y las dos tarjetas de planes se apilan
   por debajo de 980 px.

## Decisiones que ya están tomadas

- **Sin tarifa publicada.** Los dos servicios se cotizan. En el sitio donde iría el precio va cómo
  se cobra cada uno —cuota mensual por número, o pago único de puesta en marcha— y la sección
  explica de qué depende el número, para que la ausencia de precio sea una razón y no un hueco.
  Cada tarjeta cierra con su botón «Pedir cotización».

## Lo que falta antes de enseñarla

- **El enlace al demo.** Cuando el agente de `agentelr.limaretail.com` conteste, el enlace
  «Probarlo por WhatsApp» del hero se cambia por el del demo. Está marcado con un comentario.
- **La página vieja.** `limaretail.com/desarrollo-chatbot-whatsapp/` vende configuración de ManyChat
  a S/ 550. Conviene redirigirla aquí o retirarla: compite con esta y ancla el precio abajo.
