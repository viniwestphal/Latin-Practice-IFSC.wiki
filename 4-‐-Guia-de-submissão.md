Comece acessando o repositório de [modelo de submissão](https://github.com/TinyTapeout/tt04-submission-template) no github.

# Primeira configuração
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


# Gerando os arquivos de submissão
Ao finalizar suas alterações no arquivo "info.yaml", clique em "Commit changes...".

![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/tt04_commit.PNG)

Uma série de workflows serão iniciados. Você pode checar o status deles na aba "Actions". Cada um deles gera um tipo de arquivo sendo eles o teste no _Wokwi_, o arquivo de documentação e o arquivo "gds" que será necessário para submissão. 



![](https://github.com/viniwestphal/Latin-Practice-IFSC/blob/main/wiki_images/tt04_workflows.PNG)

Note que é possível que ocorra falha na geração desses arquivos, onde geralmente editando o arquivo "info.yaml" novamente é suficiente para resolvê-la. Caso seu projeto tenha um arquivo "truthtable.md" é necessário melhor investigação.

[<<Guia de projeto digital](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/3-%E2%80%90-Guia-de-projeto-digital)    |    [Testes com tabela verdade>>](https://github.com/viniwestphal/Latin-Practice-IFSC/wiki/5-%E2%80%90-Testes-com-a-tabela-verdade)