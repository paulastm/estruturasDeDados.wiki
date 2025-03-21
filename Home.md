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

3. Faça um programa que mostre o preﬁxo (letras iniciais) ou o suﬁxo (letras ﬁnais) de uma palavra. O programa deve receber na entrada padrão uma palavra, uma letra para o usuário indicar a operação desejada (P para preﬁxo ou S para suﬁxo) e um número indicando a quantidade de letras desejadas para formar o preﬁxo ou suﬁxo (cada dado de entrada em uma linha). O programa deverá possuir uma função para encontrar o preﬁxo e
outra função para encontrar o suﬁxo. Já o subprograma principal deve ter todas as operações de entrada e saída e utilizar as funções citadas.

Entradas:
1. Palavra a ser veriﬁcada.
2. Opção desejada (P ou S).
3. Quantidade de letras para formar o preﬁxo ou o suﬁxo (no máximo 3).

Saídas:
1. O preﬁxo ou o suﬁxo da palavra (as letras devem ser exibidas sem espaços).

```c++
string prefixo(string palavra, int n) {
	string saida="";
	for (int i=0; i<n; i++)
		saida+=palavra[i];//saida=saida+palavra[i]
	return saida;
}
string sufixo(string palavra, int n) {
	string saida="";
	for (int i=int(palavra.size())-n; i<int(palavra.size()); i++)
		saida+=palavra[i];//saida=saida+palavra[i]
	return saida;
}
int main () {
	string palavra;
	char op;
	int n;
	cin>>palavra >> op >> n;
	
	if (op=='P' or op=='p') 
		cout << prefixo(palavra, n);
	else 
		cout << sufixo(palavra, n);
}
```

## Tópico: TAD: registro (struct)
1. Exemplo de criação de um struct país.

```c++
#include <iostream>
using namespace std;

//declaração da struct país
struct pais {
	string nome; //campo 1
	int populacao; //campo 2
}; //este ponto-virgula é obrigatório


int main () {
	//declarar uma variável p1 do tipo pais;
	pais p1;
	
	//acesso aos campos da variável p1;
	cout<<"Digite o nome e populacao do pais ";
	cin>>p1.nome;
	cin>>p1.populacao;
	
	//imprima os dados lidos
	
	return 0;
	
}
```
2. Exemplo de um vetor de países (vetor de struct).

```c++

#include <iostream>
using namespace std;

//declaração da struct país
struct pais {
	string nome; //campo 1
	int populacao; //campo 2
}; //este ponto-virgula é obrigatório

//subprograma para imprimir os dados
void imprimeDados (pais vetor[], int tamanho) {
	for (int i=0; i<5;i++) {
		cout<<vetor[i].nome<<"\t"<<vetor[i].populacao<<endl;
	}
}

int main () {
	//declarar um vetor de páises com capacidade 5
	pais vetor[5];
	int i;
	
	cout<<"Preencha os dados de 5 países\n";
	for (i=0; i<5;i++) {
		cin>>vetor[i].nome;
		cin>>vetor[i].populacao;
	}	
	
	imprimeDados(vetor, 5);	
	return 0;	
}
```

## Tópico: algumas funções para lista encadeada
```

struct no {
      char  dado; 
      no *prox; //eh um ponteiro
};

struct Lista {
	no *inicio;
	no *fim; 
	
};

void cria (Lista *L){
	L->inicio=NULL;
	L->fim=NULL;
}

void inserirFim (Lista *L, char info) {
	no *novo = new no;
	novo->dado=info;
	novo->prox=NULL;
	
	if (L->inicio != NULL) { //lista contem elementos
		L->fim->prox=novo;
	} else { 	//neste caso, lista está vazia
		L->inicio=novo;
	}
	
	L->fim=novo;
	
}

void inserirInicio (Lista *L, char info) {
	//criar o nó
	no *novo = new no;
	novo->dado=info;
	
	if (L->inicio==NULL) {//lista vazia
		novo->prox=NULL;
		L->fim=novo;
	} else { //neste caso, a lista não está vazia
		novo->prox=L->inicio;
	}
	L->inicio=novo;
}

void imprimir(Lista *L) {
	no* aux;
	aux=L->inicio;
	while (aux != NULL) {
		cout<<aux->dado<<endl;
		aux=aux->prox;
	}
}

int tamanho(Lista *L) {
	no* aux;
	int contador=0;
	aux=L->inicio;
	while (aux != NULL) {
		contador++;
		aux=aux->prox;
	}
	return contador;
}

void uniao (Lista *l1, Lista *l2, Lista *l3) {
	//lembrando que l3 está vazia
	//vamos usar o inserirNoFim para ficar na mesma sequência de L1 e l2
	
	no *aux = l1->inicio;
	while (aux != NULL) {
		inserirFim(l3, aux->dado);
		aux=aux->prox;
	}
	
	aux=l2->inicio;
	while (aux != NULL) {
		inserirFim(l3, aux->dado);
		aux=aux->prox;
	}

}
```