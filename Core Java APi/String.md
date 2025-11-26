# String 

## Instanciação
```
String nome = "Luiz";
String sobrenome = new String("Barbosa");
```
Ambas as formas funcionam, mas a primeira é cria o objeto na String Pool e a segunda cria tanto na heap quanto na String pool(Caso já não exista na Pool).

## Imutabilidade
A String é um objeto imutavel, quando mudamos ela estamos apontando para outro objeto e não alterando o objeto inicial.

``` 
String nome = "luiz";
nome = "luiza";
```
"Luiz ainda é um objeto na heap, só mudamos para onde a referencia "nome" aponta.

## String pool
É uma ferramenta que possibilita a reutilização de uma String já criada.
```
String nome = "luiz";
nome = "luiza";
String nome2 = "luiz";
```
A String "luiz" nunca foi apagada e quando criamos outra referencia que aponta para ela apenas a reutilizamos economizando recursos.

```
String nome = "luiz";
String nome2 = new String("luiz");
System.out.println(nome == nome2); //false
```
- Nesse caso não usamos o pool de Strings, e a String "luiz" é criada na heap.
- Se chamarmos intern(), o objeto criado com new passa a apontar para o objeto do pool
- Retorna false pois nome está apontando para o objeto no pool e nome2 está apontando para o objeto na heap
```
String nome = new String("luiz").intern();
String nome2 = "luiz";
System.out.println(nome == nome2); //true
```

## Concatenação
- Representada pelo simbolo "+".
- É da esquerda para direita.
- Qualquer tipo concatenando com String vira String.

```
String nome = "luiz" + "barbosa" //luizbarbosa
String nomeMaisIdade = "luiz" + 22 //luiz22
String idadeStringIdadeInt = 22 + "22" //2222
Int idadeIntIdadeInt = 22 + 22 //44
String numeroNumeroString = 10 + 10 + "10" //2010
String numeroNumeroString = "10" + 10 + 10 //101010
```

## Metodos importantes
| Metodos | Função| retorno |
|---------|-------|----------|
| length | Tamanho da String | int
| charAt| Pegar dígito conforme indice| char
| indexOf| Descobrir indice de um dígitos| int
| substring| Divide a string conforme indice passado| String
| toLowerCase e toUpperCase| Muda todas as letras para caixa alta ou baixa| String
| equals e equalsIgnoreCase| Compara String sem ser pela referencia| boolean
| startsWith e endsWith| verifica começo ou fim da String| boolean
| contains| verifica se contem sequencia de dígitos| boolean 
| replace| substitui dígitos | String
| trim| exclui espaços vazios no começo ou fim da String | String

- Metodos de string não alteram a String original.
- Quando indexOf não encontra o digito ele retorna -1
