En la capacitación de la semana 5 profundizamos aún más sobre la visión computacional.

***
# Misión Semana 5
Para la misión de esta semana, debíamos programar un código que pudiera evitar accidentes automovilísticos hacia nuestros ciudadanos patunos.
## Proceso
Esta misión no fue tan compleja ya que podíamos reutilizar el detector realizado en la misión anterior, además, el código a editar se encontraba con varios comentarios que orientaban muy bien lo que había que hacer. Lo primero fue calcular la distancia focal del simulador, para esto me situé 1m (1 tile) de distancia del pato para simplificar cálculos, luego saqué una screenshot para ver cuantos pixeles ocupaba el pato en la pantalla del simulador, finalmente utilizando estos datos junto con la altura real del pato (0.08m) pude realizar los cálculos necesarios para crear constantes que se utilizarían posteriormente para calcular una distancia aproximada entre duckiebot y el pato.

Ahora solo faltaba hacer que el duckiebot se detuviera cuando alcanzara una distancia peligrosa entre éste y el pato, lo cual no fue complejo ya que los cálculos anteriores facilitaron el trabajo. Cuando se alcanza esta situación, la pantalla del simulador debería tornarse roja, sin embargo, en esta parte arrojaba el siguiente error:
![](https://github.com/Kitsuneden02/capacitaciones_2021/blob/main/cap4/unknown.png)
Conversando con el equipo docente se descubrió que el error recaía en que la función red_alert presentaba una dimensión predefinida (640x480) que coincidía con la que el simulador tenía en un inicio, entonces, el error aparecía porque no coinciden las dimensiones del simulador con la de la función, esto se debe a que modifiqué el simulador anteriormente para aumentar la pantalla de 640x480 a 1280x720. Para solucionar este error se cambió la dimensión de red_alert por "obs.shape" el cual otorgaría siempre la dimensión que está usando la pantalla del simulador.

***
## Resultados
Se logró un código capaz de reconocer la distancia entre el duckiebot y los ciudadanos u objetos que encuentre por el camino, también el duckiebot se detendrá si se encuentra a una corta distancia con éstos (0.3m).

![](https://github.com/Kitsuneden02/capacitaciones_2021/blob/main/cap4/unknown2.png)