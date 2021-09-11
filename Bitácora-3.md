# Objetivos:
El desafío de esta semana tuvo como objetivo entender y aplicar las herramientas básicas de visión computacional, utilizando la librería OpenCV en Gym Duckietown para detectar y encuadrar patos en los mapas de Duckietown.
# Desarrollo:

## Filtros y Bounding Box:
Para resolver el desafio, lo primero que hice fue copiar y pegar las funciones útiles del "README" según la plantilla del código, entonces, cambié los parametros de las funciones para que tuvieran coherencia con la modificación secuencial a la imágen original. Terminé con un código casi completo pero al ejecutarlo no funcionaba, por lo que empecé a probar cada función individualmente, mostrando cada una en una ventana con la función "cv2.imshow". 

El primer error estaba en el filtro inicial, ya que había definido los colores del rango de amarillos según la escala HSV. Luego de cambiar a BGR, el filtro consideraba más colores de los que debía, y de hecho no consideraba el amarillo del pato, por lo que tuve que tantear los valores de cada color hasta llegar a un filtro óptimo.

Luego, visualicé las funciones morfólogicas y estaban aplicadas correctamente, por lo que solo restaba encontrar los contornos y dibujar los rectangulos en los patos. Acá nuevamente tuve problemas, ya que los rectangulos quedaban en posiciones extrañas. Tuve que buscar en internet información sobre la función "cv2.boundingRect", y ahí di cuenta de mi error, había considerado "h" y "w" como otras coordenadas del rectangulo, cuando correspondían al alto y ancho de éste. Con eso corregido, el único problema que quedaba era que el filtro separaba al pato en cuello y cabeza, por lo que se formaban dos rectángulos más pequeños de lo que debían. Esto lo corregí nuevamente tanteando con los rangos de amarillo, hasta que se detectara al pato como un sólo cuerpo. Finalmente el código cumple su función correctamente.

## GitHub:
También tuvimos que actualizar los archivos del repositorio local a partir de los cambios del repositorio original "Duckietown-chile", acá la única complicación que tuve fue la aparición de una pestaña que pedía dar razones al cambio ejecutado, de la cual era complejo de salir, por lo que pedí ayuda al cuerpo docente, donde aprendí que se puede cerrar la ventana escribiendo ":qw" (o ":wq", probar los dos)..

# Aprendizaje:
Solo tenía nociones sobre como funcionaba la visión computacional, pero con la cátedra entendí mejor sus conceptos y aplicaciones, como las escalas de colores, la representación de imagenes como matrices, las transformaciones morfólogicas, la creación de mascaras y la detección de figuras aprovechando estas herramientas como filtros. También, después de hacer la actividad me sentí comodo con las funciones de OpenCV, entendiendo la mayoría de parametros y como aprovecharlos.


