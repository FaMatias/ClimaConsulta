# ClimaConsulta

Consulta del tiempo de cualquier ciudad, sin registro y sin claves. La primera versión la hice siguiendo un tutorial (https://youtu.be/yT_wBSQ9EIs); la actual la reescribí para no depender de ninguna llave API.

**Probalo acá:** https://famatias.github.io/ClimaConsulta/

## Qué hace

- Buscás una ciudad por nombre (Córdoba, Bilbao, Buenos Aires…) o usás el botón de ubicación para que tome la tuya.
- Muestra el tiempo actual con sensación térmica, humedad, viento y su dirección.
- Pronóstico por horas para las próximas 24 horas y resumen de los próximos 7 días.

Los datos vienen de Open-Meteo, que no pide registro ni llave, así que la página funciona para cualquiera que entre, sin cuentas de por medio.

## Tecnologías

La versión actual vive entera en `index.html`: HTML, CSS y JavaScript puro, con `fetch` a las APIs de geocodificación y pronóstico de Open-Meteo. En el repo quedan `js/script.js` y `css/style.css` de la versión del tutorial, que ya no se cargan; los dejo como historia del proyecto.

## Estado

En uso. Si Open-Meteo no encuentra la ciudad o no responde, la página avisa en vez de quedarse cargando para siempre.
