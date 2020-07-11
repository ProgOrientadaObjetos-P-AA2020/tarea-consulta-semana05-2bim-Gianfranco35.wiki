# Investigación sobre JUnit
## 1. Definición
###  Es un conjunto de bibliotecas creadas por **Erich Gamma** y **Kent Beck** que son utilizadas en programación para hacer pruebas unitarias de aplicaciones Java. JUnit es también un medio de controlar las pruebas de regresión, necesarias cuando una parte del código ha sido modificado y se desea ver que el nuevo código cumple con los requerimientos anteriores y que no se ha alterado su funcionalidad después de la nueva modificación.
![](https://i0.wp.com/www.nestoralmeida.com/wp-content/uploads/2019/06/junit_logo_-blue_background.png?w=600&ssl=1)
## 2. Métodos
###  Existen dos métodos:
### La primera getSuma() e incrementa()
### La segunda getDiferencia() y decrementa()
![](http://1sdlfve.myq-see.com/gusozagepe/pruebas-de-software-y-junit10937)
## 3. ejemplos 
## Probar la Suma
### import junit.framework.TestCase
...
###  public class TestSuma extends TestCase {
   ###  Suma suma = new Suma();
   ###  double resultado = suma.getSuma(1.0, 1.0);
   ### // Aqui debemos comprobar el resultado
###  }
### Uno de los métodos más usados es assertEquals(), que en general admite dos parámetros: El primero es el valor esperado y el segundo el valor que hemos obtenido. Así, por encima, la comprobación del resultado podría ser tan simple como esto
### import junit.framework.TestCase
...
### public class TestSuma extends TestCase {
   ### Suma suma = new Suma();
   ### double resultado = suma.getSuma(1.0, 1.0);
   ### assertEquals(2.0, resultado);
### }
![](https://0901.static.prezi.com/preview/v2/43qb7l3u5mj7bw4vzwjl32zpgl6jc3sachvcdoaizecfr3dnitcq_3_0.png)
