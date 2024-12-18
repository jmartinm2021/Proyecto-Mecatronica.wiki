# Problemas 🧈🤕

## 1. Modelado

### 1.1 Hombros
Uno de los problemas que tuvimos a la hora de diseñar fue que los brazos al moverse chocaba con el saliente decorativo de la cabeza. Para no tener que volver a imprimir los brazos, diseñamos unos hombros que encajaban perfectamente entre el servo y el brazo para poder así evitar el choque.

![image](https://github.com/user-attachments/assets/6dd0e5e4-6cfd-4d57-ae6f-1c2a5f93b7a2)

### 1.2 Soportes
Dado que las ruedas no eran diseño nuestro, tuvimos que crear unos soportes para poder unirlas con la base y que al mismo tiempo dejase un pequeño espacio para que las orugas no choquen con la base. 

![image](https://github.com/user-attachments/assets/9c35e517-f196-4c22-b24c-766704d2a44a)

![image](https://github.com/user-attachments/assets/d4a63d4f-6bb1-4853-98c4-64c25ece0a69)

### 1.3 Tornillos
Dado que las piezas están diseñadas de forma muy precisa no es necesario los tornillos para unir el cuerpo con la base y la tapa con la cabeza. Sin embargo, los agujeros que unen el cuerpo con la cabeza están muy pegadas al borde y al atornillarlo se rompían. Como solución, usamos cinta de doble cara.

### 1.4 Agujero servos
A la hora de diseñar la cabeza, los agujeros de los servos se nos quedaron muy pequeños. La solución más rápida fue usar la Dremel y hacerlos más grande, de forma que los servos no necesitan sujeción.

---

## 2. Impresión
Al imprimir los brazos, la impresora 3D estaba descalibrada y tuvimos que repetir la impresión.


https://github.com/user-attachments/assets/8ecd9165-63a8-4856-8260-342d5214eeca

---

## 3. Programación
### 3.1 ESP32 quemada
Haciendo pruebas con la ESP32 la quemamos ya que calculamos el voltaje que necesitaba la ESP32 pero no tuvimos en cuenta el amperaje de la fuente de alimentacion, resultando en que la ESP32 no lo soportase.

### 3.2 Batería insuficiente
Para el código sencillos tuvimos un problema de potencia, dado que los servos mandaba constantemente posición, la potencia no era suficiente para mover los motores. La solución más sencilla que encontramos fue conectar y desconectar los servos mediante software cada vez que quería moverse, y así poder tener suficiente potencia para los motores mediante las funciones:
```c
motor1.attach(MOTOR1_PIN);
motor2.attach(MOTOR2_PIN);

motor1.detach();
motor2.detach();
```
