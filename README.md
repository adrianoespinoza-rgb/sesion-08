# sesion- 12/06

## Estados y Camara Web

*PASO 1*: Crear y definir variable de estado 
-Al principio de tu código debes crear una
variable que guarde en qué pantalla nos encontramos. Empezará en 0.

EJ: (let estado = 0; // 0 = Inicio, 1 = Experiencia, 2 = Final)

*PASO 2*: Configurar el lienzo 
-Creamos el lienzo de fondo  donde va a pasar todo 

EJ: function setup() {
    createCanvas(400, 400);
    textAlign(CENTER, CENTER);
     textSize(24);

*PASO 3*: Crear la estructura del estado 
- Aquí usamos un *switch* dependiendo del valor de la variable estado, el programa dibujará una cosa u otra.

EJ:  function draw() {
     background(220);
      switch (estado) {
    case 0:
      pantallaInicio();
      break;

 *PASO 4* programar visualmente cada estado 
-Ahora creamos las funciones que inventamos en el paso anterior. Cada una tendrá un diseño y un color diferente para que se note el cambio.

*PASO 5*: Usar TRANSLATE - PUSH Y POP En lugar de provocar situaciones matematicas complejas, uso de push y pop. Usamos Translate para mover el origen del mundo.

## WEBCAM
1. se debe crear una variable global que sirva para guardar la captura de video. Esta variable permitirá almacenar la imagen que viene desde la cámara web y usarla después dentro del programa.
2. en la función setup(), se activa la cámara utilizando el comando createCapture(VIDEO). Este comando hace que el navegador solicite permiso para usar la cámara del computador.
Después se define el tamaño del video con captura.size(x, y), indicando el ancho y el alto que tendrá la imagen capturada. También es importante usar captura.hide(), ya que por defecto p5.js
muestra el video aparte, debajo del lienzo, y con este comando se oculta para que solo aparezca dentro del canvas.
3. en la función draw(), se dibuja la imagen de la cámara en el lienzo usando image(). De esta forma, p5.js va tomando cada cuadro del video en tiempo real y lo va mostrando constantemente en la pantalla,
como si fuera una transmisión directa dentro del canvas.
