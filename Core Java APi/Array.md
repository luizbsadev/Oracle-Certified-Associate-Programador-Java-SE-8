# Array
- Indexado
- Tamanho estático
- Arrays são objetos
- Podemos criar um array de tamanho 0

## Inicialização
```
int[] array = new int[10];
int [] array = new int [10]; // com espaços
int array[] = new int[10];
int array [] = new int [10]; // com espaços

int[] array = {1, 2, 3, 4}; // já inicializado
int array[] = new int[] {1, 2, 3, 4}
```
- Quando não estabelecemos o tamanho o array não é criado, criamos apenas a referência.

```
int[] array;
array = new int[10];
```
- Podemos criar um array sem tamanho desde que não seja a primeira dimensão
```
int[][] array = new int[10][]   //valido;
int[][] array = new int[][10];  //invalido
```

### Multiplas variaveis
```
int[] array, array2, array3; //todos são referencias para arrays
int array[], naoArray, naoArray2; //apenas o que tem "[]" é uma referencia de array
```

## Métodos
- Array não é classe mas é um objeto
- Não possui metodos próprios mas herda alguns de object (toString, equals, hashCode)
- lenght é uma propriedade e não um metodo

## Arrays Multidimensionais
```
int[][] array = new int[3][3];
int array[][] = new int[3][3];
int[] array[] = new int[][]{{1,2,3},{4,5,6},{7,8,9}}; 
int[], array1D, array2D[]; //o primeiro é de uma dimensão, o segundo duas dimensões  
```