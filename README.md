# Unidad2_Graficaci-n_Apuntes
# 2.1 Transformación bidimensional

Las transformaciones bidimensionales son operaciones matemáticas que permiten modificar la posición, tamaño y orientación de objetos en un plano 2D. Estas transformaciones son fundamentales en la graficación por computadora, ya que permiten manipular figuras dentro de una escena gráfica.

Las transformaciones se aplican a los puntos de un objeto mediante funciones matemáticas o matrices.

# 2.1.1 Traslación

La traslación consiste en desplazar un objeto en el plano sin modificar su forma ni tamaño.

<img width="286" height="132" alt="image" src="https://github.com/user-attachments/assets/d8aa3559-b7b5-42e9-baea-170e24a30e5a" />

Donde:

• dx = desplazamiento en X

•dy = desplazamiento en Y

En graficación:

• Se usa para mover objetos en pantalla

• Es la base del movimiento en animaciones y videojuegos


# 2.1.2 Escalamiento

 El escalamiento cambia el tamaño de un objeto.
 
 <img width="271" height="111" alt="image" src="https://github.com/user-attachments/assets/2c5ce13d-9548-4211-bf35-371d5c182692" />

 Donde:
 
  sx = escala en X
  
  sy = escala en Y

Tipos:

Uniforme: sx = sy

No Uniforme: sx

neqsy

Aplicaciones :

• Zoom

• Rendimiento de figuras 

# 2.1.3 Rotación

La rotación permite girar un objeto alrededor de un punto, generalmente el origen.

<img width="432" height="114" alt="image" src="https://github.com/user-attachments/assets/86474a94-655d-429f-bd37-f10d2c852486" />

Donde:

• θ es el ángulo de rotación

En graficación:

• Se usa en animaciones

• Rotación de cámaras y objetos

# 2.1.4 Sesgado (Shear)

El sesgado transforma la figura inclinándola.

<img width="244" height="42" alt="image" src="https://github.com/user-attachments/assets/4d740d28-c467-43af-9a59-541c34581927" />

Características:


• No conserva ángulos

• Se usa para efectos visuales

# 2.2 Representación matricial de las transformaciones bidimensionales

En graficación, las transformaciones se representan mediante matrices para facilitar los cálculos y permitir la combinación de múltiples transformaciones.

Ejemplo de matriz de traslación en coordenadas homogéneas:

<img width="202" height="159" alt="image" src="https://github.com/user-attachments/assets/b166c2c3-b07b-433f-9637-31df0fca9e05" />

 Ventajas:

• Permite aplicar múltiples transformaciones con una sola operación

• Es eficiente para programación gráfica

• Es utilizada en APIs como OpenGL y motores gráficos

# Ejercicio: Control con teclas (traslación)
```
import pygame
import sys

pygame.init()
screen = pygame.display.set_mode((600, 400))
clock = pygame.time.Clock()

x, y = 300, 200

while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()

    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT]:
        x -= 5
    if keys[pygame.K_RIGHT]:
        x += 5
    if keys[pygame.K_UP]:
        y -= 5
    if keys[pygame.K_DOWN]:
        y += 5

    screen.fill((0, 0, 0))
    pygame.draw.rect(screen, (0, 255, 0), (x, y, 50, 50))
    pygame.display.flip()
    clock.tick(60)
```
# 2.3 Trazo de líneas curvas

El trazo de curvas permite representar formas suaves y complejas en gráficos por computadora.

# 2.3.1 Curvas de Bézier

Las curvas de Bézier se definen mediante puntos de control.

<img width="666" height="61" alt="image" src="https://github.com/user-attachments/assets/535430a8-482f-4efc-9ae1-2e285ceac3ac" />

Características:


• Son fáciles de implementar

 •Muy usadas en diseño gráfico y animación

 # 2.3.2 B-Spline

Las curvas B-Spline son una extensión de las curvas de Bézier.

Características:


• Mayor suavidad

• Control local de la curva

• Usadas en modelado avanzado

# Ejercicio sugerido (animación en curva)
Puedes animar un punto que siga una curva de Bézier usando el parámetro t de 0 a 1 

# 2.4 Fractales


Los fractales son estructuras geométricas que presentan auto-similitud.


Características:


• Se repiten a diferentes escalas

• Se generan mediante algoritmos iterativos


Ejemplos:


• Conjunto de Mandelbrot

• Triángulo de Sierpinski


Aplicaciones:


• Gráficos por computadora

• Generación de paisajes

• Simulación natural

# 2.5 Uso y creación de fuentes de texto


En graficación, el texto es un elemento importante en interfaces y aplicaciones.



Tipos de fuentes:


 •Bitmap
• Vectoriales (TrueType, OpenType)


Aplicaciones:


• Interfaces gráficas

• Videojuegos

• Sistemas de visualización

# Referencias (APA 7)
• Foley, J. D., van Dam, A., Feiner, S. K., & Hughes, J. F. (1996). Computer Graphics: Principles and Practice. Addison-Wesley.

• Hearn, D., & Baker, M. P. (2011). Computer Graphics with OpenGL. Pearson.

• Angel, E., & Shreiner, D. (2015). Interactive Computer Graphics. Addison-Wesley.

• Rogers, D. F. (2001). Procedural Elements for Computer Graphics. McGraw-Hill.




