# Arrays
- é uma classe do java util que serve para manipulação de arrays.
- array -> objeto java 
- Arrays -> classe utilitaria do java util
## Métodos 
|Métodos|Função|
|-------|------|
|sort | ordena o array|
|binarySearch | faz uma busca binaria no array|

### Binary Search

#### Array Ordenado
```
int[] array = {1, 2, 3, 4};
int index = Array.binarySearch(2); //index = 1
```
Quando o elemento não é encontrado, Java retorna  
-(ponto_de_inserção) - 1
ponto d inserção é o index onde o valor deveria estar 
```
int[] array = {1, 5, 8, 15};
int resultado = Arrays.binarySearch(12); //index = -4
```
1. o numero 12 deveria estar entre 8 e 15 no index 3.
2. pegamos o index "3" transformamos ele em negativo "-3" e somamos "-1" 
3. o valor de resultado é "-4" 

#### Array desordenado
Em um array não ordenado o resultado é indefinido.
Pode retornar valores aleatórios ou qualquer índice, inclusive negativo incorreto.
