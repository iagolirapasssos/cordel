# Guía del Studio

En Cordel Studio haces juegos e historias con bloques. Todo queda en tu navegador, y nada se envía a un servidor.

## Tu primer juego

1. Abre el [Studio](studio.html). El armadillo Tito ya está en el escenario, con algunos bloques.
2. Pulsa **Jugar**. Pulsa **Parar** cuando quieras cambiar algo.
3. Haz clic en un cajón de la izquierda, por ejemplo **Mover**, y arrastra un bloque al área de trabajo. Las tarjetas cuelgan una debajo de otra, como en un cordel.
4. Haz clic en **Añadir un actor** y elige a alguien de la biblioteca. Cada actor tiene sus propios bloques.
5. Ponle nombre al proyecto, arriba. Se guarda en este navegador mientras trabajas.

El botón **Ejemplos** tiene 40 juegos completos. Abre uno, juega y cambia los números para ver qué pasa. Es la forma más rápida de aprender.

## El escenario

El centro del escenario es x 0, y 0. En la forma clásica, x va de -240 a 240 e y de -180 a 180.

- Arrastra un actor en el escenario para cambiar su lugar. El lugar, el tamaño y la dirección están en las casillas de abajo.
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

## Dibujos

Cada actor tiene disfraces, y cada escena es un dibujo. En **Dibujos** hay herramientas para dibujar a mano, líneas, rectángulos, círculos, triángulos, estrellas y texto. Cada forma se puede mover, girar, estirar y pintar de nuevo después. También puedes poner una imagen de tu computadora. La crucecita es el punto alrededor del cual gira el actor.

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

El botón al final de los cajones activa y desactiva extensiones:

| Extensión | Qué da |
|---|---|
| Lápiz | Los actores trazan por donde pasan y estampan copias de sí mismos |
| Música | Notas, percusión y melodías enteras |
| Gravedad | Caer, saltar, suelo firme, paredes y rebotar |
| Cámara | Mundos más grandes que la pantalla, acercar y temblar |
| Voz y teléfono | Habla en voz alta, oye el ruido del lugar, vibra |
| Memoria | Guarda récords para la próxima vez que alguien juegue |
| Aprender con ejemplos | Un pequeño clasificador: muestra ejemplos y pregunta a qué se parece algo |

También puedes abrir un paquete de bloques hecho en el [Creador de bloques](maker.html).

## Ver el código

El panel con `<>` muestra el programa Velo del actor. Cambia el código y los bloques lo siguen.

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
