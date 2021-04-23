# Primer programa en Scala

Como bien se dice, si tu primer programa en cualquier lenguaje no es un ¡Hola, mundo! o ¡Hello, world! tendrás mala suerte. Esto se hace para tener una noción de cómo utilizar el lenguaje, claramente se puede probar con otras frases y se invita al lector que prueba la frase que más le guste.

Una vez que se tengan todas las herramientas instaladas, crearemos un archivo llamado `Hello.scala`, donde `Hello` es el nombre de nuestro archivo y que será usado para dar nombre a una clase o a un objeto, y `.scala` es la extensión de nuestro archivo.

## Código de ¡Hola, Mundo! en Scala

Todo el código en este repositorio estará escrito en inglés pero todas las explicaciones serán en español, esto es por buena práctica de programación, ya que el código no solo sera para personas de habla hispana, si no también para gente de otros países y aprender inglés es una parte fundamental para llegar a ser un buen desarrollador. 

Ahora si vamos con el código...

```scala
object Hello {
    def main(args: Array[String]) = {
        println("Hello, world")
    }
}
```

Analicemos el código:

- Define un método llamado `main` dentro de un objeto Scala llamado `Hello`
- Un objeto es similar a una clase, pero lo usamos específicamente cuando se necesita una sola instancia de esa clase
- Si vienes a Scala desde Java, esto significa que main es como un método estático (escribiremos más sobre esto más adelante)
- `main` toma un parámetro de entrada llamado `args` que es un arreglo de cadenas (o texto)

En la sección de programación orientada a objetos se explicará a profundidad la diferencia entre un objeto y una clase. 

### Compilar un código de Scala

Una vez que hayas escrito el código y lo guardes los cambios, puedes compilarlo con una terminal usando el siguiente comando:

`$ scalac Hello.scala`

`scalac` es es el comando que ejecuta el compilador de Scala, y ese comando crea dos archivos nuevos:

- `Hello$.class`
- `Hello.class`

Estos archivos contienen códigos de bits, también conocido como `bytcode`, este tipo de códigos pueden ser interpretados por la JVM, puedes abrirlos pero para nostros es muy difícil entender su contenido.

### Ejecutar el código de Scala

Ahora puedes ejecutar la aplicación `Hello.scala` con el comando `scala`:

`$ scala Hello`

## Código de ¡Hola, Mundo! en Java

El código de Scala es prácticamente el mismo que el código de Java:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, world");
    }
}
```