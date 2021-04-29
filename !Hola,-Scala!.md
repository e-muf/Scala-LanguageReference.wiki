# Primer programa en Scala

Como bien se dice, si tu primer programa en cualquier lenguaje no es un ¡Hola, mundo! o ¡Hello, world! tendrás mala suerte. Esto se hace para tener una noción de cómo utilizar el lenguaje, claramente se puede probar con otras frases y se invita al lector que pruebe la frase que más le guste.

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

## ¿Otro Hola Mundo en Scala?

Si bien ese primer ejemplo de "Hola, mundo" funciona bien, Scala proporciona una forma de escribir aplicaciones de manera más conveniente. En lugar de incluir un método principal, el objeto puede extender del trait `App`:

```scala
object Hello2 extends App {
    println("Hello, world")
}
```

Si guardas este código en `Hello.scala`, compílalo con `scalac` y ejecútalo con `scala`, verás el mismo resultado que con el código anterior.

Lo que sucede aquí es que el trait `App` tiene implementado por defecto su propio método principal (`main`), por lo que no es necesario que escriba uno. Más adelante mostraremos cómo puede acceder a los argumentos de la línea de comandos con este enfoque, pero la historia corta es que es fácil: están disponibles en un `Array` de cadenas (`String`) llamada `args`.


> No lo hemos mencionado todavía, pero un `trait` de Scala es similar a una **clase abstracta** en Java. (Más exactamente, es una combinación de una **clase abstracta** y una **interfaz**, ¡Hablaremos sobre esto más adelante!)


Para ver cómo funcionan los argumentos de la línea de comandos cuando su objeto extiende del trait `App`, crearemos el siguiente código fuente en un archivo llamado `HelloYou.scala`:

```scala
object HelloYou extends App {
    if (args.size == 0)
        println("Hello, you")
    else
        println("Hello, " + args(0))
}
```

Luego compilalo con `scalac`:

`$ scalac HelloYou.scala`

Luego ejecútalo con y sin argumentos de línea de comandos. Aquí tienes un ejemplo:

```shell
$ scala HelloYou
Hello, you

$ scala HelloYou Emanuel
Hello, Emanuel
```

Esto muestra que:

- Los argumentos de la línea de comandos se ponen automáticamente en una variable denominada `args`.
- Usted determina el número de elementos en `args` con `args.size` (o `args.length`, si lo prefiere).
- `args` es un `Array`, y accedes a los elementos de la matriz con `args(0)`, `args(1)`, etc. Como `args` es un objeto, accedes a los elementos del array entre paréntesis (no [] ni ninguna otra sintaxis especial).

Siguiente [Valores, Variables y Tipos](https://github.com/e-muf/Scala-LanguageReference/wiki/Valores,-Variables-y-Tipos)