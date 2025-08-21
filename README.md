# Herencia Múltiple en Python

Este código fuente fue desarrollado para la presentación “De diamantes a mixins: Desmitificando la herencia múltiple en Python” para [PyConLatam 2025](https://pylatam.org/). Consulta también las [diapositivas de la presentación](https://docs.google.com/presentation/d/e/2PACX-1vRpNV-1s5Ob3G8ZZlOZh2Ethe8kFBLwbrgKegjJXMcqpO0htkUWX7aMyNUl6ybeMD_g9dn-gNAgFn0z/pub?start=false&loop=false&delayms=3000).

## Resumen

La mayoría de los programadores de Python probablemente saben que Python soporta herencia múltiple. Sin embargo, pocos son conscientes de sus implicaciones y funcionamiento interno. Esta charla tiene como objetivo arrojar luz sobre este tema comúnmente pasado por alto.

En la primera parte de la charla comenzaremos revisando el “problema del diamante”, donde una clase hereda de dos clases que tienen un ancestro común, y contrastaremos cómo se maneja este problema en Python en comparación con otros lenguajes orientados a objetos. A continuación, discutiremos el _orden de resolución de métodos_ (MRO por sus siglas en inglés) para ver cómo Python determina la secuencia en la que se consideran las clases al buscar un método. También revisaremos el uso de la función `super()`, que permite a una subclase llamar a un método de su superclase de una manera que respeta el MRO.

Durante la segunda parte de la charla, exploraremos escenarios del mundo real relacionados con los beneficios, problemas y alternativas de usar herencia múltiple en nuestros programas. Dedicaremos algo de tiempo a examinar el concepto de _mixin_ y cómo implementarlo eficazmente en Python. Finalmente, profundizaremos en el _principio de segregación de interfaces_ (ISP por sus siglas en inglés) y exploraremos la colaboración y composición como mecanismos para evitar los inconvenientes de la herencia en general.

## Código fuente de la presentación

- `multiple_inheritance.ipynb`: Jupyter Notebook con todos los ejemplos de código en Python.
- `multiple_inheritance.cpp`: Ejemplo de código fuente en C++.
