# Controle de fluxo

- Break: encerra a execução do loop imediato.
- Continue: encerra a execução daquela repetição mas continua no loop.

## Labels
- São nomes para loops ou blocos.
- Podem ser usados com break e continue.
- Não podem ser usados com if, switch, ou métodos.
```
primeiroFor : for(?, ? , ?){}
```

## Como usar: 
```
primeiroWhile : while(true){
    segundoWhile: while(true){
        if(1 == 1)
            break primeiroWhile;
    }
}
```

Assim q o código passar pelo "break primeiroWhile" ele vai encerrar o while com esse label, caso n tivesse o nome do label no "break" ele ia encerrar apenas a execução do "segundoWhile" que é o loop imediato dessa execução.

## Continue
### Como usar
```
 while(true){
    segundoWhile: while(true){
        if(1 == 1)
            continue;
        system.out.println("depois do continue");
    }
}
```

no caso a impressão "depois do continue" nunca aconteceria, pois sempre que ele entrasse no while e passasse pelo if, pularia aquela repetição e continuaria no "segundoWhile"

- podemos usar continue com label tbm.  

## Tabela com uso do continue e break.

![alt text](image-1.png)