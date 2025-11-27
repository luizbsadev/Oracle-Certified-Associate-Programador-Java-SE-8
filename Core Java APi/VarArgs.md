# VarArgs
- Substitui array em assinatura de metodos, mas é mais flexivel

## VarArgs vs Arrays
### VarAgrs
```
void array(int... var){}

array();
array(1, 2, 3);
array(new int[]{1,2,3});
```
### Array
```
void array(int var[]){}

array(); //erro
array(1, 2, 3); //erro
array(new int[]{1,2,3}); //ok
```

Situação|	Array no parâmetro|	Varargs
--------|---------------------|---------
Receber zero valores|	❌ não|	✔ sim|
Receber valores separados|	❌ não|	✔ sim|
Receber um array|	✔ sim|	✔ sim|
Serve para 2 dimensões (int[][])|	✔ sim|	❌ não|

## Regras
- Varargs deve ser o último parâmetro
- Só pode existir um varargs por método
- Sobrecarga com array pode gerar ambiguidade

## Ordem de precedência (importantíssimo)

Dado métodos sobrecarregados, Java escolhe na seguinte ordem:

1. correspondência exata

2. widening (int para long)

3. boxing (int para Integer)

4. varargs (última opção)