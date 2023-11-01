# Início
Esta seção tratará de alguns quebra-cabeças que irão pôr em prática o conteúdo que foi revisado nas aulas. 


# Somador Completo
<details>
<summary> Clique para expandir </summary>
Neste quebra-cabeça, você verá como realizar operações aritméticas básicas usando um circuito lógico chamado somador completo (full adder).

## Contexto

Por que os somadores são importantes? Grande parte dos cálculos e matemática básica dependem de adição e multiplicação, tornando os somadores um circuito crucial para os computadores. E embora a realização de aritmética básica possa parecer ser um problema resolvido, na verdade, há muita pesquisa em andamento sobre como otimizar somadores. Quando tantas instruções de um computador dependem de adição, até mesmo melhorias pequenas podem fazer uma grande diferença!

Então, como são construídos os somadores? Vamos primeiro pensar no problema: Não poderíamos simplesmente usar uma porta OR para a adição? Uma porta OR pode somar dois números, por exemplo, 0 e 0, 0 e 1, ou 1 e 0, mas e se tivermos 1 e 1? Se usarmos apenas uma porta OR para a adição, perderíamos informações importantes – ou seja, a resposta deveria ser 2, mas a porta OR indicaria que a resposta é 1. Gerar esse bit extra é chamado de geração de um "carry" (vai-um). Se nosso circuito não puder gerar um "carry", acabamos tendo um estouro, o que equivale à perda de informações.

Um estouro que aconteceu sem ser percebido é RUIM. Um transbordamento de registro foi a causa do acidente do foguete Ariane 5.
À medida que construímos circuitos mais complexos, vamos querer somar mais do que dois bits juntos. Para fazer isso, precisamos de uma maneira de trazer bits de um somador anterior e levar bits para o somador.

## Quebra-Cabeça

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

### Quebra-cabeça extra
Usando este circuito, você consegue construir um somador completo de quatro bits? Este circuito precisará aceitar dois valores de dois bits, A0 e B0, A1 e B1, e um bit de entrada de "carry-in". Ele deve gerar um valor de dois bits, S, e um bit de saída de "carry-out".

Sinta-se à vontade para brincar para tentar entender. Você sempre pode retornar ao [tutorial de portas lógicas](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/1-%E2%80%90-Guia-de-Projeto-Digital#portas-l%C3%B3gicas) se precisar relembrar.

Você também pode conferir a [solução](https://wokwi.com/projects/346662821137744466).
</details>

# Flip-Flop
<details>
<summary> Clique para expandir </summary>
Neste quebra-cabeça, você vai descobrir como construir um flip-flop a partir de portas lógicas básicas.

## Contexto

O que é um flip-flop? Um flip-flop é um circuito que pode armazenar de forma estável um bit de informação. Em outras palavras, sua saída manterá um 1 ou 0 até que tanto a entrada mude quanto o sinal de habilitação ("enable") seja igual a 1.

Por que os flip-flops são importantes? Flip-flops desempenham um papel importante na sincronização de sinais e no armazenamento de informações, permitindo-nos expandir da lógica combinacional, na qual a saída de um circuito depende apenas de sua entrada presente, para a lógica sequencial, na qual a saída de um circuito depende tanto das entradas quanto do estado anterior do circuito.

Para sincronização, os flip-flops permitem que um circuito controle precisamente quando um sinal de entrada passa para o resto de um circuito. Esse controle é gerenciado por meio de um sinal de habilitação ("enable") – por exemplo, se o sinal de habilitação for 1, a saída será igual à entrada; no entanto, se o sinal de habilitação for 0, a saída não mudará, independentemente da entrada.

Da mesma forma, uma vez que o sinal de habilitação seja ativado, um flip-flop pode armazenar informações, o que significa que, mesmo que a entrada mude, a saída manterá seu valor até que o sinal de habilitação seja ativado novamente. Com a capacidade de armazenar informações, torna-se mais fácil desenvolver circuitos modulares e programáveis para medir, calcular e transmitir informações. Portanto, um flip-flop é um componente fundamental no design digital, e é importante entendê-lo, por exemplo, se você quiser aprender uma linguagem de descrição de hardware (HDL).



## Quebra-Cabeça

Um flip-flop foi criado a partir de portas lógicas abaixo. No entanto, alguém alterou todas as portas para portas OR, e agora as saídas estão incorretas! Usando seu conhecimento de portas lógicas e tabelas verdade, você pode descobrir qual porta usar para corrigir o flip-flop?

[![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/flip_flop.PNG)](https://wokwi.com/projects/346660796151890516)

| D       | E       | Q      | !Q     |
|---------|---------|--------|--------|
| 0       | 0       | 0      | 1      |
| 0       | 1       | 0      | 1      |
| 1       | 0       | 0      | 1      |
| 1       | 1       | 1      | 0      |

**Nota: Assume-se que Q tenha um estado inicial 0.**

Sinta-se à vontade para brincar e experimentar para tentar entender. Você sempre pode voltar ao [tutorial de portas lógicas](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/1-%E2%80%90-Guia-de-Projeto-Digital#portas-l%C3%B3gicas) se precisar de uma revisão.

Você também pode conferir a [solução](https://wokwi.com/projects/346662209986757203).
</details>

# Detector de borda
<details>
<summary> Clique para expandir </summary>
Neste quebra-cabeça, você aprenderá como detectar uma mudança instantânea em um sinal.

## Contexto 

No mundo dos circuitos digitais, essas mudanças corresponderão a uma borda de subida (ou seja, o sinal vai de baixo para alto) ou a uma borda de descida (ou seja, o sinal vai de alto para baixo). Detectar bordas de subida e descida é extremamente importante para circuitos digitais. Por exemplo, um usuário acabou de pressionar um botão? Eles acabaram de soltar um botão?

Então, como são construídos os circuitos de detecção de borda? Antes de mergulhar no esquema, vamos pensar no problema que estamos tentando resolver:

Precisamos detectar uma mudança em um sinal ao longo do tempo. Então, provavelmente precisamos armazenar informações em um flip-flop, e
precisamos comparar os valores do sinal para ver se ele mudou de baixo para alto ou de alto para baixo, o que provavelmente requer portas lógicas.


## Quebra-Cabeça

Com essa informação, confira o circuito de detecção de borda de subida abaixo. Você consegue descobrir como construir o circuito de detecção de borda de descida para acender o LED azul?

Dica: Talvez você precise adicionar uma porta.

[![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/edge_detect_exemplo.PNG)](https://wokwi.com/projects/346661018698515028)


| D       | Q       | Output |
|---------|---------|--------|
| 0       | 0       | 0      |
| 0       | 1       | 0      |
| 1       | 0       | 1      |
| 1       | 1       | 0      |

Sinta-se à vontade para brincar e tentar descobrir. Você sempre pode voltar ao [tutorial de portas lógicas](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/1-%E2%80%90-Guia-de-Projeto-Digital#portas-l%C3%B3gicas) ou ao [quebra-cabeça do flip-flop](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/2-%E2%80%90-Quebra%E2%80%90cabe%C3%A7as/_edit#flip-flop) se precisar de um lembrete.

Você também pode conferir a [solução](https://wokwi.com/projects/346662484165263955).
</details>

# Cadeado
<details>
<summary> Clique para expandir </summary>
Neste quebra-cabeça, você é um espião tentando obter acesso a um cofre que contém equipamentos semicondutores preciosos. Você consegue decifrar o código para acessar o cofre?

Se o primeiro quebra-cabeça for fácil demais, tente o segundo, mais desafiador! Você também pode personalizar seu próprio cadeado!

## Contexto

O circuito usado para este quebra-cabeça utiliza lógica combinacional e lógica sequencial.

Este quebra-cabeça utiliza flip-flops D para criar um circuito de lógica sequencial chamado máquina de estados finitos (FSM, na sigla em inglês). A lógica combinacional é usada para determinar sob quais entradas o circuito muda de estados.

Por exemplo, usando FSMs, poderíamos projetar um circuito básico que fica ativo enquanto uma entrada estiver em 1 e permanece ativo até que a entrada mude para 0. Para descrever isso com máquinas de estados, poderíamos dizer que se o circuito estiver no Estado 0 (S0) e a entrada for 1, ele passará para o Estado 1 (S1). Enquanto a entrada estiver em 1, o circuito permanece em S1. Assim que a entrada mudar para 0, o circuito retorna ao S0.

FSMs podem ser explicados pictoricamente usando diagramas de estados como este:

![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/FSM_exemplo.png)

O diagrama de estados representa todos os estados possíveis em que o sistema pode estar, descrevendo como o sistema faz a transição entre os estados.

A lógica digital pode então ser usada para implementar o FSM usando três componentes principais: lógica de próximo estado, um registrador de estado e lógica de saída, como mostrado abaixo:

![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/FSM_diagrama.png)

## **Quebra-cabeça 1: Versão Fácil**
Um cofre contendo equipamentos semicondutores preciosos foi trancado usando portas lógicas. Você precisa inserir o código sequencial correto para destrancar o sistema e capturar os materiais!

Este quebra-cabeça implementa a máquina de estados abaixo:

![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/FSM_padlock.png)

**Nota: Uma exclamação "!" é comumente usada para representar negação, ou seja, "not". Portanto, !Reset significa que Reset = 0.**

Controles:
O botão de pressão é usado para inserir o código.
O interruptor 2 é usado para redefinir o cofre.
Os interruptores 3 a 5 são usados para definir o código.


Para começar:
Inicie a simulação, ligue o Interruptor 2 e pressione o botão de pressão. O LED vermelho rotulado como "Trancado" deve acender, e o display de sete segmentos deve mostrar "L" (para trancado).

Em seguida, desligue o Interruptor 2 e comece a testar códigos de sua escolha. Defina um código usando os Interruptores 3 a 5.

Se você inserir um código correto, verá que o LED ciano rotulado como "Destrancado!" se acende. Parabéns! O display de sete segmentos também deve mostrar "U" (para destrancado).

[![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/padlock_1.PNG)](https://wokwi.com/projects/346662028519146068)

<details>
<summary>Confira a solução</summary>

| SW3     | SW4    | SW5    |
|---------|--------|--------|
| 0       | 1      | 1      |

**Nota: A sigla "SW" refere-se a switch, ou chave.**

</details>




## **Quebra-cabeça 2: Versão Mais difícil**

Depois da sua primeira invasão, os guardas aumentaram a segurança. Agora você precisa inserir três códigos corretos consecutivos para ganhar acesso ao cofre!

Este quebra-cabeça agora implementa a máquina de estados abaixo:

![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/FSM_padlock_2.png)

Controles:
O botão de pressão é usado para inserir o código.
O interruptor 2 é usado para habilitar o cadeado. Para redefinir a qualquer momento, alterne o interruptor 2 para 0 e depois para 1.
Os interruptores 3 a 5 são usados para definir o código.

Para começar:
Defina todos os interruptores para 0 e pressione o botão de pressão. Um "-" aparecerá no display de sete segmentos.

Quando estiver pronto, ligue o Interruptor 2 e pressione o botão de pressão para iniciar o desafio. O LED amarelo se acenderá, e o display de sete segmentos mostrará "L" para trancado.

Em seguida, defina um código usando os Interruptores 3 a 5. Se você inserir um código correto, verá que o LED colorido irá progredir de amarelo para magenta.

Se você tiver sucesso, tente chegar às próximas etapas, acendendo o LED branco e, finalmente, o ciano! Um "U" aparecerá para destrancado.

Se você não conseguir inserir o código correto em qualquer estágio, retornará ao LED amarelo.

[![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/padlock_2.PNG)](https://wokwi.com/projects/346982355289768532)


<details>
<summary>Confira a solução</summary>

| LED     | SW3     | SW4    | SW5    |
|---------|---------|--------|--------|
| Amarelo | 1       | 0      | 0      |
| Magenta | 0       | 1      | 0      |
| Branco  | 0       | 0      | 1      |

</details>
</details>

[<<Introdução à ferramenta Wokwi](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/1-%E2%80%90-Introdu%C3%A7%C3%A3o-%C3%A0-ferramenta-Wokwi)    |    [Guia de projeto digital>>](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/3-%E2%80%90-Guia-de-projeto-digital)