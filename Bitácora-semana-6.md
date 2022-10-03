OBEJTIVO DE LA CLASE:

implementar un sistema de autonomía paralela de nivel 3.
- cuando detectemos un patito en una cierta zona de peligro, el vehículo se detendrá aunque la orden sea avanzar.

TRABAJO EN CLASE:

primero comenzamos comprobando que lo realizado la clase anterior funcionara correctamente, sin embargo por haber tenido carpetas con nombres similares pero en distinta ubicación perdimos gran parte de lo avanzado, en pocas palabras, lo que lograba encerrar el pato en un marco, pero si logramos rescatar la función para estimar la distancia a la que se encontraba el pato. Comunicando lo anterior al equipo docente, nos permitieron usar el código que nos reemplazara lo perdido y así avanzar con la actividad. Primero nos centramos en tratar de mejorar los parámetros para la detección del pato, pero la mejora no fue tan notable, dándonos cuenta que un problema para la correcta detección del color del pato es su pico naranjo, una vez llegamos a esta conclusión proseguimos con la actividad. 

(--- mandar un correo para preguntar exactamente lo que hicimos---)
finalmente logramos que el vehículo se detuviera cuando estimara que la distancia a un pato fuera 6cm, sin embargo, no es tan seguro que se detenga, pues en las pruebas en la pista de Duckietown, notamos que la distancia estimada por el vehículo variaba, sumando o restando al rededor de 1-3cm a la medida real, y esto ocurre pues la formula calculada para estimar la distancia usa la altura del rectángulo que encierra al pato pero dicha altura varia bastante al verse en la cámara el pico naranjo del pato, por lo cual pensamos en usar la diagonal del rectángulo para estimar la distancia para que la oscilación en el resultado sea menor. Por otro lado ocurre que en la pista el vehículo se detiene constantemente debido a las líneas amarillas de está.

borrador 1