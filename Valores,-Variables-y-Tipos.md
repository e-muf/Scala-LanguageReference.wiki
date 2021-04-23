# Tipos Unificados

En Scala, todos los valores tienen un tipo, incluidos los valores numéricos y las funciones. El diagrama siguiente ilustra un subconjunto de la jerarquía de tipos.

![Unified Types](https://docs.scala-lang.org/resources/images/tour/unified-types-diagram.svg)

## Jerarquía de Tipos en Scala

`Any` es el supertipo de todos los tipos, también llamado tipo superior. Define ciertos métodos universales como `equals`, `hashCode` y `toString`. `Any` tiene dos subclases directas: `AnyVal` y `AnyRef`.

`AnyVal` representa **tipos de valor**. Hay nueve tipos de valores predefinidos y no admiten nulos: `Double`, `Float`, `Long`, `Int`, `Short`, `Byte`, `Char`, `Unit` y `Boolean`. `Unit` es un tipo de valor que no contiene información significativa. Hay exactamente una instancia de `Unit` que se puede declarar literalmente así: (). Todas las funciones deben devolver algo, por lo que a veces `Unit` es un tipo de retorno útil.

`AnyRef` representa **tipos de referencia**. _Todos los tipos sin valor se definen como tipos de referencia_. Cada tipo definido por el usuario en Scala es un subtipo de `AnyRef`. Si Scala se utiliza en el contexto de un entorno de ejecución de Java, `AnyRef` corresponde a `java.lang.Object`.

## Valores (Values)

