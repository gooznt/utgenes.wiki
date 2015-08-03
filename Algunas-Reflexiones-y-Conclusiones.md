### Distintos Tipos de Configuraciones
Según el la naturaleza del problema que se quiere resolver, se podrían definir distintas configuraciones para optimizar la obtención de resultados. Hay varias configuraciones predefinidas dentro del framework, que pueden ser utilizadas para hacer pruebas rápidas en función de probar las primeras soluciones, pero se recomienda definir la configuración que mejor encaje en el problema a resolver.

#### Individuos con pocas características
Se necesita definir una probabilidad de mutación muy alta, ya que el cruzamiento suele arrojar hijos muy similares a los padres. Esto genera alta probabilidad de convergencia prematura con lo cuál, es preferible mutar constantemente para lograr variabilidad de individuos.

#### Tamaño de la población
Generalmente, una población inicial grande logra mayor diversidad de datos, y los individuos "buenos" generados inicialmente suelen ayudar bastante a la solución. El tamaño inicial de la población va a depender exclusivamente del problema, pero se recomienda (para la mayoría de los casos) que sea de un tamaño grande.

### Pero... esto no es como buscar una solución aplicando fuerza bruta?
Nnnni... Si bien el algoritmo se basa en probar exhaustivamente con valores hasta que encuentra uno útil y lo combina con otros útiles para ir mejorándolos, la idea es que conociendo cuáles serías las características de algo "suficientemente útil" para solucionar tu problema o sabiendo qué es tan bueno como para tomarlo como potencial solución y qué es malo como para descartarlo frente a otros mejores, se lograría una solución aproximada a la ideal de manera mucho mas eficiente. Éste es el toque de inteligencia artificial que tiene esta técnica para diferenciarse del método de fuerza bruta.
Sacrificamos un poco de exactitud obteniendo algo "suficientemente bueno" por hacerlo fácil y utilizando pocos resursos.

http://en.wikipedia.org/wiki/Principle_of_good_enough

http://www.wired.com/gadgets/miscellaneous/magazine/17-09/ff_goodenough?currentPage=all

http://gizmodo.com/5229951/the-new-mantra-of-tech-its-good-enough

