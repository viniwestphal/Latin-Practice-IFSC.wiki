# Início
O intuito desta seção será um guia para poder iniciar seu projeto, tendo uma ideia das etapas envolvidas no processo e usando como exemplo um dos nosso projetos submetidos no TT04: o [cadeado de 6 bits do IFSC](https://github.com/viniwestphal/tt04-submission-IFSC-Locker).

## Definição do problema / especificação de requisitos
Comece identificando o problema que o projeto digital deve resolver. Liste os requisitos de entrada e saída, taxas de clock, etc.
A ideia inicial do cadeado de 6 bits era simplesmente criar um cadeado que guardasse uma combinação e só fosse aberto por ela. Para isso seria necessário um valor qualquer de bits na entrada, e na saída só seria necessário que houvesse um valor alto na saída quando a combinação a ser testada fosse igual ao valor da combinação padrão.


## Projeto de Alto nível
Crie um projeto de alto nível que descreva a arquitetura geral do sistema digital. Identifique os principais componentes, blocos funcionais e como eles se relacionam. Em seguida, projete cada bloco funcional em detalhes. Use diagrama de blocos, fluxogramas e outras ferramentas para descrever como os componentes individuais funcionam.

Para o caso do cadeado, era necessário um controlador de estados, que seria responsável por alternar entre o estado de armazenar a senha a ser digitada e o estado de testar/comparar a senha a ser digitada. Ligado a ele seriam necessários dois registradores para cada estado, um responsável por armazenar a combinação padrão e outro para armazenar a senha sendo testada. Além dos registradores, também foi utilizado um comparador para testar se as senhas coincidem. Por último, um habilitador que só permitiria que o cadeado funcionasse caso uma combinação esteja de fato armazenada. O diagrama de blocos pode ser visto abaixo.

![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/locker.png)


## Escolha de componentes
Selecione os componentes eletrônicos que você usará no projeto, como portas lógicas, flip-flops, etc, baseado nas funcionalidades que seu projeto digital necessita.

Para o caso do cadeado, o controlador de estados se deu por um Latch RS. Os registradores foram feitos através de Flip-Flops tipo D, enquanto o comparador foi implementado por meio de Portas XNOR e por fim o habilitador com portas AND.

## Testes em etapas
Teste o sistema digital baseado nas especificações e busque corrigir quaisquer problemas identificados.
Busque implementar cada bloco funcional numa sequência progressiva, a fim de permitir a depuração de quaisquer falhas de maneira isolada, evitando transtornos ao tentar encontrar a solução para erros num projeto que já esteja avançado.
Essa etapa é de fundamental importância para garantir que a submissão do projeto seja bem sucedida, pois mesmo que seu circuito esteja funcionando ainda é possível que ocorram erros fora do esperado.

Algo que acabou fugindo do controle durante o projeto do cadeado, foi que não se esperava que a etapa de submissão pudesse causar problemas, o que acabou comprometendo o projeto como um todo. A ideia inicial do projeto envolvia mais funcionalidades, mas no momento da geração dos arquivos de submissão ocorreram problemas que não apresentaram uma solução aparente, e devido ao curto prazo de entrega foi necessário reduzir a um projeto mais básico. Dessa forma, recomenda-se que sempre que um novo bloco funcional for implementado, sejam feitos os testes para ver se é possível submeter o projeto até então. Assim, é possível identificar os erros de maneira mais direta e trabalhar de uma maneira que minimize o gasto de tempo tentando encontrar soluções.

Verifique o [guia de submissão](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/4-%E2%80%90-Guia-de-submiss%C3%A3o) para entender como submeter seu projeto e se familiarizar com as etapas.

## Documentação
Documente o projeto, incluindo o diagrama de blocos e manuais de usuário. Isso pode ser feito de maneira simples preenchendo as informações básicas necessárias para o datasheet do Tiny Tapeout nos arquivos "info.yaml" e "read.me". 

## Exemplos de outros projetos
Na página da TinyTapeout está disponível a documentação (datasheet) de todos os projetos já submetidos em Tapeouts anteriores, acesse clicando [aqui](https://tinytapeout.com/runs/).

[<<Quebra-cabeças](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/2-%E2%80%90-Quebra%E2%80%90cabe%C3%A7as)    |    [Guia de submissão>>](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/4-%E2%80%90-Guia-de-submiss%C3%A3o)