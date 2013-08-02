A continuación se enumeran los mecanismos y funciones implementados en la herramienta.

## Flujo Básico
### Algoritmo Genetico

## Según las características del problema

#### Configuracion
##### ConfiguracionDefault
#### Individuo

## Operadores

### Generación de la Población Inicial
Se genera una cantidad de individuos pre establecida en la configuración, en base a valores aleatorios de cada gen o atributo. De acuerdo a las características del problema, es probable que esta función requiera [implementación](https://github.com/gooznt/utgenes/wiki/Implementaci%C3%B3n)

### Selección
##### Ranking
##### Torneo

### Cruzamiento
Todos los mecanismos de cruzamiento implementados en la herramienta, toman 2 padres y, basados en sus características genéticas, generan 2 hijos.

#### Binomial

##### Binomial al Azar
- Toma los genes de cada padre

##### Binomial al Azar con Complemento

##### Binomial con Mascara y Complemento

##### Binomial Mascara Doble

#### Punto de Corte

##### Multi Punto

##### Simple

##### Simple Punto Fijo

#### Mutación

##### Mutacion Simple

#### Criterios de Paro
Al finalizar cada ciclo, se controla que no se cumplan las características definidas previamente por el criterio de paro. Si se cumple, el algoritmo finaliza su ejecución e informa los resultados obtenidos.

##### Aptitud Minima
Finaliza si alguno de los individuos supera las condiciones mínimas preestablecidos como "suficientes" para lograr una buena solución.

##### Aptitud Minima Promedio
Finaliza si el promedio de los individuos supera las condiciones mínimas preestablecidos como "suficientes" para lograr una buena solución.

##### Cantidad de Ciclos
Finaliza al ejecutar la cantidad de ciclos preestablecidos.

##### Tiempo Transcurrido (Timeout)
Finaliza al ejecutar durante el tiempo preestablecido.
