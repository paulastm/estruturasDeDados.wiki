# Exemplos de código em C++.
## Tópico: modularização
1. Você foi encarregado de desenvolver um programa capaz de encontrar o fatorial de dois números e fazer as operações matemáticas básicas (soma, subtração, multiplicação e divisão) nos resultados do fatorial. O programa deverá ler dois números, calcular o fatorial de cada número e apresentar o resultado baseando-se na operação escolhida. Deverá existir uma função que tenha como entrada um número e como saída seu fatorial.
O programa principal deverá ser responsável pela leitura das entradas, chamada do método de cálculo do fatorial, execução da operação selecionada e impressão do resultado.

Entradas:
* primeiro valor inteiro
* operador (+,-,* ou /)
* segundo valor inteiro

Saída:
* Resultado da operação escolhida sob os fatoriais de cada número.

OBS 1: A divisão deverá sempre resultar em inteiro.
```c++
#include <iostream>
using namespace std;

int fatorial (int n) {
	int fat=1;
	for (int i=2; i<=n;i++)
		fat*=i;
	return fat;
}
int main () {
	int n1, n2, total;
	char operador;
	cin>>n1>>operador>>n2;
	if (operador=='+')
		total = fatorial(n1) + fatorial (n2);
	//completar com as outras operações
	cout<<total;
	return 0;
}
```

2. Faça um programa que receba um número inteiro n e imprima uma pirâmide contendo n linhas e em cada uma deve conter uma sequência numérica até o número que represente o valor da linha.
O **subprograma** deverá imprimir apenas uma linha por vez. Ou seja, é necessário que o subprograma seja chamado toda vez que for imprimir uma nova linha.

Entradas:
Número inteiro informando a quantidade de linhas

Saídas:
N linhas contendo cada uma uma sequência numérica correspondente ao valor da linha.

Exemplo de Entrada:
<p>5

Exemplo de Saída:
<p>1
<p>1 2
<p>1 2 3
<p>1 2 3 4
<p>1 2 3 4 5

```c++
#include <iostream>
using namespace std;
//observe o escopo de variáveis
//exemplo de procedimento: não retorna valor
void imprime (int n) {
	for (int i=1; i<=n; i++)
		cout<<i<<" ";
	cout<<endl;
}

int main () {
	int n;
	cin>>n;
	for (int i=1; i<=n; i++)
		imprime(i);
	return 0;
}
```

## Tópico: TAD: registro (struct)
1. Exemplo de criação de um struct país.

```c++
#include <iostream>
using namespace std;
struct pais {
	string nome;
	int populacao;
};
int main () {
	//declarar uma variável p1 do tipo pais;
	pais p1;
	
	//entrada de dados variavel.campo;
	cout<<"Digite o nome e populacao do pais ";
	cin>>p1.nome;
	cin>>p1.populacao;
	
	//imprima os dados lidos
	
	return 0;
	
}
```
2. Exemplo de um vetor de países (vetor de struct).

```c++

```