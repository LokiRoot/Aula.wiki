#include <stdio.h>
#include <locale.h>

int n1=20, n2=20, soma, sub, multi;

float divisao;

main(void){
	
	
setlocale(LC_ALL, "Portugueses");

soma= n1+n2;
sub = n1 - n2;
multi = n1 * n2;
divisao = n1 / n2;

printf("o resultado da soma e:  %i \n", soma);

printf("o resultado da subtracao e:  %i \n", sub);

printf("o resultado da multi e:  %i \n", multi);

printf("o resultado da divisão e:  %f \n", divisao);

	
}