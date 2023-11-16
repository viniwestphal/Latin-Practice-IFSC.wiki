Comece acessando o repositório de [modelo de submissão](https://github.com/TinyTapeout/tt04-submission-template) no github.

# Primeira configuração
<details>
<summary> Clique para expandir </summary>
Crie um "fork" do repositório, que  se trata de uma cópia do modelo de submissão dentro da sua página do github:
![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/tt04_fork.png)

**Nomeie seu repositório como desejar:**

![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/tt04_fork_2.PNG)


Agora são necessárias algumas ações para dar prosseguimento à submissão do modelo, uma dela é habilitar as "Actions" dentro do seu repositório no github. Comece clicando em Actions:

![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/tt04_enable_actions.png)

E depois confirme:

![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/tt04_enable_actions_confirm.png)

Em seguida, faça o seguinte:

1. clique na aba "Settings";
1. dentro da aba "Settings", clique na aba "Pages";
1. agora na aba "Pages" selecione a opção "Source" e altere de "Deploy from a branch" para Github Actions.


![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/tt04_build.png)


Agora você pode editar o arquivo "info.yaml" de acordo com seu projeto no _Wokwi_



![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/tt04_info.png)
</details>

# Editando o arquivo "info.yaml"
<details>
<summary> Clique para expandir </summary>

## ID do projeto
Utilizando o _Wokwi_ como ferramenta de projeto é necessário informar na linha "wokwi_id" o id contido no final da url do seu projeto no _Wokwi_. Por exemplo na url "https://wokwi.com/projects/375246321309880321" o id é simplesmente "375246321309880321". 

## Aba de documentação
No campo "documentation" existem diversos subcampos a serem preenchidos para devida documentação do projeto. Preencher estes subcampos permite um melhor entendimento do seu projeto para outros integrantes do Tiny Tapeout que porventura possam testar seu projeto.

É necessário preencher os seguintes campos para gerar o arquivo de documentação com sucesso:
```
author
title
description
how_it_works
how_to_test
language
```

Inclua também as informações sobre as entradas/ saídas e portas E/S bidirecionais. Nos últimos campos opcionais, é possível adicionar tags, frequência de clock a ser utilizada para o projeto, e também imagens que você possa ter criado.

</details>





# Gerando os arquivos de submissão
<details>
<summary> Clique para expandir </summary>
Ao finalizar suas alterações no arquivo "info.yaml", clique em "Commit changes...".

![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/tt04_commit.PNG)

Uma série de workflows serão iniciados. Você pode checar o status deles na aba "Actions". 


![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/tt04_workflows.PNG)

Cada um desses workflows gera um tipo de arquivo, sendo eles:
1. teste no _Wokwi_;
1. arquivo de documentação;
1. arquivo "gds" que será necessário para submissão. 

Em caso de falha em algum dos "workflow runs", acesse o [FAQ](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/6-%E2%80%90-FAQ) para mais informações.

</details>

[<<Guia de projeto digital](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/3-%E2%80%90-Guia-de-projeto-digital)    |    [Testes com tabela verdade>>](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/5-%E2%80%90-Testes-com-a-tabela-verdade)