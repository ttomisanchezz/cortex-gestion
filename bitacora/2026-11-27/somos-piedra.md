## CIERRE — somos-piedra — 27/11 00:50
Hecho:
- Campaña nueva **RENOVACIONES** (Interacción, ABO, id 120251462885220411) publicada ~00:45 con 5 conjuntos a $2.000/día ($10.000/día): RENOV 27b Albañil, 27c La lista, 27d Sin hormigonera, 27e Principiante, 13b Marcas de ruedas. Un anuncio por conjunto con su video y el texto del REVISAR, CTA WhatsApp.
- Conjuntos: destino manual solo WhatsApp (+54 9 299 459-0936), «Maximizar conversaciones», volumen más alto, respuestas de IA de Meta apagadas, sin compartir el 20 % de presupuesto, edad 18+, ubicaciones Advantage+. Lugares copiados de ESCALA L1-R1: Ciudad de Neuquén +40 km, General Roca +17 km, Rincón de los Sauces +17 km, Añelo +17 km (la ESCALA usa pines de +15 km; el mínimo para ciudades es 17).
- Anuncios: sin contenido multimedia relacionado (Meta había metido 10 videos de otros anuncios solo; se sacaron), sin generación de contenido IA ni mejoras de texto/retoques; quedan las mejoras por defecto de la cuenta (sticker CTA, comentarios, etc.).
- Videos re-codificados a ~3,4 MB (la subida por Chrome tiene tope de 3,8 MB): `reels\renovaciones-2026-11-25\<carpeta>\RENOV-<id>.mp4`. Originales intactos.
- Los 17 borradores viejos NO se tocaron (se publicó solo la campaña nueva).
- Quedó programado un chequeo a las 07:30 que mira entrega y gasto y le manda la notificación a Tomás.
Decisiones:
- Ninguna nueva (todo estaba aprobado el 26/11 23:58).
Pendientes nuevos:
- [ ] Revisar a las 07:30 que los 5 de RENOVACIONES salieron de revisión y gastan — Claude (programado)
- [ ] El que baje de $800/chat pasa a la ESCALA — Claude/Tomás
Pendientes cerrados:
- Subir las 5 renovaciones (RENOVACIONES, $2.000 × 5)
Aprendizajes:
- Ads Manager: el botón «Subir» abre el selector nativo de archivos. Para subir desde Claude, interceptar `HTMLInputElement.prototype.click` (los input file se agregan al DOM con aria-label) y usar file_upload con el archivo staged en /mnt/user-data/uploads; tope 3,8 MB por subida → re-codificar a ~1.3 Mbps.
- Al elegir un video, Meta agrega solo «Contenido multimedia relacionado» (10 videos de otras campañas): hay que borrarlo con el tacho en cada anuncio.
- El conector de Meta no ve la cuenta act_1945796639629607 (da «Ad account not found»): Somos Piedra se maneja por Chrome.
- El shell del dispositivo no deja procesos en segundo plano entre llamadas y el $HOME está lleno: comprimir en el contenedor.
Próximo paso: leer el chequeo de las 07:30 y mover a la ESCALA lo que dé < $800/chat — Modelo: —
Cambia una regla de plata o del método: no
