# Início
[_Wokwi_](https://wokwi.com/projects/new/blank) é um simulador de eletrônica online. Você pode usá-lo para simular Arduino, ESP32 e muitas outras placas, componentes e sensores populares. 

O intuito desta seção será explicar como você pode começar a montar seu projeto de **circuitos digitais** no _Wokwi_, de maneira simples. 

Ao clicar na imagem a seguir, o modelo de introdução no _Wokwi_ será aberto.
[![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/portas_logicas.PNG)](https://wokwi.com/projects/354858054593504257)

**Lembrete: Para começar a simulação, você precisa estar no 'modo de simulação'. Clique no pequeno botão de reprodução no canto superior esquerdo.**

[Documentação do Wowki](https://docs.wokwi.com/pt-BR/).

# Portas lógicas

Caso ainda esteja se sentindo inseguro(a) sobre portas lógicas digitais e como elas funcionam, você pode usar a interface do _Wokwi_ para explorar diferentes portas no seu próprio ritmo. 

Um exercício recomendado é elaborar a tabela verdade para cada porta com a qual você não está familiarizado(a).


Ao clicar na imagem, será aberto um exemplo no _Wowki_ para ajudar a entender a porta NAND. Ao alternar as entradas 1 e 2, você pode descobrir qual combinação é necessária para acender o LED vermelho.


**Lembrete: Depois de selecionar o bloco de chaves de entrada, você pode alternar cada uma das entradas com os números do seu teclado.**

[![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/porta_nand.PNG)](https://wokwi.com/projects/346663628544410195)

A tabela verdade será:
| Entrada 1 | Entrada 2 | Saída |
| --------- | --------- | ----- | 
|     0     |     0     |   1   |
|     0     |     1     |   1   |
|     1     |     0     |   1   |
|     1     |     1     |   0   |


# Exemplo lúdico: Férias
Neste quebra-cabeça, você precisa descobrir como ajustar as chaves para fazer com que o último LED acenda.

Seus amigos têm trabalhado duro para planejar umas férias. (In)felizmente, eles adoram lógica digital, então, em vez de imprimir um itinerário, eles desenharam o seguinte circuito digital para você.

Duas opções de férias são possíveis: você consegue usar as chaves para descobrir para onde irá, o que comerá e qual lembrança trará de volta?

**Lembrete: Depois de selecionar o bloco de chaves de entrada, você pode alternar cada uma das entradas com os números do seu teclado.**

[![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/exemplo_ferias.PNG)](https://wokwi.com/projects/346662951270220372)


| Nº do Switch  | Opções      |
|---------------|-------------|
| 1             | Praia       |
| 2             | Montanhas   |
| 3             | Ski         |
| 4             | Natação     |
| 5             | Sorvete     |
| 6             | Fondue      |
| 7             | Tacos       |
| 8             | Queimadura  |

Na próxima seção trataremos de mais alguns quebra-cabeças envolvendo circuitos lógicos.

# Adicionando labels 
Caso você queira adicionar labels ao seu projeto no _Wokwi_, é necessário inserir o equivalente a uma "peça" de texto no código. Atualmente não é possível simplesmente adicionar texto pela aba "Add a new part". 

Logo para criar uma label de texto, primeiro você deve ir ao arquivo de diagrama JSON "diagram.json" e adicionar as seguintes linhas de texto abaixo da seção "parts":
```
    {
      "type": "wokwi-text",
      "id": "label1",
      "top": 0,
      "left": 0,
      "attrs": { "text": "Exemplo de label" }
    },
```
Se for bem sucedido verá que uma label apareceu na área de trabalho. Agora você pode arrastá-la e posicioná-la onde quiser. Para alterar o texto da label, basta alterar a linha de texto "attrs": { "text": "SEU TEXTO AQUI" } para o texto que desejar.

Para adicionar mais de uma label, você pode simplesmente copiar as linhas de texto novamente, mas deverá mudar o "id" na linha de texto para outra identificação, caso contrário a nova label ficará sobreposta sobre a anterior. 

# Adicionando um bloco de clock
Você pode usar o pino CLK do bloco de entradas para conectar um sinal de clock. Se precisar alterar a frequência do clock, você deve fazê-lo editando o arquivo de diagrama JSON, e adicionando ou modificando as seguintes linhas de texto abaixo da seção "parts": 

```
    {
      "type": "wokwi-clock-generator",
      "id": "clock1",
      "top": -371.98,
      "left": -673.2,
      "attrs": {"frequency": "10000"}
    },
```
Defina o atributo "frequency" com a frequência desejada em Hertz (por exemplo, "10000" ou "10k" para 10 kHz). O Tiny Tapeout suportará uma ampla faixa de frequências de clock (espera-se até 50 MHz). No entanto, para garantir que o _Wokwi_ simule seu projeto com rapidez suficiente, você não deve usar uma frequência de clock superior a 100 kHz durante a simulação do seu design. 



[<<Home](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki)    |    [Quebra-cabeças>>](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/2-%E2%80%90-Quebra%E2%80%90cabe%C3%A7as)
                                     



