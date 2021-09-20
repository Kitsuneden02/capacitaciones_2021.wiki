En la capacitación de la semana 4 se nos instruyó sobre la visión computacional y procesamiento de imágenes utilizando OpenCV.

***
# Misión Semana 4
La misión de esta semana consiste en programar un código capaz de identificar patitos con la imagen recibida por el simulador.

***
# Proceso
Lo primero (y lo más complejo) por hacer era localizar un rango de color para que el código lo reconociera. Utilicé el formato HSV para el color en un inicio, luego intenté cambiarlo a BGR pero no quedé conforme con el resultado (a pesar de reconocer el rango de color, el resultado final expuesto en la pantalla de "filtrado" no reconocía todo el patito al mismo tiempo, tenía que ir moviendo la cámara para que reconociera las otras partes) por lo que decidí volver a usar HSV. Luego de un proceso de prueba y error de colores, busqué en stackoverflow sobre el rango para el color amarillo, que después fui adaptando al código a través de otro proceso de prueba y error.

Una vez que logré que el patito se reconociera, me percaté que al solo usar el color amarillo solo mostraba el cuerpo, por mi curiosidad quise llegar más allá y me puse la meta de intentar que reconociera el cuerpo como el pico del patito.
Para llevar esto a cabo decidí dejar de lado el filtro para amarillo y hacer otro para el naranja, esto con el fin de tener un reconocimiento apropiado del color naranja antes de intentar juntar ambos. Con el rango de color para el naranja repetí el mismo procedimiento que con el color amarillo, obteniendo el resultado esperado.
Una vez que tenía los rangos de colores para el amarillo y naranja, ahora era necesario juntar ambos de alguna forma. Indagando sobre el uso de OpenCV encontré la función cv2.bitwise_or() la cual me permitía fusionar mascaras (justamente lo que necesitaba), así que hice dos mascaras con cada color para posteriormente fusionarlas en una sola con la función anteriormente mencionada, esta nueva máscara sería la que utilizaría para hacer el filtrado.

***
# Resultados
Se diseñó un código capaz de reconocer objetos con los dos colores de un patito (amarillo y naranja), a estos objetos se les enmarca con un rectángulo que puede ser observado en la pantalla principal del simulador. El resultado obtenido a través de la filtración es expuesto en otra pantalla de mismas proporciones de la pantalla principal.
![](https://github.com/Kitsuneden02/capacitaciones_2021/blob/main/cap3/Captura%20de%20pantalla%202021-09-19%20210428.png)