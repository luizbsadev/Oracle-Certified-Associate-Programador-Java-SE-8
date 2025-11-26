# Switch statement

Função: Compara o valor de uma variavel com x valores, e segue um caminho dependendo do mesmo.

## Estrutura
```
int numero = 1;
Switch(numero){
    case 1:
        system.out.println("numero 1");
        break;
    case 2:
        system.out.println("numero 2");
        break;
    case 3:
        system.out.println("numero 3");
        break;        
    default : 
        system.out.println("O numero não é 1, 2 e 3");    
        break;
}
```
Nesse exemplo o resultado impresso será "numero 1" 

- os parenteses e colchetes são obrigatorios.
- o break e o default são opcionais.
- assim que o código atingir o break ele saira do switch.
- o default serve para caso nenhuma condição se complete.
- a posição do default é opcional.

## Regras

- O valor pro "case" tem que ser uma constante d etempo de compilação.
- Switch aceita byte, short, char, int, String, enums e os wrappers desses tipos
- Não se pode repetir valor.

## Fall Through

```
int numero = 1;
Switch(numero){
    case 1:
        system.out.print("numero 1");
    case 2:
        system.out.print("numero 2");
    case 3:
        system.out.print("numero 3");     
    default :
        system.out.print("O numero não é 1, 2 e 3");    
}
```

Nesse exemplo o resultado impresso seria "numero 1numero 2numero 3Onumero não é 1, 2 e 3"

Fall Through: quando não temos o "break" o código é executado em ordem a partir do "case" equivalente idependente se o valor combina ou não com os proximos "cases"

- A ordem não influencia qual case é selecionado mas influencia o que será executado em caso de fall-through
- Para evitar Fall Through usamos o "break"