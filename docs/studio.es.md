# Guía del Studio

En Cordel Studio haces juegos e historias con bloques. Todo queda en tu navegador, y nada se envía a un servidor.

## Tu primer juego

1. Abre el [Studio](studio.html). El armadillo Tito ya está en el escenario, con algunos bloques.
2. Pulsa **Jugar**. Pulsa **Parar** cuando quieras cambiar algo.
3. Haz clic en un cajón de la izquierda, por ejemplo **Mover**, y arrastra un bloque al área de trabajo. Las tarjetas cuelgan una debajo de otra, como en un cordel.
4. Haz clic en el **+** redondo debajo del escenario y elige a alguien de la biblioteca. Cada actor tiene sus propios bloques.
5. Ponle nombre al proyecto, arriba. Se guarda en este navegador mientras trabajas.

El botón **Ejemplos** tiene 45 juegos completos. Abre uno, juega y cambia los números para ver qué pasa. Es la forma más rápida de aprender.

## El escenario

El centro del escenario es x 0, y 0. En la forma clásica, x va de -240 a 240 e y de -180 a 180.

- Arrastra un actor en el escenario para cambiar su lugar. El lugar, el tamaño y la dirección están en las casillas de abajo.
- Apunta a una tarjeta para **duplicar** o **borrar**, o haz clic en ella con el botón derecho. Arrastra una tarjeta sobre otra para cambiar el orden.
- El **+** redondo añade un actor, **+ Escena** crea una escena vacía, y el botón de abajo trae una imagen o una escena de la biblioteca. También puedes soltar imágenes de la computadora sobre los actores o las escenas.
- Arrastra la barra debajo del escenario para dar más espacio al escenario o a los actores. Dos clics la devuelven a su lugar.
- El ojo muestra u oculta al actor cuando empieza el juego.
- **Todas las escenas** dice en qué escenas aparece el actor.
- Haz clic en una escena para ver los bloques del propio escenario.
- El botón con **4:3** cambia la forma del escenario: 4:3, 16:9 (televisión), 9:16 (teléfono), 4:5 y cuadrado. Las escenas y los actores se adaptan.
- Los tres botones de al lado dejan el escenario grande, pequeño o minimizado, para dar más espacio a los bloques. Al jugar, vuelve.

## Bloques que empiezan cosas

Un programa necesita una tarjeta de borde redondo para empezar: cuando empiece el juego, cuando se pulse una tecla, cuando me hagan clic, cuando llegue un mensaje, cuando se abra una escena, cuando empiece como copia, o cuando algo sea verdadero. Un actor puede tener varias, y todas funcionan al mismo tiempo.

- Los **mensajes** hacen que los actores hablen entre sí: uno envía, todos los que escuchan empiezan.
- Las **copias** sirven para lo que viene en cantidad: gotas de lluvia, disparos, ladrillos.
- Las **variables** pueden ser de todos o solo de un actor, y cada una puede verse en el escenario como etiqueta, número grande, barra o control deslizante.
- **Mis bloques** son bloques que tú inventas, con sus propias entradas.

## Colores

Haz clic en el color de un bloque para elegir otro: el cuadrado tiene todos los tonos, una barra tiene los colores del arcoíris y la otra la opacidad. Hay colores listos, los últimos que usaste y, en algunos navegadores, un botón que toma un color de la pantalla.

También se puede escribir. Las cuatro cajas son rojo, verde, azul (0 a 255) y opacidad (0 a 1), y la línea de abajo acepta un código: `rgba(229, 72, 77, 0.5)`, `#e5484d` o un nombre como `tomato`.

Un color también puede venir de un bloque. En **Apariencia** hay tres: un color para guardar en una variable, un color mezclado con cuatro números y una parte de un color.

## El engranaje: si no, si y si no

El bloque **si** tiene un engranaje. Haz clic en él y se abre una ventana con las partes del bloque: los botones de abajo añaden **si no, si**, cuantos quieras, y **si no**. Arrastra una línea por los puntitos, o usa las flechas, para cambiar el orden en que se revisan las condiciones. La X quita una parte, y los bloques que estaban en ella siguen en el área de trabajo. "Si no" es siempre la última.

**mirar**, que compara un valor con varios casos, **intentar** y las fichas también tienen engranaje. Está además en el menú del bloque, con el botón derecho.

## Buscar bloques

`Ctrl` + `F` (`Cmd` + `F` en Mac) busca bloques en el área de trabajo, y no en la página. Escribe palabras del bloque, un nombre o un valor. `Enter` va al siguiente y `Shift` + `Enter` al anterior. Los bloques encontrados en otros actores aparecen debajo: haz clic en uno para ir allí.

## Menús: inicio, pausa y final

El cajón **Juego y menús** decide cómo empieza, espera y termina tu juego.

1. Abre la pestaña **Menús** y elige un conjunto listo, o empieza con una pantalla vacía. Hay 9 estilos y 11 tipos de pieza: títulos, botones, imágenes, deslizadores, interruptores, cuadrículas de niveles y más. Arrastra las piezas para poner cada una en su lugar.
2. Di cuándo aparece cada menú: antes del juego, en la pausa, al final, o solo cuando lo abra un bloque.
3. Cada botón hace algo por sí solo (empezar, seguir, volver a empezar, ir a otro menú, cerrar la app), o llama a tus bloques con **cuando usen [botón] en el menú**.

Los bloques de **empezar el juego**, **pausar**, **seguir**, **terminar** y **cerrar la app** funcionan en cualquier lugar, también en un actor que dibujaste como botón. Mientras el juego espera, los actores, los relojes y la música también esperan. Una página no puede cerrar la pestaña de quien la visita, así que en un sitio **cerrar la app** vuelve al primer menú. Las apps de computadora y de Android se cierran de verdad. El iPhone no deja que ninguna app se cierre sola.

El ejemplo **El caballero y el dragón** tiene menú de inicio, pausa, ajustes, ayuda y dos finales.

## Disfraces y escenarios

La segunda pestaña muestra los **Disfraces** del actor, o los **Escenarios** cuando hay una escena elegida. A la izquierda está la lista, con cuatro formas de añadir: **Biblioteca**, **Pintar**, **Subir** y **Foto** (de la cámara). A la derecha está el elegido: cambia su nombre, o haz clic en la imagen para elegir el centro de rotación, el punto alrededor del cual gira el actor.

**Editar en el pintor** abre el pintor, que trabaja punto por punto:

| Herramienta | Qué hace |
|---|---|
| Seleccionar (`S`) | Levanta una parte del dibujo para moverla, estirarla, girarla y copiarla. Con `Shift` eliges varias piezas sueltas y las alineas por los puntos negros |
| Pincel, borrador, línea, rectángulo, elipse, rellenar, cuentagotas (`B` `E` `L` `R` `O` `F` `I`) | Pintan con cualquier color, grosor y opacidad |
| Texto (`T`) | Textos con 44 fuentes para juegos, borde y sombra. Se pueden cambiar incluso después de cerrar el pintor |
| Máscara | Oculta partes del dibujo sin borrarlas |
| Área de contacto (`C`) | La parte del actor que cuenta como tocar: el dibujo, una caja, un círculo o un polígono |
| Puntos de imagen (`P`) | Puntos con nombre, como la punta de un cañón. El cajón Mover tiene bloques que van hasta ellos |

`Ctrl` con la rueda acerca la imagen, y la barra espaciadora la mueve. Las fuentes vienen de internet la primera vez que las usas.

**Editar formas** abre la sala de dibujo, donde todo está hecho de formas y nunca se ve borroso. Tiene herramientas para dibujar a mano, líneas, rectángulos, círculos, triángulos, estrellas y texto. Cada forma se puede mover, girar, estirar y pintar de nuevo después. También puedes poner una imagen de tu computadora. La crucecita es el punto alrededor del cual gira el actor. El zoom llega a 1600%: usa el control, `Ctrl` con la rueda o dos dedos, y mantén la barra espaciadora para mover el dibujo.

## Animaciones

Muchos actores de la biblioteca traen varios dibujos: los que tienen un número en la esquina se mueven cuando los señalas. Los disfraces **andar 1**, **andar 2**, **andar 3** son la animación **andar**. El bloque **poner la animación** (cajón **Apariencia**) los muestra uno tras otro, y puede estar dentro de un bucle. Pon nombres así a tus disfraces y también serán una animación.

## Sonidos y música

En **Sonidos** eliges entre 24 músicas y 75 efectos, grabas con el micrófono, abres un archivo, o inventas un efecto o una música entera. En un efecto, arrastra sobre la onda para elegir una parte y luego córtala o cámbiala: más rápido, más lento, eco, al revés, robot.

Una música tiene una **mesa de mezcla**: tempo, tono, el volumen y el instrumento de cada parte, y hasta las notas. El botón **Tocarla en el juego** pone los bloques por ti. Los bloques de música están en el cajón **Sonido**:

- **Tocar la música sin parar**, o hasta el final. Suena una a la vez, y el juego sigue.
- Parar, pausar y seguir. Cambia el volumen y la velocidad, o baja el volumen poco a poco.
- **Pulso de la música** dice en qué punto va la música, para bailes y juegos de ritmo. El ejemplo **Pista de baile** lo usa.

Activa la extensión **Música** para tocar tus propias notas, con 16 instrumentos y 13 percusiones a ritmo.

## Extensiones

El botón al final de los cajones abre las extensiones. Busca por el nombre o por lo que hacen y haz clic para activarlas o desactivarlas. Si desactivas una que está en uso, solo salen sus bloques: los cordeles se cierran y hay un botón para deshacer.

### Para juegos

[[extensions more]]

**Mundo 2D** tiene una sala propia, en el botón de arriba de su cajón: elige un bloque y pinta. El mapa puede ser mucho más grande que el escenario. Los bloques pueden ser suelo, agua, lava, muelles o escaleras, y cosas como monedas y llaves van encima. Cualquier actor también puede ser suelo: activa **Barrera** en su caja y los demás se detienen al tocarlo.

### 3D

[[extensions deep]]

Las cuatro tienen editores propios: el mundo, los personajes, los robots y la ciudad. Un personaje hecho o traído de un archivo `.glb` se convierte en un actor normal, así que todos los bloques funcionan con él. El escenario también puede ser vertical, horizontal o cuadrado en 3D. El juego necesita un aparato que dibuje en 3D, y casi todos los teléfonos y ordenadores lo hacen.

### Inteligencia artificial

[[extensions ai]]

**Inteligencia artificial que se queda contigo.** Las extensiones de IA están escritas en VelloScript, en las bibliotecas `learn`, `neural`, `vision`, `hearing`, `language` y `agents`, que también vienen con el lenguaje VelloScript. Funcionan dentro de tu navegador. Ninguna imagen, sonido o texto va a internet, y los juegos exportados funcionan sin ella.

Para entrenar una IA:

1. Activa la extensión **Entrenar una IA** y abre la pestaña **Entrenar IA**.
2. Elige imágenes, dibujos, sonidos o textos, y da un nombre a cada cosa que debe reconocer.
3. Pon ejemplos. Diez diferentes para cada nombre son un buen comienzo. Cambia la luz, el lugar y el tamaño.
4. Pulsa **Entrenar**, mira cómo sube la línea y pruébala allí mismo.
5. Pulsa **Usar en los bloques**.

Son redes pequeñas, hechas para aprender en segundos. Saben lo que les mostraste y nada más. Cuando se equivoquen, muestra más ejemplos de ese caso.

El navegador pregunta antes de usar la cámara o el micrófono. Se apagan cuando el juego se detiene.

Cinco ejemplos usan IA: **Duelo de hechizos**, **Bip aprende a conversar**, **El robot encuentra el camino**, **Pájaros que evolucionan** y **Burbujas con las manos**.

Para jugar con **Manos**, **Rostro** o **Contornos**, ponte en un lugar con luz, entre medio metro y dos metros de la cámara. **¿Quién es?** aprende con algunas fotos o algunas palabras. Es un juego: se equivoca, y una foto puede engañarla.

### Placas y aparatos

[[extensions board]]

Activa la extensión, usa el bloque **conectar** y juega. El navegador muestra la lista de puertos y tú eliges. Funciona en Chrome, en Edge y en el Studio instalado, en ordenadores. En Android, solo las que usan Bluetooth (BLE).

| Placa | Qué hacer una vez |
|---|---|
| Arduino | En el IDE de Arduino, abre **Archivo > Ejemplos > Firmata > StandardFirmata** y súbelo |
| micro:bit, ESP32, Pico | Pon [MicroPython](https://micropython.org/download/) en la placa. El juego envía el resto solo |
| LEGO SPIKE | Nada. Cierra antes la aplicación de LEGO |
| LEGO EV3 | Activa el Bluetooth del EV3 y vincúlalo con el ordenador |
| Raspberry Pi | Ejecuta [cordel-pi.velo](pi/cordel-pi.velo) en ella, como se explica abajo |
| Makey Makey | Nada |
| HC-05, HC-06 | Vincúlalo con el ordenador y sube un programa tuyo que lea el puerto serie |

Solo un programa usa el puerto cada vez: cierra el monitor serie del IDE de Arduino.

**Raspberry Pi.** Con [VelloScript](https://iagolirapasssos.github.io/velo-lang/) instalado en ella, ejecuta:

```text
velo run cordel-pi.velo network
```

Muestra una dirección y un código. Pon los dos en el bloque **conectar a la Raspberry**. Sin la palabra `network`, solo se conectan los juegos de la propia Raspberry. Una página de internet solo puede hablar con el mismo ordenador: para controlar la Raspberry desde otro, usa el Studio instalado o un juego exportado.

**Internet de las Cosas.** Los aparatos y juegos que escuchan el mismo tema reciben lo que se publica en él. El servidor público está abierto a todos: elige un tema que nadie adivinaría y nunca envíes contraseñas ni datos personales.

### Internet y datos

[[extensions net]]

La **IA de internet** necesita una clave tuya de OpenAI, Google Gemini, Groq, Anthropic u otro servicio que hable igual. El Studio la pide la primera vez y la guarda solo en este navegador. No va dentro del proyecto, del juego exportado ni de los bloques. Quien juegue tu juego usa su propia clave. El servicio cobra por el uso, así que mira antes los precios.

Las **Peticiones web** solo llegan a servicios que dejan que las páginas los usen (CORS). La **Criptografía** cierra textos de verdad, pero una contraseña escrita en los bloques la puede leer quien abra el proyecto.

Los **Anuncios** usan lo que ya hay en la página de CrazyGames o Poki, o la aplicación que muestra el juego. En el Studio, los anuncios son de mentira.

### App Inventor y Kodular

Exporta el juego como página web, ponlo en la aplicación y muéstralo en un **WebViewer**. Lo que el juego envía llega en el evento **WebViewStringChange**:

| El juego envía | La aplicación recibe |
|---|---|
| Un texto | El texto |
| Un evento con datos | `{"kind":"event","name":"...","data":...}` |
| Vibrar, notificar, abrir... | `{"kind":"act","act":"...","value":"..."}` |
| Una pregunta | `{"kind":"ask","id":1,"name":"...","data":...}` |

La aplicación habla con el juego con **WebViewer.RunJavaScript** o cambiando la **WebViewString**:

```js
cordelApp("puntos", 10)
cordelApp.answer(1, "sí")
```

El primero despierta el bloque **cuando la app mande el evento [puntos]**. El segundo responde a la pregunta con ese número. Por **WebViewString**, las mismas cosas son `{"name":"puntos","data":10}` y `{"answer":1,"value":"sí"}`.

### Tus extensiones

Puedes abrir un paquete de bloques hecho en el [Creador de bloques](maker.html) o escribir uno en VelloScript. La guía [Crear extensiones](extensions.html) muestra cómo, con un ejemplo completo.

## Ver el código

El panel con `<>` muestra el programa VelloScript del actor. Cambia el código y los bloques lo siguen.

```velo
actor.on_flag(async fn(me) {
  await me.say_for("Hello!", 2)
  for _ in 0..10 {
    me.move(10)
    await me.wait(0.1)
  }
})
```

## Crear una app

El botón **Crear app** arma el juego ahí mismo, en tu navegador:

| Tipo | Qué recibes |
|---|---|
| Página web | Un archivo HTML que abre en cualquier lugar |
| Sitio que se instala | Un .zip para GitHub Pages u otro hosting. Teléfono y computadora pueden instalarlo |
| Windows, Linux, Raspberry Pi, Mac | Un .zip con el programa. Extráelo y ábrelo |
| Android | Un .apk firmado con una clave tuya |
| iPhone y iPad | Un .ipa que firmas con tu cuenta de Apple |

- Los programas de computadora abren en una ventana del navegador que ya existe allí (Edge, Chrome, Chromium o Brave). Con otro navegador, el juego abre en una pestaña.
- No tienen firma de pago, así que el sistema avisa la primera vez. En Windows, elige **Más información** y **Ejecutar de todas formas**. En el Mac, ábrelo una vez y después elige **Abrir igualmente** en **Ajustes del Sistema > Privacidad y seguridad**.
- **Android:** guarda tu clave en un archivo. Una versión nueva de la app solo se acepta con la misma clave. Para Google Play hace falta un .aab, que el Studio no hace.
- **iPhone:** Apple no deja instalar una app sin firma. Fírmala con Xcode o Sideloadly, o usa **Sitio que se instala**, que no necesita firma.

## Guardar y compartir

- Los proyectos quedan en **Mis proyectos**, en este navegador. Borrar los datos del navegador los elimina.
- **Guardar en un archivo** hace un archivo `.cordel`. Envíaselo a alguien, y esa persona lo abre con **Abrir de un archivo**.
- En el menú de un actor guardas solo ese actor, para usarlo en otro proyecto.

## Instalar el Studio

El Studio también funciona sin internet, como programa para Windows, Mac, Linux y Raspberry Pi. Mira [cómo instalarlo](install.html).
