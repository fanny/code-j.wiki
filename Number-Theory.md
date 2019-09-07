- [Números Primos](#numeros-primos)
  - [Teste de primalidade](#teste-de-primalidade)
  - [Crivo de Erathostenes](#crivo-de-erathostenes)

- [GCD](#greatest-common-divisor)
- [LCD](#lowest-common-divisor)
- [Factorization]


## Números primos

Um número primo(**n**), consiste em um número que possui apenas **1** e ele mesmo(**n**) como divisores. Alguns exemplos são: `[2, 3, 5, 7, ...]`

Quando nos perguntam se um número é primo, o processo que seguimos, é tentar encontrar algum divisor diferente de 1 até aquele número. 

Mas e se quisermos saber se `2971215073` é primo? Vemos que a medida que o número cresce, podemos ter alguma dificuldade. Pro computador não é diferente, mesmo que ele responda de forma mais rápida, ele levara algum tempo, que pode ser bem importante para algumas competições.

## Teste de Primalidade

Uma otimização possível, é checar se existe divisor diferente de 1 até a raiz do número. Certo, mas como isso é possível?

Se um número `n` não é primo, ele pode ser escrito como o produto de dois outros fatores, `n = a * b`, se `m = sqrt(n)`, como  `m x m = n`, entao `m x m = a x b`, assim podemos ter tres casos:

- a > m => b < m
- a = m => b = m
- a < m => b > m

Se o a é menor que m, é necessario que o outro numero que seja maior, pra balancear e complementar com o que falta. Se um deles é igual a m, o outro necessariamente é igual a m, já que a definição de raiz, é que se elevarmos ela ao quadrado, obtemos o número.

Por exemplo:  
```
36=1*36          
  =2*18
  =3*12
  =4*9
------------
  =6*6
------------
  =9*4
  =12*3
  =18*2
  =36*1
```
Pra cada número abaixo da raiz, temos um equivalente após a raiz. Usamos essa propriedade para construir o algoritmo.

![](https://cdn.kastatic.org/ka-perseus-images/7ab1c9b2094705c996a4c65212be5586abc8cad5.jpg)

### Algoritmo

1) Determine a raiz do número
2) Percorra os números até a raiz que você encontrou anteriormente
3) A cada iteração verique se o número atual é divisor do passado, se for retorne `false`.
4) Se chegamos até a raiz, significa que não houve nenhum primo, então podemos retornar `true`.

### Complexidade
O(`√N`)

### Otimizando ainda mais
Uma outra otimização é ignorar os pares, se o número passado for par e diferente de 2, já retornamos `false`, começamos nosso loop a partir de 3, pulamos de 2 em 2(para ignorar os pares) até a raiz do número.

Teremos O(`√N`) que ainda é O(`√N`), mas no caso de números pares, teremos O(1).

## Sieve of Erasthostenes
![](https://imgur.com/AM7utP9)
## Greatest Common Divisor
## Lowest Common Divisor
## Resources
- [Why do we check up to the square root of a prime number to determine if it is prime?](https://stackoverflow.com/questions/5811151/why-do-we-check-up-to-the-square-root-of-a-prime-number-to-determine-if-it-is-pr)


A primeira otimização, é testar se o número é primo até a sua raiz(`√N`), isso é possível porque o 
![](http://mathandmultimedia.com/wp-content/uploads/2012/06/factor-of-16.png)

A segunda é ignorar os pares, já que o único par primo, é o 2.




- O que é um numero primo
- Em que consiste o algoritmọ
- Complexidade
- Example of execution(step-by-step)
- Guideline
- Quando usar? Problemas comuns
