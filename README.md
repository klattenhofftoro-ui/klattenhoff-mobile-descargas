# Klattenhoff Mobile · descargas

Resúmenes de los hechos esenciales que lee la app Klattenhoff Mobile.

`resumir.mjs` revisa tres veces al día los hechos esenciales que 26 empresas chilenas comunican a la
[CMF](https://www.cmfchile.cl) y resume los nuevos con Gemini. Quedan en `resumenes/<TICKER>.json`,
indexados por el folio de la CMF.

**Los resúmenes los escribe una IA y pueden tener errores.** No son recomendaciones de inversión. El
documento oficial es el que publica la CMF.

- Las cifras llevan la cita textual de donde salen. Si la cita no está en el PDF, la cifra se descarta.
  `comprobada: null` significa que el texto del PDF no se puede leer (imagen o fuente codificada) y no se pudo comprobar.
- La clave de Gemini va en el secreto `GEMINI_API_KEY` del repositorio, nunca en el código.
