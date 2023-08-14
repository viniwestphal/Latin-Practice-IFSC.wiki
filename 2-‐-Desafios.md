# Somador Completo
Neste quebra-cabeça, você aprenderá como realizar operações aritméticas básicas usando um circuito lógico chamado somador completo (full adder).

**Contexto**

Por que os somadores são importantes? Grande parte dos cálculos e matemática básica dependem de adição e multiplicação, tornando os somadores um circuito crucial para os computadores. E embora a realização de aritmética básica possa parecer ser um problema resolvido, na verdade, há muita pesquisa em andamento sobre como otimizar somadores. Quando tantas instruções de um computador dependem de adição, até mesmo melhorias pequenas podem fazer uma grande diferença!

Então, como são construídos os somadores? Vamos primeiro pensar no problema: Não poderíamos simplesmente usar uma porta OR para a adição? Uma porta OR pode somar dois números, por exemplo, 0 e 0, 0 e 1, ou 1 e 0, mas e se tivermos 1 e 1? Se usarmos apenas uma porta OR para a adição, perderíamos informações importantes – ou seja, a resposta deveria ser 2, mas a porta OR indicaria que a resposta é 1. Gerar esse bit extra é chamado de geração de um "carry" (vai-um). Se nosso circuito não puder gerar um "carry", acabamos tendo um estouro, o que equivale à perda de informações.

Um estouro que aconteceu sem ser percebido é RUIM. Um transbordamento de registro foi a causa do acidente do foguete Ariane 5.
À medida que construímos circuitos mais complexos, vamos querer somar mais do que dois bits juntos. Para fazer isso, precisamos de uma maneira de trazer bits de um somador anterior e levar bits para o somador.

**Quebra-Cabeça**

Então, vamos dar uma olhada no design do somador completo abaixo. Este circuito implementa um somador de dois bits, onde cada entrada possui um bit.

A + B + Cin (Carry de Entrada) = S com Cout (Carry de Saída)

Embora haja uma porta OR no design, há várias outras portas lógicas também. Usando a tabela verdade abaixo, você consegue entender o funcionamento das outras portas lógicas?

| Nº do Switch  | Entrada|
|---------------|--------| 
|     1         |    A   | 
|     2         |    B   |  
|     3         |    Cin | 


[![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/full_adder_2bits.PNG)](https://wokwi.com/projects/346662028519146068)





| Cin     | A       | B      | S      | Cout   |
|---------|---------|--------|--------|--------|
| 0       | 0       | 0      | 0      | 0      |
| 0       | 0       | 1      | 1      | 0      |
| 0       | 1       | 0      | 1      | 0      |
| 0       | 1       | 1      | 0      | 1      |
| 1       | 0       | 0      | 1      | 0      |
| 1       | 0       | 1      | 0      | 1      |
| 1       | 1       | 0      | 0      | 1      |
| 1       | 1       | 1      | 1      | 1      |

**Quebra-cabeça extra: usando este circuito, você consegue construir um somador completo de quatro bits?** Este circuito precisa aceitar dois valores de dois bits, A e B, e um bit de entrada de "carry" (vai-um). Ele deve gerar um valor de dois bits, S, e um bit de saída de "carry" (vai-um).

Sinta-se à vontade para brincar para tentar entender. Você sempre pode retornar ao [tutorial de portas lógicas](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/1-%E2%80%90-Guia-de-Projeto-Digital#portas-l%C3%B3gicas) se precisar relembrar.

Você também pode conferir a [solução](https://wokwi.com/projects/346662821137744466).


# Flip-Flop
Neste quebra-cabeça, você vai descobrir como construir um flip-flop a partir de portas lógicas básicas.

**Contexto**

O que é um flip-flop? Um flip-flop é um circuito que pode armazenar de forma estável um bit de informação. Em outras palavras, sua saída manterá um 1 ou 0 até que tanto a entrada mude quanto o sinal de habilitação ("enable") seja igual a 1.

Por que os flip-flops são importantes? Flip-flops desempenham um papel importante na sincronização de sinais e no armazenamento de informações, permitindo-nos expandir da lógica combinacional, na qual a saída de um circuito depende apenas de sua entrada presente, para a lógica sequencial, na qual a saída de um circuito depende tanto das entradas quanto do estado anterior do circuito.

Para sincronização, os flip-flops permitem que um circuito controle precisamente quando um sinal de entrada passa para o resto de um circuito. Esse controle é gerenciado por meio de um sinal de habilitação ("enable") – por exemplo, se o sinal de habilitação for 1, a saída será igual à entrada; no entanto, se o sinal de habilitação for 0, a saída não mudará, independentemente da entrada.

Da mesma forma, uma vez que o sinal de habilitação seja ativado, um flip-flop pode armazenar informações, o que significa que, mesmo que a entrada mude, a saída manterá seu valor até que o sinal de habilitação seja ativado novamente. Com a capacidade de armazenar informações, torna-se mais fácil desenvolver circuitos modulares e programáveis para medir, calcular e transmitir informações. Portanto, um flip-flop é um componente fundamental no design digital, e é importante entendê-lo, por exemplo, se você quiser aprender uma linguagem de descrição de hardware (HDL).


| D       | E       | Q      | !Q     |
|---------|---------|--------|--------|
| 0       | 0       | 0      | 1      |
| 0       | 1       | 0      | 1      |
| 1       | 0       | 0      | 1      |
| 1       | 1       | 1      | 0      |

**Quebra-Cabeça**

Um flip-flop foi criado a partir de portas lógicas abaixo. No entanto, alguém alterou todas as portas para portas OR, e agora as saídas estão incorretas! Usando seu conhecimento de portas lógicas e tabelas verdade, você pode descobrir qual porta usar para corrigir o flip-flop?
# Detector de borda



# Cadeado

[<<Guia de Projeto Digital](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/1-%E2%80%90-Guia-de-Projeto-Digital)    |    [Testes com a tabela verdade>>](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/3-%E2%80%90-Testes-com-a-tabela-verdade)