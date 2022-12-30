En Scala no existe **la funcionalidad a nivel de clase**. Como existe en Java por ejemplo cuando se declara un campo static en una clase por ejemplo y luego este puede ser usado sin necesidar de instanciar esa clase. El equivalente a esa funcionalidad es **object**

```
  object Person {
    val N_EYES = 2
    def canFly: Boolean = false
  }
```

En Scala _object_ es un objeto singleton.

La funcionalidad de instancia se define en la clase:


Este patrón s denomina **companion**
