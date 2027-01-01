# Temporada 7 — pantalla de alineación guardada

Nota de Rafa (2027-01-01): la pantalla de alineación horizontal estilo
PC Fútbol 7 que se metió el 2026-12-31 en SCE-Futbol y SCE-FUTBOL-3
pertenece a la **temporada 7**, no a la 3. Se guarda para cuando se haga
la temporada 7; en temporada 3 la alineación es la de PC Fútbol 3.0
(cabecera verde Liga Manager, tabla VE RE AG CA EN ME DEM, campo a
cuadros con dorsal y zona del seleccionado, ficha con barras).

## Dónde está guardada

- Prueba aprobada por Rafa: `~/workspace/sce-futbol/prueba-alineacion-horizontal/minicampo16.html`
  (y `index.html` de esa carpeta, con versiones intermedias minicampo*.html).
- Implementación viva en este repo (SCE-Futbol, temporadas 1-2): función
  `renderAlineacion` con clases `lh-*` en `index.html`.

## Cómo es (aprobada por Rafa el 2026-12-31)

- Horizontal; tabla blanca Nº, JUGADOR, EN VE RE AG CA ME EF MO, ROL, DEM;
  titulares, convocados y no convocados; filas por demarcación.
- ROL = minicampo SVG pequeñito 28×18 con punto rojo en la demarcación
  real; columna ajustada al minicampo, sin alargar.
- Derecha alineada con la tabla: PARÁMETROS / CALIFICACIÓN, MEDIA EQUIPO
  con estrellas y sistema, campo verde con el seleccionado en blanco
  donde está colocado, botones negros ENTRENAMIENTO, LESIONADOS,
  ESTADÍSTICAS, AUTOMÁTICA, VOLVER.
- Sin cuadrados PORTERO/PASE/REGATE/REMATE/ENTRADAS/TIRO.
- Sin mensajitos al pulsar jugadores. Scroll de toda la pantalla junta,
  dedo pulsado arriba/abajo directo, sin menú de copiar.
- Gráficos propios, sin copiar los del original.

Al construir la temporada 7, reutilizar esta pantalla tal cual.
