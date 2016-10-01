# Mejora de Point - Feature#01
Como podemos comprobar en el proyecto se encuentra la clase **Point** donde maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades, en él se quiere realizar la mejora de **aumentar a una tercera coordenada**, la clase es la siguiente:
````java
public class Point {
    //añade una tercera coordenada
    private int x, y;
    ....
}
````

# Mejora de User - Feature#02
Como podemos comprobar en el proyecto se encuentra la clase **User** donde almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones. Se pretende realizar la mejora para **presentar el nombre en mayusculas**, la clase es la siguiente:

````java
public class User {
    //Se modifica el metodo para poder devolver el formato del nombre en mayusculas 
    private int number;

    private String name;

    private String familyName;

}

````
# Mejora de DecimalCollection  - Feature#03
Como podemos comprobar en el proyecto se encuentra la clase **DecimalCollection** donde maneja una colección de valores decimales de tipo double. Se pretende realizar la mejora para **Calcular el menor de dos numeros y la multiplicacion de dos numeros dados**, la clase es la siguiente:

````java
public class DecimalCollection {
    // se añade los metodos de menor y multiplicar
    private List<Double> collection;
}

````
# Mejoras de Fraction
Como podemos comprobar en el proyecto se encuentra la clase **Fraction**, donde maneja fracciones matemáticas. En dicha clase se pretende realizar varias mejoras descritas mas adelante,la clase es la siguiente:

````java
public class Fraction {
     //anadir los tres metodos
    private int numerator;
    private int denominator;
}
````
### Mejora suma - Feature#04
Se pretende realizar la mejora donde incluya el metodo de suma de dos fraciones dadas, donde devuelva la suma de las dos. Cuidado con los merge de las ramas a develop, hay mas programadores que estan tocando la misma clase puede producir conflicto, acuerdate de primero bajarte (fetch y mergear) los cambios de develop antes de subir a remoto.
### Mejora resta  - Feature#05
Se pretende realizar la mejora donde incluya el metodo de resta de dos fraciones dadas, donde devuelva la resta de las dos.
Cuidado con los merge de las ramas a develop, hay mas programadores que estan tocando la misma clase puede producir conflicto, acuerdate de primero bajarte (fetch y mergear) los cambios de develop antes de subir a remoto.
### Mejora mayor  - Feature#06
Se pretende realizar la mejora donde incluya el metodo de mayot de dos fraciones dadas, donde devuelva la fraccion mayo de las dos.Cuidado con los merge de las ramas a develop, hay mas programadores que estan tocando la misma clase puede producir conflicto, acuerdate de primero bajarte (fetch y mergear) los cambios de develop antes de subir a remoto.

