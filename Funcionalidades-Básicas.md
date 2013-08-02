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
##### Aptitud Minima
##### Aptitud Minima Promedio
##### Cantidad de Ciclos
##### Tiempo Transcurrido (Timeout)
