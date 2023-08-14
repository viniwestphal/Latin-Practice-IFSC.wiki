# Teste automático simples utilizando tabelas verdade
Aqui você aprenderá como usar uma tabela simples para testar seu design quando alterações são feitas e antes da produção.

## Teste de Tabela Verdade
O sistema automaticamente testará qualquer design Wokwi que tenha um arquivo truthtable.md presente. Para criá-lo, use o menu suspenso ao lado das abas de arquivos à esquerda para adicionar um + Novo arquivo... e nomeie-o como truthtable.md

Dentro desse arquivo, você só precisa criar uma tabela markdown com pelo menos duas colunas, para entrada desejada e saída esperada.

Se o seu design fosse apenas um único inversor, ligado à entrada 0 e saindo na saída 0, então teria

```
|  input   |  output  |
|----------|----------|
| 00000000 | xxxxxxx1 |
| 00000001 | xxxxxxx0 |
```
no truthtable.md seria suficiente para validar o design. Cada linha é processada em sequência: os fios de entrada são ajustados aos níveis lógicos de acordo com a primeira coluna (todos baixos na primeira linha acima) e as saídas são verificadas para ver se coincidem com a segunda coluna.

Um 0 é um nível lógico BAIXO, e um 1 é um nível lógico ALTO. Os bits "x" na saída significam que não nos importamos com esses bits. As colunas são representações de todos os 8 bits como MSB: como nos números decimais padrão, por exemplo, 123, os bits à esquerda são potências mais altas, por isso "saída 0" é o último campo na entrada xxxxxxx1.

Para funcionar, os arquivos truthtable.md devem ter uma tabela markdown válida onde:

* pode haver um texto livre acima da tabela, descrevendo seu teste e circuito;
* os cabeçalhos das colunas podem conter qualquer descrição de texto que seja apropriada para o seu circuito;
* há um separador entre o cabeçalho e as linhas de casos de teste (a linha tracejada);
* há pelo menos duas colunas em cada linha;
* cada coluna, após o cabeçalho, tem especificações de 8 bits (ou seja, 8 caracteres do conjunto 0, 1 e x ou - para "não importa/não muda");
* uma coluna de saída que tenha apenas bits "não importa" aplicará a entrada, mas não testará nada – útil para etapas de redefinição ou configuração; e
* os espaços em branco dentro das colunas são ignorados, para que você possa organizar as coisas com clareza.

Isso tudo significa que o seguinte:

Teste de inversor simples (conectado no pino 0 para ambos entrada e saída).

Deverá inverter!  SAÍDA == ~ENTRADA

```
|    sem-conexão ENTRADA |      SAÍDA    |       comentário       |
|------------------------|---------------|------------------------|
|     xxxx   xxx    0    | xxxxxxx   1   |  entra low -> sai high |
|     xxxx   xxx    1    | xxxxxxx   0   |  entra high -> sai low |
```

executaria os mesmos testes exatos que a primeira tabela verdade acima, sendo entretanto, mais claro de se entender.

Você pode ver um exemplo menos trivial de uma tabela verdade combinatória no projeto do [somador completo de 4 bits com carry](https://wokwi.com/projects/344249305917293138).

## Projetos Síncronos
Os detalhes acima são suficientes para testar designs tanto combinatórios quanto síncronos.

Digamos que você tenha um circuito como o cadeado, onde você deseja definir uma combinação e sincronizá-la para ver o resultado.

Você poderia fazer o seguinte:

```
|     CombABC  RST   CLOCK   |     7-segmentos    |              |
|----------------------------|--------------------|--------------|
| ---   110     -      c     | --   11111     -   | Comb. válida |
```

E se comporta exatamente da mesma maneira. Qualquer linha com uma entrada que tenha o(s) bit(s) c terá o efeito de

* ajustar quaisquer entradas que tenham mudado, exceto os bits c;
* inverter todos os bits c;
* inverter novamente todos os bits c, para retorná-los ao estado original
em três etapas distintas antes de verificar se as saídas coincidem com os valores especificados.

Isso torna muito mais fácil testar designs com clock. Por exemplo, sem os bits c, o truthtable.md do cadeado personalizável exigiria 39 linhas e todas as operações de clock confundiriam o entendimento do que está sendo testado.

Com os bits de clock, o teste completo atualmente parece assim

```
| PRG  xx  COMB.  RST CLK  |    7-segmentos  |           comentário       |
|--------------------------|-----------------|----------------------------|
|  0   00   000    1   c   |   -- ----- -    | começa com reset           |
|  1   xx   110    0   c   |   -- ----- -    | programa com a comb./110   |
|  0   xx   000    1   c   |   -- ----- -    | reset                      |
|  x   xx   111    0   c   |   -- 11100 -    | tenta uma combinação ru    |
|  x   xx   001    x   c   |   -- 11100 -    | outra combinação ruim      |
|  x   xx   110    x   c   |   -- 11111 -    | a combinação certa         |
|  x   xx   000    x   c   |   -- 11111 -    | ruim mas ainda destrancado |
|  x   xx   xxx    1   c   |   -- ----- -    | reset                      |
|  x   xx   xxx    0   c   |   -- 11100 -    | agora trancado novamente   |
|  1   xx   001    0   c   |   -- ----- -    | programa com a comb./001   |
|  0   xx   000    1   c   |   -- ----- -    | reset                      |
|  x   xx   100    0   c   |   -- 11100 -    | tenta uma combinação ruim  |
|  x   xx   001    x   c   |   -- 11111 -    | a nova combinação          |
```

E é isso: adicione um arquivo truthtable.md ao seu design e aproveite os testes automatizados com facilidade!
# Gerando projetos do _Wokwi_ por tabela verdade
A ser adicionado...

[<<Quebra-cabeças](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/2-%E2%80%90-Quebra%E2%80%90cabe%C3%A7as/)    |    [Guia de submissão de Modelo>>](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/4-%E2%80%90-Guia-de-submiss%C3%A3o-do-Modelo)
