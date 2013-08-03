Se detallan las distintas implementaciones necesarias para poder extender y utilizar UTgeNes

## Individuo

double aptitud();
	
Individuo generarRandom();

*documentar que "Individuo::esMasAptoQue" quizas la tenes que redefinir si la mejor aptitud de uno es < a la del otro*

	/**
	 * En muchos casos, la mutación depende del problema ya que podrían generarse individuos inválidos.
	 * Por esta razón, existe la posibilidad de redefinir la mutación en el individuo.
	 * Este método realiza la mutación de un atriburo aleatorio del individuo.
	 * Por cuestiones prácticas de implementación, la mutación consiste en copiar un atributo desde
	 * individuo de atributos aleatorios en lugar de mutar un bit como lo especifica la teoría.
	 * */

	/**
	 * TODO documentar que si nadie me define el random tomo varias desiciones para generar los atributos:
	 * - Strings alfa-numerico de 10 caracteres
	 * - Numeros al azar entre [0..1000) entero o decimal segun corresponda
	 * - Booleanos de valores equiprobables 
	 */



