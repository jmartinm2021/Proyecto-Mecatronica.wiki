# Modelado 🧈📐

## 1. Ruedas
Las ruedas de nuestro robot es lo único que no hemos diseñado nosotros, sino que hemos utilizado un modelo que alguien ya había diseñado para los motores que íbamos a utilizar.




| ![image](https://github.com/user-attachments/assets/cf61cdbf-8f81-45f7-82f7-28fd000f4d37)   |
|:--:|
| *Diseño hecho por: [nahueltaibo](https://www.thingiverse.com/nahueltaibo)* |
---

## 2. Base

La primera versión de la base, debía tener capacidad para la placa Arduino, el controlador y los dos motores, para ello, nos guiamos del siguiente plano para hacer el modelado:

![image](https://github.com/user-attachments/assets/3915672d-fc31-46da-a5c0-1aa2086bb7ea)

![image](https://github.com/user-attachments/assets/833f6c43-902a-44cf-926a-0425bdfef114)


Pero, al encontrar las ruedas del apartado anterior, cambiamos el modelo para poder tener los servos fuera, reduciendo así el ancho de esta:

![image](https://github.com/user-attachments/assets/e16c6e02-4b00-48bf-859f-e610bb69880c)


---

## 3. Cuerpo

A la hora de hacer el cuerpo, nos generó varias dudas: ¿movemos la cabeza? ¿movemos solo los brazos? ¿los dos? ¿ninguno? ¿Dónde posicionamos el cuerpo?

![image](https://github.com/user-attachments/assets/b3ba670e-b40b-430b-a170-c42e0bde66d3)

La primera idea fue mantener los brazos quietos y mover el cuerpo mediante un micro servo usando el siguiente enlace:


![Captura desde 2024-12-16 09-23-50](https://github.com/user-attachments/assets/0e3bf581-46e8-4148-bb1b-35e7fef71d0e)

Pero a la hora de usarlo, la cabeza pesaba demasiado y no era posible utilizarlo.
La segunda idea fue mantener el cuerpo rígido y mover los brazos desde la cabeza, cada uno con su respectivo servo. Esta opción nos permitía tener un robot mucho más compacto y sin temor a que se desequilibre en cualquier momento. 

Tras un par de cálculos rápidos:

![image](https://github.com/user-attachments/assets/d64c2705-31f0-499a-b9d7-24f03f4774bd)

La versión final del cuerpo es:

![image](https://github.com/user-attachments/assets/8e90a50e-07cc-45e5-bdf7-cbc077587894)



---

## 4. Brazos

Para los brazos, teníamos otra vez preguntas: ¿Cómo hacemos la garra? ¿En qué ángulos los ponemos? ¿Garras hacia arriba o hacia abajo?

Tras un par de bocetos más:

![image](https://github.com/user-attachments/assets/c2853ce5-05dc-4652-b9a3-b3513d6cfc9a)

![image](https://github.com/user-attachments/assets/22793d2e-d274-4695-84c3-f1c1a2b27b89)

El resultado final es:

![image](https://github.com/user-attachments/assets/f2471438-f572-4a86-93c1-2da74672f855)


---

## 5. Cabeza
La cabeza fue de la cosas más simples a la hora de diseñar ya que está compuesta por un cubo vacío y un cono cortado a modo de lente, para esta parte solo se tomaron medidas para la introducir el led, los cables y los servos.  
![image](https://github.com/user-attachments/assets/6a71cd77-e0bd-4bad-a0a8-fa1ae5f62746)  
![image](https://github.com/user-attachments/assets/446617b9-b680-4f1d-97c5-082c50950e31)  

--- 

## 6. Mantequillera

Como era nuestra primera vez haciendo una mantequillera, buscamos una de [referencia](https://www.ikea.com/es/es/p/vitrocka-mantequillera-vidrio-incoloro-90486686/), usamos Sketch para las medidas necesarias y el modelado 3D. 

![image](https://github.com/user-attachments/assets/44da44d0-c8d8-4f2f-80e5-c57b5058151d)


La única restricción era que el ancho debía ser más grande que la distancia entre los brazos. 

---

https://github.com/user-attachments/assets/ab0bea0d-1be9-47ff-9abf-e68a1ed6866b




