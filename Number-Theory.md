- [Prime Optimization](#prime-optimization)
- [Sieve of Erasthostenes](#sieve-of-erasthostenes)
- [GCD](#greatest-common-divisor)
- [LCD](#lowest-common-divisor)
- [Factorization]


## Prime Optimization

- O que é um numero primo
- Em que consiste o algoritmọ
- Complexidade
- Example of execution(step-by-step)
- Guideline
- Quando usar? Problemas comuns

## Sieve of Erasthostenes

## Greatest Common Divisor
## Lowest Common Divisor
## Resources
- [Why do we check up to the square root of a prime number to determine if it is prime?](https://stackoverflow.com/questions/5811151/why-do-we-check-up-to-the-square-root-of-a-prime-number-to-determine-if-it-is-pr)

A primeira abordagem que podemos pensar para testar se um número é primo ou não, é testar se até ele, só temos um como divisor. Para entradas pequenas, o algoritmo deve funcionar, mas a medida que temos que lidar com entradas maiores, você verá que essa não é a melhor solução.

A primeira otimização, é testar se o número é primo até a sua raiz(`√N`), isso é possível porque o 
![](http://mathandmultimedia.com/wp-content/uploads/2012/06/factor-of-16.png)

A segunda é ignorar os pares, já que o único par primo, é o 2.
