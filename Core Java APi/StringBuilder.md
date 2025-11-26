# StringBuilder
- É Mutavel
- Metodos dos StringBuilder mudam o objeto.
- StringBuilder NÃO implementa equals de conteúdo, apenas ==.

## Instanciação
```
StringBuilder sb1 = new StringBuilder(); 
StringBuilder sb2 = new StringBuilder("Luiz"); //String setada
StringBuilder sb3 = new StringBuilder(10); //aloca espaço
```

## Mutável 
```
StringBuilder sb1 = new StringBuilder("Luiz");
sb1.append("barbosa);
System.out.println(sb1) // Luizbarbosa 
```

## Métodos
- Os metodos da classe String tbm existem na classe StringBuilder

| Metodos | Função | Retorno | Muda o objeto?|
|--------|--------|---------|-----------------|
| append | Adiciona String no final | StringBuilder | sim
| insert | Adiciona String na posição do index | StringBuilder | sim
| delete | Deleta String com idex inicial e final| StringBuilder | sim
| deleteCharAt | Deleta char dependendo do index | StringBuilder | sim
| reverse | reverte a String | StringBuilder | sim
| toString | retorna String | String | não

## StringBuilder vs StringBuffer
- Mesmos metódos
- StringBuffer é Thread Safe
- StringBuffer evita leitura suja lockando a classe
- StringBuffer serve para sistema multi Thread
- StringBuilder serve para sistema single Thread