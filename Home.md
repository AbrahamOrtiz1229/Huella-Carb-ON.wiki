¡Bienvenido al wiki de Huella-Carb-ON!
Aquí se podrán observar todos los códigos empleados para solucionar la problemática establecida por **T-Systems.**
### Integrantes:
* Abraham Ortiz Castro
* Jesús Alejandro Gómez Bautista
* Alan Iván Flores Juárez
* Ulises Hernández Hernández

## Problemática.
Se debe crear una solución que permita medir la huella de carbono de los dispositivos electrónicos que usamos de manera regular
en nuestro día a día.
Esperamos contar con un parámetro máximo por día que nos sirva de medida para compararlo con los consumos que mediremos, es deseable que la solución pudiera enviar la información más relevante por los medios digitales más comúnmente usados.
Para transformar los datos en información y la información en conocimiento, sería importante tener reportes que nos ayuden a tomar decisiones y conocer tendencias.

## Herramientas utilizadas.

Las herramientas físicas y digitales empleadas para dar nuestro enfoque de solución ante la problemática fueron: Arduino, python, MIT app Inventor y QT designer para el apartado digital / virtual, y protoboard, leds y resitencias para la simulación física de nuestro sistema / app.


## Explicación de la solución.

Después de analizar la problemática, el equipo llegó a la conclusión de que la única manera de calcular la huella de carbono de manera real era teniendo un sensor para calcular la corriente en cada electrodoméstico o dispositivo electrónico, ya sea de una casa, de una empresa, un parque, cualquier lugar. En donde todas estas corrientes serán mandadas a un microcontrolador y el microcontrolador hará los cálculos necesarios para obtener el consumo eléctrico de todos los electrónicos a una base de datos. 
Lo que se requiere en la base de datos (para la información de usuario y sus lecturas) son varias tablas, en la primera se tendrá toda la información del administrador, en este caso de T-systems, en otra tabla se tendrá la información de la casa, empresa, etcétera, y en otra se tendrán los datos de todos los electrónicos, de esta manera se conectaran de una manera específica para que las personas puedan ver la huella de carbono de su respectiva casa o empresa solamente. Pero el administrador tendrá acceso a las huellas de carbono de todos los usuarios para que tenga el promedio y el reporte de como es la tendencia de las huellas de carbono en diferentes partes. Ahora, para que los usuarios puedan ver toda la información, tendrán que usar una aplicación, ya sea en el celular, en laptop, página web, etcétera, este entorno tendrá que estar conectado a la base de datos donde se subirá ese tipo de información particular.

![image](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/assets/114626804/bc12fea2-025d-47ea-a1e0-25e3790d8baf)
_Imagen. Esquema de los elementos que convergen en la solución_



![Diagrama ER de base de datos](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/assets/127231224/1e4d7319-b173-46cc-bfea-b1d2ed8a2b33)
_Imagen. Diagrama Entidad-Relación de la base de datos_


## Prototipo de la solución.

Con el tiempo tan limitado, el equipo optó por utilizar herramientas sencillas, pero funcionales para plantear y demostrar la viabilidad de la propuesta de solución planteada, a continuación, se explica a grandes rasgos algunos elementos característicos que conformaron nuestro proyecto.

### Control remoto de electrodomésticos (PARTE FÍSICA)
Lo que se utilizó para poder resolver la parte del microcontrolador (en este caso utilizamos un ESP32) fueron leds, estos leds estarán haciendo la simulación de los dispositivos electrónicos conectados a la red eléctrica monitoreada por IoT. El microcontrolador tiene la función de monitorear si está encendido o no el electrodoméstico, representado en esta simulación como un LED, cuando este dispositivo está encendido (Representado como un led "prendido"), sumará el voltaje utilizado (valor dado en un circuito más complejo por sensores especializados) para lo cual tomará el dato anterior de este brindado de la lectura del mismo electrodoméstico y previamente enviado por él al microcontrolador para ser subido a la base de dato en la base de datos y sumando el voltaje leído en ese momento actualizando la información de la base de datos en ese momento. Puede checar el [código utilizado en arduino.](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/blob/main/baseDatosElectr_nicos.ino).

![image](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/assets/114626804/b9ad3464-fd16-401e-a68a-c2dd42389fe5)
_Imagen. Protoboard con leds simulando electrodomésticos_

### Python para el cálculo del consumo
Lo que se ha hecho en esta parte del proyecto, es que, cuando es ejecutado el código, este va a detectar el voltaje que está consumiendo la laptop en ese momento y haciendo uso de una fórmula (explicada en la sección previa) calculará la huella de carbono que está emitiendo la misma laptop. De la misma manera va a leer todos los datos de la base de datos (tomando en cuenta también los que sube el microcontrolador) para poder calcular sus huellas de carbono y el promedio de la huella de carbono general o total (conjunto de las huellas de carbono de cada dispositivo). 
De la misma manera, dada la información rescatada de la red, una huella de carbono "ideal" ("ideal" por el mínimo impacto que esta genera), debe de ser menor a 60 gr de CO2 por personas, con base a ello, una función adicional en el código, permite a partir de este dato ver el tipo de huella del usuario y determinar el tipo de usuario con existiendo tres posibles estados o usuarios: Huella de carbono baja, media o alta. Puede checar el [código utilizado en python](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/blob/main/baseDatos.py).


![image](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/assets/114626804/bc0d9c53-3d5b-4325-87d2-1585255a0eae)
_Imagen. Base de datos y sus entradas_

### App de escritorio
Como parte del desarrollo de la propuesta se decidió crear una [interfaz gráfica](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/blob/main/App%20Escritorio/Interfaz_Escritorio.py) para escritorio que permita acceder a los datos de consumo, factor de emisión, huella de carbono, así como su promedio diario de un usuario en particular. Para esto se utilizó la herramienta de QT Designer aunado de las librerías correspondientes para su funcionamiento con la base de datos Firebase y así poder actualizar el contenido dentro de la misma.

Interfaz gráfica realizada:

![image](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/assets/127231224/274a8548-2a19-476f-b01a-87bec300f6f9)

### App móvil

Dada la limitante del tiempo contrastante con la practicidad del desarrollo en el entorno, se optó por emplear MIT App Inventor en conjunto de Firebase para desarrollar y entregar un prototipo funcional con los elementos solicitados. Nuestra app consta de varias opciones en su interior partiendo de 3 secciones iniciales principales: _General Manager_, _Desktop Manager_ y _Control Remoto (ON / OFF)_.

![Carb_ON_FT_app](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/assets/114626804/b93f092b-1627-41e7-a6c1-f288ae91fce5)
_Imagen. Algunas de las pantallas y funciones de la app_


**_General Manager_** permite al usuario acceder al consumo de cada dispositivo vinculado al microcontrolador y Firebase, reflejándose así en la app, así mismo, permite conocer la huella de carbono de cada uno de estos dispositivos (el resultado de multiplicar un factor de emisor determinado por el tipo de energía que se consuma en el estado por el consumo de energía) y el promedio en conjunto de estos, además de tener una opción de gráfica que permite ver las lecturas con el transcurso del tiempo de este elemento.
**_Desktop Manager_** permite al usuario conocer el consumo energético y huella de carbono generada por el dispositivo, además de tener gráficas para analizar el comportamiento de ambas variables con el pasar del tiempo.
Finalmente, nuestra función más destacada, el **_Control Remoto (ON / OFF)_** permite al usuario, controlar los dispositivos vinculados a la misma red doméstica para encenderlos o apagarlos de manera remota.

Lo anterior, nos permitió entregar el siguiente apk para dispositivo Android, al cual puede acceder y descargar dando clic al siguiente hipervínculo [[APK] Carb-ON FT MOBILE](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/blob/f69bfe76c59d027908b05625ffaccda5bf0308cb/carb-ON.apk). Esta es la app funcional entregada para el Hack Puebla 2023.

Así mismo, adjuntamos el archivo .aia con el cual, en el entorno de MIT App Inventor, podrá contar con todos los elementos del proyecto desarrollado por nosotros, pudiendo revisar con mayor detalle no solo los elementos que conforman cada pantalla de la app, sino también los bloques que conforman su estructura que permiten ejecutar los distintos funcionamientos mencionados. Podrás acceder a este archivo dando clic aquí [[AIA] Carb-ON FT](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/blob/f69bfe76c59d027908b05625ffaccda5bf0308cb/carb_ON.aia).

## Conclusión.

Algo que le gustaría recalcar al equipo, es que esto se hizo de manera muy apresurada debido al tiempo otorgado para poder resolver, por lo tanto hay que tener en cuenta que se pueden optimizar los códigos, pero el equipo espera que sea de ayuda para obtener una idea que pueda ayudar a la humanidad.

