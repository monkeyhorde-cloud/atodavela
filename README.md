# A toda vela · Guía interactiva de vela ligera y kitesurf (v. 3)

Juego educativo para aprender las maniobras fundamentales de la vela ligera y del kitesurf.
Cada tema tiene dos pasos: **teoría** (la maniobra explicada y animada, paso a paso) y **práctica** (simulador, ejercicio o cuestionario).

Es un solo archivo (`index.html`), sin dependencias ni instalación. Funciona en celular y en computadora.

## Vela ligera

| N.º | Tema | Práctica |
|---|---|---|
| 1 | Los rumbos y el viento | Poner el barco en cada rumbo sobre las dos amuras |
| 2 | Cazar y filar la vela | Regular la escota mientras el barco cambia de rumbo |
| 3 | De través a ceñida | Orzar de a poco pasando por cuatro boyas |
| 4 | Virar por avante | Llegar ciñendo en zigzag a una boya a barlovento |
| 5 | Popa y trasluchada | Bajar con el viento por la aleta trasluchando en cada boya |
| 6 | Las cinco claves | Circuito completo manejando también la orza |
| 7 | Frenar y tomar una boya | Detener el barco dentro del círculo de la boya |
| 8 | Hombre al agua | Volver y detenerse a sotavento de la persona |
| 9 | Adrizar tras un vuelco | Ordenar los pasos de la recuperación |
| 10 | Reglas de paso | Decidir qué barco debe maniobrar en seis situaciones |
| 11 | Las partes del barco | Tocar cada parte en el dibujo |
| 12 | Aparejar y botar | Ordenar los pasos |
| 13 | Leer el tiempo | Siete situaciones de viento, nubes y mapa |
| 14 a 17 | Ocho, as de guía, ballestrinque y cornamusa | Llevar la punta del cabo y decidir cada cruce |
| 18 | ¿Qué nudo uso? | Elegir el nudo para cada caso |

## Kitesurf

| N.º | Tema | Práctica |
|---|---|---|
| 1 | Elegir el lugar y el viento | Seis situaciones |
| 2 | La ventana de viento | Llevar el kite por el borde |
| 3 | Generar potencia | Volar en ochos |
| 4 | Señales con las manos | Reconocer seis señales |
| 5 | Remontar el kite | Ordenar los pasos |
| 6 | Arrastre con el cuerpo | Avanzar 60 m y parar |
| 7 | Salir con la tabla | Zambullir, navegar y parar |
| 8 | Seguridad y autorrescate | Ordenar los pasos |
| 9 | Reglas de paso en kite | Seis situaciones |

El progreso (estrellas) se guarda en el navegador de cada jugador.

## Controles

- **Timón:** botones ◀ ▶ o flechas ← → (giran la proa a babor o estribor del barco).
- **Escota:** botones Cazar / Filar o flechas ↑ ↓.
- **Orza:** botones ▲ ▼ o teclas W / S (solo en el módulo 6).
- **Kite:** ◀ ▶ giran el kite y ↓ aleja la barra.
- **R:** reiniciar el ejercicio.

En vela, el viento sopla siempre desde arriba de la pantalla. En kite, el navegante se ve de espaldas y el viento viene desde atrás de él.

## Publicación

El juego está publicado con GitHub Pages en <https://monkeyhorde-cloud.github.io/atodavela/>, desde el repositorio `monkeyhorde-cloud/atodavela`.

Para actualizarlo, reemplazar `index.html` y `README.md` en la rama principal. En uno o dos minutos se ve la versión nueva.

## Cómo modificarlo

Todo está en `index.html`, dentro de la etiqueta `<script>`:

- `MODULES`: textos de teoría, consejos y animaciones de cada tema.
- `PR`: reglas, recorridos, boyas y puntaje de cada práctica con simulador.
- `QUIZ`: situaciones de reglas de paso.
- `GLOS`: glosario.
- `VERSION`, `FIRMA`, `AVISO`: número de versión, pie de página y texto del aviso de responsabilidad.
- `KNOTS`: recorrido y cruces de cada nudo.
- `PARTS`: partes del barco.
- `Kite`, `KP`: modelo de vuelo del kite y sus cuatro ejercicios.
- `Boat`, `POLAR`, `BOPT`, `BIDEAL`: modelo físico simplificado (velocidad según el rumbo, ángulo ideal de vela y posición ideal de orza).

## Créditos y aviso

Material educativo independiente, inspirado en los contenidos de la *Beginners Guide to Dinghy Sailing* y de la *Beginners Guide to Kiteboarding* (ISAF). Los textos, dibujos y animaciones de este juego son propios; no incluye páginas ni imágenes de los libros, y no conviene subir los PDF al repositorio porque tienen derechos de autor.

No es una publicación oficial ni reemplaza un curso con instructor. El kitesurf se aprende con un instructor en una escuela reconocida. El simulador simplifica la física real: sirve para entender las maniobras, no para aprender a navegar sin práctica en el agua.

Antes de los ejercicios, el juego muestra un aviso de responsabilidad que hay que aceptar. Se pide una vez cada vez que se abre.

Realizado por fdd. · v. 3
