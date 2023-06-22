¡Bienvenido al wiki de Huella-Carb-ON!
Aquí se podrán observar todos los códigos empleados para solucionar la problemática establecida por **T-Systems.**

## Problemática.
Se debe crear una solución que permita medir la huella de carbono de los dispositivos electrónicos que usamos de manera regular
en nuestro día a día.
Esperamos contar con un parámetro máximo por día que nos sirva de medida para compararlo con los consumos que mediremos, es deseable que la solución pudiera enviar la información más relevante por los medios digitales más comúnmente usados.
Para transformar los datos en información y la información en conocimiento, sería importante tener reportes que nos ayuden a tomar decisiones y conocer tendencias.

## Herramientas utililizadas.

Las herramientas físicas y digitales empleadas para dar nuestro enfoque de solución ante la problemática fueron: Arduino, python, MIT app Inventor y QT designer para el apartado digital / virtual, y protoboard, leds y resitencias para la simulación física de nuestro sistema / app.


## Explicación de la solución.

Después de analizar la problemática el equipo llegó a la conclusión de que la única manera de calcular la huella de carbono de manera real fue teniendo un sensor para calcular la corriente en cada electrónico ya sea de una casa, de una empresa, un parque, cualquier lugar. En donde todas estas corrientes serán mandadas a un microcontrolador y el microcontrolador hará los calculos necesarios para obtener el consumo eléctrico de todos los electrónicos a una base de datos. Lo que se quieren en la base de datos son varias tablas, en la primera se tendra toda la información del administrador, en este caso de T-systems, en otra tabla se tendrá la información de la casa, empresa etcétera, y en otra se tendrán los datos de todos los electrónicos, de esta manera se conectaran de una manera específicia para que las personas puedan ver la huella de carbono de su respectiva casa o empresa solamente. Pero el administrador tendrá acceso a las huellas de carbono de todos los usuarios para que tenga el promedio y el reporte de como es la tendencia de las huellas de carbono en diferentes partes. Ahora, para que los usuarios puedan ver toda la información, tendrán que usar una aplicación ya sea en el celular, en laptop, página web, etcétera, este entorno tendrá que estar conectado a la base de datos.

Diagrama Entirad-Relacion de la base de datos:

![Diagrama ER de base de datos](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/assets/127231224/1e4d7319-b173-46cc-bfea-b1d2ed8a2b33)


## Prototipo de la solución.

Con el tiempo tan limitado, el equipo optó por utilizar herramientas muy sencillas, pero con estas es más fácil entender la propuesta de la solución.

Lo que se utilizó para poder resolver la parte del microcontrolador (en este caso utilizamos un esp32) fueron leds, estos leds estarán haciendo la simulación de los dispositivos electrónicos. Lo único que hará el microcontrolador es ver si está encendido o no el electrónico, en este cado el led, y si es que está encendido suma el voltaje utilizado tomando el dato anterior del mismo electrónico en la base de datos y sumando el voltaje leido en ese momento para actualizar en la base de datos la información. Puede checar el [código utilizado en arduino.](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/blob/main/baseDatosElectr_nicos.ino).

Para poder poner un ejemplo real se ha usado python, lo que se ha hecho en esta parte del proyecto, es que cuando es corrido el código, este va a dectectar el voltaje que está consumiendo la laptop en ese momento y haciendo una fórmula de la misma manera va a calcular la huella de carbobo que está emitiendo la misma laptop. De la misma manera va a leer todos los datos de la base de datos (tomando en cuenta también los que sube el microcontrolador) para poder calcular sus huellas de carbono y el promedio de la huella de carbono en general. De la misma manera según lo que encontramos, para tener un impacto positivo en la huella de carbono, esta debe de ser menor a 60 por personas, por lo tanto, checa cual ha sido la de cada persona y cambia el tipo de usuario a bajo, medio o alto dependiendo su emisión. Puede checar el [código utilizado en python](https://github.com/AbrahamOrtiz1229/Huella-Carb-ON/blob/main/baseDatos.py).

Lo que se utilizó para la app en lap.


### App móvil

Dada la limitante del tiempo contrastante con la practicidad del desarrollo en el entorno, se optó por emplear MIT App Inventor en conjunto de Firebase para desarrollar y entregar un prototipo funcional con los elementos solicitados 




## Conclusión.

Algo que le gustaría recalcar al equipo, es que esto se hizo de manera muy apresurada debido al tiempo otorgado para poder resolver, por lo tanto hay que tener en cuenta que se pueden optimizar los códigos, pero el equipo espera que sea de ayuda para obtener una idea que pueda ayudar a la humanidad.