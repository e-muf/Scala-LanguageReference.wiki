# ¿Qué es Scala?

Scala es un lenguaje de programación moderno multi-paradigma diseñado para expresar patrones de programación comunes de una manera concisa, elegante y con seguridad de tipos. Integra a la perfección características de lenguajes funcionales y orientados a objetos.

## Scala es Orientado a Objetos

Scala es un lenguaje orientado a objetos en el sentido de que cada valor es un objeto. Los tipos y comportamientos de los objetos se describen por **clases** y **traits** (que se podría traducir como rasgos, en realidad son muy similares a las interfaces en Java). Las clases se pueden extender mediante subclases y mediante el uso de un mecanismo de composición flexible basado en mixin que es reemplazo limpio para la herencia múltiple.

## Scala es Funcional

Scala también es un lenguaje funcional en el sentido de que cada función es un valor. Scala proporciona una sintaxis liviana para definir funciones anónimas, admite funciones de orden superior, permite que las funciones se aniden y admite currying. Las clases de casos de Scala y su soporte integrado para la coincidencia de patrones proporcionan la funcionalidad de los tipos algebraicos, que se utilizan en muchos lenguajes funcionales. Los objetos singleton proporcionan una forma conveniente de agrupar funciones que no son miembros de una clase.

Además, la noción de Scala de coincidencia de patrones se extiende naturalmente al procesamiento de datos XML con la ayuda de patrones de secuencia que ignoran correctamente, mediante una extensión general a través de objetos extractores. En este contexto, las comprensiones son útiles para formular consultas. Estas características hacen que Scala sea ideal para desarrollar aplicaciones como servicios web.

## Scala tiene tipado estático

El sistema de tipos expresivos de Scala impone, en tiempo de compilación, que las abstracciones se utilicen de manera segura y coherente. En particular, el sistema de tipos admite:

* Generic classes
* Variance annotations
* Upper and lower type bounds
* Inner classes and abstract type members as object members
* Compound types
* Explicitly typed self references
* Implicit parameters and conversions
* Polymorphic methods

La inferencia de tipo significa que no se requiere que el usuario anote el código con información de tipo redundante. En combinación, estas características proporcionan una base poderosa para la reutilización segura de abstracciones de programación y para la extensión de software con seguridad de tipos.

## Scala es extensible

En la práctica, el desarrollo de aplicaciones específicas de dominio requiere a menudo extensiones de lenguaje específicas. Scala proporciona una combinación única de mecanismos que facilitan la adición de nuevas construcciones del lenguaje en forma de bibliotecas.

En muchos casos, esto se puede hacer sin utilizar recursos de metaprogramación como macros. Por ejemplo:

Las clases implícitas permiten agregar métodos de extensión a tipos existentes.
La interpolación de cadenas es extensible por el usuario con interpoladores personalizados.

## Scala interopera

Scala está diseñado para interoperar bien con el popular Java Runtime Environment (JRE). En particular, la interacción con el lenguaje de programación Java orientado a objetos convencional es lo más fluida posible. Las funciones más nuevas de Java como SAM, lambdas, anotaciones y genéricos tienen análogos directos en Scala.

Las características de Scala sin análogos de Java, como los parámetros predeterminados y con nombre, se compilan lo más cerca posible de Java. Scala tiene el mismo modelo de compilación (compilación separada, carga dinámica de clases) que tiene Java y permite el acceso a miles de bibliotecas de alta calidad existentes.

Siguiente [¡Hola, Scala!](https://github.com/e-muf/Scala-LanguageReference/wiki/!Hola,-Scala!)