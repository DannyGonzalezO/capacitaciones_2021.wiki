# Objetivos:
En este desafío, el objetivo fue aplicar el detector de patos programado anteriormente para obtener información sobre la distancia y profundidad de los patos vistos desde el simulador, asi como crear un sistema de frenos a una distancia pequeña.
# Desarrollo:
## Calculo de la constante:
Primero, ocupando la relación vista en clases, las medidas conocidas (tamaño del pato y distancia del tile), y la altura del pato en pixeles (ocupando el detector) se calculó la constante "f". En un principio se llegó a un resultado distinto del final, ya que la posición del duckiebot no era exactamente en la esquina del tile. Esto fue corregido viendo las diferencias entre distancia aproximada y real en el simulador (lo que se realizó más adelante).
## Distancias:
En un principio no entendía como encontrar la distancia real, pero fue mencionado que habían funciones que entregaban la posición del pato y del duckiebot, por lo que resultó facil expresarla. La altura del pato en pixeles también fue obtenida naturalmente desde la lista que entrega el detector, y la distancia aproximada fue calculada según la expresión vista en cátedra.
## Alarma: 
Fue un poco confuso ver la función de alarma, ya que no recordaba haber trabajado con las condiciones "True" y "False", pero una vez que entendí como utilizarla, pude aplicarla sin problemas, incluyendo los sistemas de frenado, donde, al estar la alarma activa, definí la acción del duckiebot para evitar que siga avanzando.
## Otras ideas o problemas:
Definiendo la constante, observé que la distancia aproximada era casi siempre menor a la real, pese a probar con un rango amplio de valores obtenidos experimentalmente, por lo que lo aumenté en un valor considerable, y se alcanzó un punto en que la distancia aproximada, entre los 2 y 5 cm, tenía un margen de error muy bajo en relación a la real, pero cuando se acercaba más, la distancia aproximada se hacía mayor que la real, lo que me pareció peligroso y fue descartado.
También, en unos pocos "ángulos", el pato no era detectado en su totalidad, es decir separaba el cuerpo y la cabeza. El error no fue muy frecuente por lo que no modifiqué el rango de colores de la detección, pero encuentro necesario tenerlo en cuenta.
Finalmente, quedo con la idea de intentar hacer un frenado "fluido" dependiendo de la velocidad del duckiebot y la distancia del pato.
# Aprendizaje:
Fue interesante poder mezclar información obtenida virtualmente (la altura de los patos) con propiedades matemáticas/físicas (la relación tamaño/distancia) para complejizar la funcionalidad del duckiebot, añadiendole una nueva dimensión de análisis. Me sentí cómodo desarrollando el desafío e interesado en ver como funcionaría este código con las imágenes de una camara en lugar de la simulación.
