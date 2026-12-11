# Bitácora rápida

Una sola página que escribe la pestaña del mes en el Excel de la bitácora de
combustible y kilometraje: contestas cinco preguntas, das *Generar* y baja el
`.xlsx` con el mes ya puesto.

**[Abrir la herramienta](https://attrapi.github.io/bitacora-mitsubishi/)** · o descarga
`index.html` y ábrelo con doble clic: funciona igual, sin servidor.

## Cómo se usa

1. **Abre la página.** Trae dentro una **plantilla en blanco**: el formato
   completo —encabezados, fórmulas, bordes, configuración de impresión— sin
   ningún dato.
2. **Carga tu libro una vez.** En *El libro → Usar otro archivo…* eliges tu Excel
   real. De ahí en adelante la página arranca con el tuyo: queda guardado en tu
   navegador y **nunca sale de tu computadora**.
3. **Contesta las cinco preguntas:** de qué mes es, en qué días hubo carga,
   cuánto costó y cuántos litros fueron, en qué kilometraje venía y en cuánto
   cerró el mes.
4. **Generar.** Acomoda el mes, lo muestra en un calendario y descarga el Excel.
   Cualquier día se corrige con un clic y se vuelve a bajar.

La pestaña nueva se escribe **clonando una pestaña existente**, así que conserva
logos, firmas, bordes, tipografías y la configuración de impresión, y deja las
fórmulas vivas. **Nada se sobrescribe:** baja un archivo nuevo a Descargas.

## Cómo reparte los kilómetros

1. Los kilómetros del mes (`KM final − KM anterior`) se parten en partes
   iguales, una por cada carga.
2. Si la carga cayó en **sábado o domingo**, ese día lleva solo **10 km** y los
   viajes se van al **lunes siguiente**.
3. Dentro de su cuota entran los viajes que quepan: primero el largo (440 km),
   luego el corto (80 km). **Un solo viaje por día**: el siguiente se va al día
   hábil que sigue, antes de la carga que viene.
4. Lo que sobra de una cuota **se guarda y pasa a la siguiente**.
5. Lo que quede al final se pone en **un solo día**: el último hábil del mes que
   no lleve viaje, como kilómetros sueltos.

El acomodo siempre cierra exacto en el kilometraje del tacómetro; si lo editas a
mano y deja de cuadrar, la página lo avisa.

## El historial

Arriba a la derecha, **Historial**: cada mes que generas queda ahí con su Excel
completo, para consultarlo o volver a descargarlo. Vive en IndexedDB, en ese
navegador y esa computadora. **El Excel que descargas es el respaldo de verdad.**

## Privacidad

- La página **no manda nada a ningún servidor**. Todo pasa dentro de tu
  navegador: tu Excel se lee ahí y el archivo nuevo se escribe ahí.
- Lo único que se descarga de internet es la librería que abre los `.xlsx`
  ([JSZip](https://stuk.github.io/jszip/), desde un CDN) y las tipografías.
  Después de la primera vez funciona sin conexión.
- Este repositorio **no contiene ningún dato real**: ni nombres, ni cargos, ni
  placas, ni kilometrajes, ni montos. La plantilla incrustada
  (`plantilla-bitacora.xlsx`) está vacía a propósito.
- **El número de la tarjeta de combustible no está en la herramienta a
  propósito:** es un dato de medio de pago y no debe quedar en una página
  compartible.

## Archivos

| Archivo | Para qué |
|---|---|
| `index.html` | La herramienta. Un solo archivo, con la plantilla en blanco dentro. |
| `plantilla-bitacora.xlsx` | La plantilla suelta, por si la quieres abrir en Excel. Dos pestañas: 30 y 31 días. |

Se armó con los scripts `hacer_plantilla.py` (saca la plantilla en blanco a
partir de un libro real) y `hacer_publico.py` (incrusta la plantilla en la
página y se niega a escribirla si detecta un dato que no debería salir).
