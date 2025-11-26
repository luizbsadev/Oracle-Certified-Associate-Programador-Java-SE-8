# Comandos de Decisão Básicos

uma condição tem q ser necessáriamente um boolean(true ou false).

## IF

```
if(condição){  
    "o que vai acontecer"
}
```
- Os parenteses são obrigatorios, os colchetes não.
- Caso não tenha colchetes só a primeira linha será considerada dentro do if

## ELSE

``` 
if(condição){
    "o que vai acontecer se a condição for verdadeira"
}else{
    "O que vai acontecer se a condição for falsa" 
    }
```
- Os colchetes do else tbm são opcionais e funcionam da mesma forma que do IF.
- o código do else só vai rodar se a condição do IF for falsa.
- ELSE sempre vem depois de um IF

## ELSE IF

```
if(1 > 4){
    "caso um seja maior que 4 vai ser executado isso"
}else if(5 > 4){
    "caso 5 seja maior que 4 isso vai ser executado" 
    }
```

- só vai executar caso a condição anterior seja falsa, e a condição do novo IF seja verdadeira
- caso ambas condições estejam corretas só o primeiro IF é executado, o segundo por ter um ELSE antes só é executado caso o primeiro seja falso.

## Operador Ternário

```
condição ? expressão1 : expressão2;
```

- se a condição for verdadeira a expressão1 será executada, caso seja falsa a expressão2 é executada.
- o retorno da expressão1 e da expressão2 tem q ser compativel com a variavel que vai receber esse valor.

```
int x = (10 > 11) ? (2 * 1) : (2 * 2);
```
como 10 é menor que 11 a operação 2 vai ser executada e valor de "x" vai ser "4".

