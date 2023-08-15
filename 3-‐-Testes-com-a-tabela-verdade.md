# Teste automático simples utilizando tabelas verdade
Aqui você aprenderá como usar uma tabela simples para testar seu design quando alterações são feitas e antes da produção.

## Teste de Tabela Verdade
<details>
<summary> Clique para expandir </summary>

O sistema automaticamente testará qualquer projeto no _Wokwi_ que tenha um arquivo truthtable.md presente. Para criá-lo, use o menu suspenso ao lado das abas de arquivos à esquerda para adicionar um  "+ New file..." (Novo arquivo) e nomeie-o como truthtable.md.

![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/new_file_wokwi.png)
![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/truthtable.md.PNG)

Dentro desse arquivo, você só precisa criar uma tabela em markdown com pelo menos duas colunas, para entrada desejada e saída esperada.

Se o seu design fosse apenas um único inversor, ligado à entrada 0 e saindo na saída 0, então um exemplo de tabela suficiente para validar o design em markdown seria no truthtable.md seria:

```
|  input   |  output  |
|----------|----------|
| 00000000 | xxxxxxx1 |
| 00000001 | xxxxxxx0 |
```
Cada linha é processada em sequência: os fios de entrada são ajustados aos níveis lógicos de acordo com a primeira coluna (todos baixos na primeira linha acima) e as saídas são verificadas para ver se coincidem com a segunda coluna.

Um 0 é um nível lógico BAIXO, e um 1 é um nível lógico ALTO. Os bits "x" na saída significam que não nos importamos com esses bits. As colunas são representações de todos os 8 bits como MSB: como nos números decimais padrão, por exemplo, 123, os bits à esquerda são potências mais altas, por isso "saída 0" é o último campo na entrada xxxxxxx1.

Para funcionar, os arquivos truthtable.md devem ter uma tabela markdown válida onde:

* pode haver um texto livre acima da tabela, descrevendo seu teste e circuito;
* os cabeçalhos das colunas podem conter qualquer descrição de texto que seja apropriada para o seu circuito;
* há um separador entre o cabeçalho e as linhas de casos de teste (a linha tracejada);
* há pelo menos duas colunas em cada linha;
* cada coluna, após o cabeçalho, tem especificações de 8 bits (ou seja, 8 caracteres do conjunto 0, 1 e "x" ou "-" para "não importa/não alterar");
* uma coluna de saída que tenha apenas bits "não importa" aplicará a entrada, mas não testará nada – útil para etapas de redefinição ou configuração;
* os espaços em branco dentro das colunas são ignorados, para que você possa organizar as coisas com clareza.

Isso significa que, para o teste de inversor simples (conectado no pino 0 para ambos entrada e saída), a tabela abaixo executaria os mesmos testes exatos que a primeira tabela verdade acima, sendo entretanto, mais clara de se entender.

Deverá inverter!  SAÍDA == ~ENTRADA
```
|    sem-conexão ENTRADA |      SAÍDA    |       comentário       |
|------------------------|---------------|------------------------|
|     xxxx   xxx    0    | xxxxxxx   1   |  entra low -> sai high |
|     xxxx   xxx    1    | xxxxxxx   0   |  entra high -> sai low |
```

Você pode ver um exemplo menos trivial de uma tabela verdade combinatória no projeto do [somador completo de 4 bits com carry](https://wokwi.com/projects/344249305917293138).

<details>
<summary> Exemplo tabela verdade do somador completo</summary>

As entradas estão na coluna da esquerda, as saídas esperadas na direita, especificadas como MSB. Quaisquer bits especificados como "x" ou "-" são tratados como "não alterar" para as entradas e "não importa" para as saídas.

O cabeçalho é ignorado, assim como os espaços em branco, portanto você pode formatar conforme apropriado.

```
| xxx B1 B0 A1 A0 Cin  | xxxx c S2 S1  S0|
|----------------------|-----------------|
| xxx 0  0  0  0   0   | ---- - 0   0   0|
| xxx 0  0  0  1   0   | ---- - 0   0   1|
| xxx 0  0  1  0   0   | ---- - 0   1   0|
| xxx 0  0  1  1   0   | ---- - 0   1   1|
| xxx 0  1  0  0   0   | ---- - 0   0   1|
| xxx 0  1  0  1   0   | ---- - 0   1   0|
| xxx 0  1  1  0   0   | ---- - 0   1   1|
| xxx 0  1  1  1   0   | ---- - 1   0   0|
| xxx 1  0  0  0   0   | ---- - 0   1   0|
| xxx 1  0  0  1   0   | ---- - 0   1   1|
| xxx 1  0  1  0   0   | ---- - 1   0   0|
| xxx 1  0  1  1   0   | ---- - 1   0   1|
| xxx 1  1  0  0   0   | ---- - 0   1   1|
| xxx 1  1  0  1   0   | ---- - 1   0   0|
| xxx 1  1  1  0   0   | ---- - 1   0   1|
| xxx 1  1  1  1   0   | ---- - 1   1   0|
| xxx 0  0  0  0   1   | ---- - 0   0   1|
| xxx 0  0  0  1   1   | ---- - 0   1   0|
| xxx 0  0  1  0   1   | ---- - 0   1   1|
| xxx 0  0  1  1   1   | ---- - 1   0   0|
| xxx 0  1  0  0   1   | ---- - 0   1   0|
| xxx 0  1  0  1   1   | ---- - 0   1   1|
| xxx 0  1  1  0   1   | ---- - 1   0   0|
| xxx 0  1  1  1   1   | ---- - 1   0   1|
| xxx 1  0  0  0   1   | ---- - 0   1   1|
| xxx 1  0  0  1   1   | ---- - 1   0   0|
| xxx 1  0  1  0   1   | ---- - 1   0   1|
| xxx 1  0  1  1   1   | ---- - 1   1   0|
| xxx 1  1  0  0   1   | ---- - 1   0   0|
| xxx 1  1  0  1   1   | ---- - 1   0   1|
| xxx 1  1  1  0   1   | ---- - 1   1   0|
| xxx 1  1  1  1   1   | ---- - 1   1   1|
```

</details>

### Projetos Síncronos
Os detalhes acima são suficientes para testar designs tanto combinatórios quanto síncronos.

Digamos que você tenha um circuito como o cadeado, onde você deseja definir uma combinação e sincronizá-la para ver o resultado.

Você poderia fazer o seguinte:

```
|     Comb.ABC RST   CLOCK |     7-segmentos    |                 |
|--------------------------|--------------------|-----------------|
| ---   110     -      -   | --   -----     -   | definir comb.   |
| ---   ---     -      1   | --   -----     -   | clock entrada   |
| ---   ---     -      0   | --   11111     -   | successo        |
```
A primeira linha define as entradas para a combinação correta do cadeado, sem afetar nenhuma das outras entradas. 
As duas linhas subsequentes fazem o sinal de clock ficar ALTO e depois BAIXO.

Somente após esse ciclo de clock é que verificamos se as saídas mudaram para indicar o sucesso, porque em um design síncrono as alterações só podem ter efeito após esse ponto.

Portanto, você pode fazer dessa maneira, mas isso tornará o processo de escrever as linhas da tabela verdade muito longo.

Assim, por conveniência e clareza, há uma opção adicional para os bits: "c" para "clocked". Ao utilizar essa opção a tabela se torna:

```
|     CombABC  RST   CLOCK   |     7-segmentos    |              |
|----------------------------|--------------------|--------------|
| ---   110     -      c     | --   11111     -   | Comb. válida |
```

E o teste se comporta exatamente da mesma maneira. Qualquer linha com uma entrada que tenha o(s) bit(s) "c" terá o efeito de:

* ajustar quaisquer entradas que tenham mudado, exceto os bits "c";
* inverter todos os bits "c";
* inverter novamente todos os bits "c", para retorná-los ao estado original
em três etapas distintas antes de verificar se as saídas coincidem com os valores especificados.

Isso torna muito mais fácil testar designs com clock. Por exemplo, sem os bits "c", o truthtable.md do cadeado personalizável exigiria 39 linhas e todas as operações de clock confundiriam o entendimento do que está sendo testado.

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

Resumindo: adicione um arquivo truthtable.md ao seu design e aproveite os testes automatizados com facilidade!
</details>

# Gerando projetos do _Wokwi_ por tabela verdade
<details>
<summary> Clique para expandir </summary>

Neste guia, você aprenderá como usar uma ferramenta Python para converter uma tabela de pesquisa em um design _Wokwi_. Isso pode ajudar a economizar tempo na implementação de lógica digital complexa.

### Utilizando WOKWI-LOOKUP-TABLE-GENERATOR para criação de projetos

Existe uma ferramenta baseada em Python chamada "[WOKWI-LOOKUP-TABLE-GENERATOR](https://github.com/maehw/wokwi-lookup-table-generator)", que pode ser usada para gerar um esquema Wokwi a partir de tabelas de verdade. O gerador implementa essas tabelas de verdade na forma normal conjuntiva, o que significa usar apenas portas E (AND) e OU (OR).

Siga as [instruções de instalação](https://github.com/maehw/wokwi-lookup-table-generator#installation-and-dependencies) para instalá-lo (a ser traduzido em breve).

### Como funciona?
Como primeiro passo, as tabelas de verdade são reescritas como equações de funções da álgebra booleana (usando os chamados mintermos, ou "soma de produtos") para cada sinal de saída.

A conversão da tabela de verdade para a álgebra booleana é feita com uma implementação Python do algoritmo Quine McCluskey. 

**Nota do Tiny Tapeout: "Por favor, note que essas otimizações realmente não são necessárias, já que a cadeia de ferramentas ASIC se encarregará da otimização (e conhecerá o tipo de células de hardware disponíveis no hardware de destino), mas isso ajuda a entender como os projetos digitais são implementados".**

No próximo passo, essas funções da álgebra booleana são dispostas como um esquema _Wokwi_, colocando todas as portas AND e OR necessárias e conectando-as entre si.

Para executar a ferramenta, a tabela de verdade precisa ser convertida para o formato JSON. Os nomes dos sinais de entrada são listados na matriz de entradas (inputs array). Da mesma forma, uma única coluna da tabela de verdade descreve se um sinal de saída é um 1 ou um 0, assim como uma linha no dicionário de saídas JSON:
(imagem a ser adicionada)

Agora estamos prontos para executar o gerador, especificando o arquivo de entrada da lógica (-f) e o arquivo de saída do esquema _Wokwi_ (-o):
(imagem a ser adicionada)

Certifique-se também de ativar a flag --tinytapeout (ou -tt) para que as peças padrão do modelo tinytapeout do _Wokwi_ também sejam geradas.

Então, podemos abrir e inspecionar o arquivo de saída com o formato de arquivo diagram.json do _Wokwi_. Ele define as peças (basicamente portas AND e OR) e as conexões entre essas peças:
(imagem a ser adicionada)

Vamos simular o design!

1. Abra o modelo Wokwi.
1. Mude a visualização do editor da guia tiny-tapeout-poc-new-internal-pulls.ino para a guia diagram.json.
1. Selecione todo o conteúdo do arquivo, exclua-o e substitua-o pelo conteúdo do arquivo JSON gerado bcd_7segment_lut.diagram.json.
1. Observe que o seu navegador pode ficar sem resposta por um momento (vários segundos) enquanto o Wokwi processa o novo conteúdo JSON.
1. Inicie a simulação.
1. Alterne as chaves de entrada e verifique se o display de 7 segmentos acende os segmentos esperados.

O projeto de demonstração gerado finalizado pode ser encontrado [aqui](https://wokwi.com/projects/347688030570545747).

### Uso do WOKWI-LOOKUP-TABLE-GENERATOR para verificação automatizada de designs


Como a verificação manual pode ser bastante tediosa, especialmente para designs com muitos sinais de entrada, o wokwi-lookup-table-generator oferece uma opção para verificação automatizada: chame a ferramenta novamente, mas substitua a flag --tinytapeout (ou -tt) pela flag --test (ou -t).
(imagem a ser adicionada)

Adicionar a flag terá os seguintes dois efeitos:

* Novo conteúdo dentro de bcd_7segment_lut.diagram.json.
* Um novo arquivo sketch.ino é criado.

Ao inspecionarmos bcd_7segment_lut.diagram.json, encontraremos quatro modificações principais (em comparação com o uso da flag --tinytapeout em vez de --test):

As peças padrão do modelo Wokwi foram removidas.

A lista de peças é estendida por um Arduino Mega:
(imagem a ser adicionada)

Uma seção para incluir um monitor serial é adicionada:
(imagem a ser adicionada)

E a quarta mudança importante é que as entradas e saídas do design digital gerado são automaticamente conectadas aos pinos de E/S digitais do Arduino Mega.

O arquivo sketch.ino contém código gerado para verificar automaticamente o design digital, aplicando todas as combinações possíveis de entrada e verificando as saídas do design digital em relação às expectativas da tabela verdade.

É assim que a tabela de pesquisa de valores esperados se parece no código sketch.ino para o nosso decodificador BCD para display de 7 segmentos:
(imagem a ser adicionada)


Vamos simular e verificar o design!

1. Abra o modelo Wokwi.
1. Na visualização do editor tiny-tapeout-poc-new-internal-pulls.ino, selecione todo o conteúdo do arquivo, exclua-o e substitua-o pelo conteúdo do arquivo sketch.ino recém-gerado.
1. Mude a visualização do editor da guia tiny-tapeout-poc-new-internal-pulls.ino para a guia diagram.json.
1. Selecione todo o conteúdo do arquivo, exclua-o e substitua-o pelo conteúdo do novo arquivo JSON gerado bcd_7segment_lut.diagram.json.
1. Inicie a simulação.
1. Na parte inferior direita da janela de simulação do Wokwi, uma área com dados de saída serial do Arduino Mega deve aparecer e mostrar os resultados da verificação para cada combinação de sinais de entrada e, finalmente, um resultado geral.

O projeto de demonstração gerado finalizado pode ser encontrado [aqui](https://wokwi.com/projects/347688283983053395).

Aqui está um trecho do monitor serial do Wokwi mostrando os resultados da execução da verificação:
(imagem a ser adicionada)

### Referências
Instalação do [wokwi-lookup-table-generator](https://github.com/maehw/wokwi-lookup-table-generator#installation-and-dependencies).

[Detalhes](https://github.com/maehw/wokwi-lookup-table-generator#how-does-this-work-internally): Como funciona o wokwi-lookup-table-generator internamente?

[Problemas](https://github.com/maehw/wokwi-lookup-table-generator/issues): Como melhorar a ferramenta e seu uso.

</details>

[<<Quebra-cabeças](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/2-%E2%80%90-Quebra%E2%80%90cabe%C3%A7as/)    |    [Guia de submissão de Modelo>>](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/4-%E2%80%90-Guia-de-submiss%C3%A3o-do-Modelo)
