Para este desafío programé 8 movimientos distintos:
1. Tecla W: Avance
2. Tecla A: Girar sobre su eje hacia la izquierda
3. Tecla S: Retroceder
4. Tecla D: Girar sobre su eje hacia la derecha
5. Tecla Q: Movimiento diagonal hacia la izquierda
6. Tecla E: Movimiento diagonal hacia la derecha
7. Tecla Z: Retroceso diagonal en sentido izquierdo
8. Tecla C: Retroceso diagonal en sentido derecho

***

El material visto en la ultima clase facilitó mucho el trabajo de este desafío. Sin embargo, al final de éste se intentó que el duckiebot volara, lo que me surgió una gran curiosidad por tratar de realizar esto.
En un comienzo fue complejo ya que para lograr esto no había que modificar el archivo "mov_duckiebot.py" sino que había que indagar con los archivos del simulador (específicamente "simulator.py"). Indagando en este archivo encontré por el final (línea 1690) encontré una función que se encargaba de la posición de la cámara del simulador, dónde encontré que tenía 3 coordenadas (x,y,z) modifiqué la coordenada y de 0 a 1 para observar el comportamiento. Al iniciar el simulador solo se mostraba el color del cielo, inferí que se trataba de que la cámara quedó en una posición muy alta. Nuevamente modifiqué la coordenada y de 1 a 0.2 y volví a ejecutar el simulador, ahora sí me encontraba a una altura decente, por lo que intenté mover al duckiebot con los comandos anteriormente programados en "mov_duckiebot.py". Para mi sorpresa, el avance se ejecutaba en los dos ejes (x, y) por lo que además de avanzar, se elevaba, con el retroceso ocurría lo contrario, es decir, retrocedía y bajaba en altura.
Finalmente me di cuenta que separar estos movimientos estaban fuera de mi conocimiento así que decidí devolverlo a su estado original y dejarlo hasta ahí.