![](https://i.imgur.com/47XSy7s.png)

A equipe FMF (Fundação Mábio Farinho), popularmente conhecida como Mábio Farinho Foundation, foi fundada em 14 de Março de 2018 por 4 integrantes da UFRJ, com o intuito de desenvolver um software que facilite a manipulação de dados por algumas escolas do Brasil.

### Integrantes do time

Lucas Rampazzo, Matheus Panno, Lucca Martins Félix e Thiago Henrique Coelho.

### Objetivo

Permitir a customização de relatórios (fonte, layout, etc) criados pela plataforma _I-Educar_, além de produzir algumas templates para facilitar a customização segundo algum padrão (boletim, lista de chamada, etc).


|  Tarefa | Data de Entrega | Link  |
|:---:|:---:|:---:|
|  Reação 1 |  26/03 | [Link](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Rea%C3%A7%C3%B5es/Reacao_1_FES.pdf) |
|  Reação 2 | 28/03  | [Link](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Rea%C3%A7%C3%B5es/Reacao_2_FES.pdf) |
|  Canvas | 26/03  |  [Link](https://docs.google.com/drawings/d/1pe9gv8kEqGblXFYg3FejjVN-CSbRsKtCfLBq7y_o1bA/edit) |
| Reação 3  |  02/04 |  [Link](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Rea%C3%A7%C3%B5es/Reacao_3_FES.pdf) |
|  Mapa mental | 02/04  | [Link](https://www.goconqr.com/pt-BR/p/13050526-Relat-rio-Customiz-vel---FMF-mind_maps) | 
|  Reação 4 | 30/05 | [Link](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Rea%C3%A7%C3%B5es/Rea%C3%A7%C3%A3o%204%20FES.pdf) |
|  Reação 5 | 13/07 | [Link](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Rea%C3%A7%C3%B5es/Rea%C3%A7%C3%A3o_5_FES.pdf) |

## Como funcionará a nossa ferramenta:
### Visão inicial:
- Produzir uma ferramenta capaz de gerar relatórios a partir de um banco de dados.
- Personalizar os relatórios de acordo com o desejo do usuário.
- Tornar a ferramenta flexível para acessar e gerar relatórios a partir de qualquer banco de dados.
        
### Usuários da ferramenta
- **Usuário Final**
    - Escolhe um **modelo de relatório** preenche a lista de **informações** requeridas para este modelo escolhido e recebe uma visualização ou gera o arquivo pdf deste relatório.
- **Modelador de relatórios**
    - Cria um **modelo de relatório** ou seleciona um para editar.
    - Tem acesso a uma lista completa com todos os **atributos** disponíveis.
    - Escolhe um atributo e o posiciona no relatório.
    - Visualiza a lista de **informações** que será requerida ao usuário final para este modelo de relatório. 
- **Especialista em BD**
    - Responsável por criar um **arquivo de consulta**.
    - Para cada **modelo**, criará um **arquivo de consulta** necessário para realizá-la.
    - Para cada **modelo** criará um arquivo que contenha a consulta em SQL que pega os **atributos**, a partir do **arquivo de consulta**, necessários para retornar o valor específico da consulta.
- **Designer**
    - Responsável por gerar templates HTML dos modelos existentes.
    - Para cada modelo, vários templates podem ser criados.

### Glossário
- **Modelo de relatório**: Como a ferramenta pode gerar vários tipos de relatórios diferentes, cada um deles será um modelo de relatório, ex: "Boletim", "Lista de Presença", etc.
- **Atributo**: é um campo de uma tabela do BD. Na prática, o especialista em banco de dados irá criar um arquivo de consulta, onde ele promete retornar uma lista de atributos a partir de uma lista de **parâmetros de consulta**. Exemplo: retornar nome, idade e turma de um aluno a partir do número de matrícula.

## Banco de Dados
Optamos por utilizar o clássico MySQL juntamente com a ferramenta gráfica MySQK Workbench, para facilitar a interação com e visualização das tabelas. Antes de mais nada, criamos um breve tutorial de como instalar o banco de dados para Linux [aqui](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/serverSQL.md).
### Mini-Minimundo
Nosso banco de dados é bem simples e modela os elementos básicos de um colégio, como alunos, turmas, provas, presenças e professores, bem como suas relações. Abaixo constam os modelos **conceitual** (entidade e relacionamento), **relacional** (lógico, com a visão das tabelas) e **físico** (script de criação das tabelas e população do banco).

**OBS.**: nossa ideia inicial da estrutura do banco **não** satisfaz o mínimo necessário para se gerar um relatório (boletim, por exemplo, faltavam algumas informações como **semestre**, **notas**, etc.) decentemente. Por conta disso, criamos um novo mini-banco sem formalidade nenhuma para fins de teste de resultados do software.
 
|  Modelo | Link  |
|:---:|:---:|
| Conceitual | [ER](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/ER.jpg) |
| Relacional | [Lógico](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/TABREL.jpeg)|
| Físico 1 | [Script](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/criarBanco.md)|
| Físico 2 | [Script](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/criarBanco(2%C2%AAVersao).md)

### Consultas
Realizamos, também, algumas [consultas](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/Consultas.md) teste para termos noção da profundidade das informações do banco. 

**OBS.**: novas [consultas](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/Consultas(2%C2%AAVersao).md) foram realizadas com o novo banco.

### Conectar Java ao BD
Beleza, agora que temos um banco criado, precisamos utilizá-lo em alguma aplicação, que no caso é uma aplicação Java. Um [tutorial](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/conectarJavaBD.md) ensinando os procedimentos foi feito. Nele, há também um exemplo de consulta feita que é retornada em um **result set**.

### Result Set
Result Set é o tipo de estrutura retornada quando realizamos uma consulta a algum banco de dados em Java. [Documentamos](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/conectarJavaBD.md) como utilizá-lo.

Maravilha! Agora temos um banco pronto para uso. Mas como nós fizemos o uso dele para nossa aplicação?
Como citado anteriormente, fazemos uso de um arquivo de consulta. Primeiramente, nós [abrimos](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/leituraArquivosJava.md) o arquivo e fazemos um tratamento de String em Java. Mas se os arquivos de consulta são feito previamente, como o **Usuário Final** teria a liberdade de escolher os parâmetros da consulta? [Aqui](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/sintaxeArquivoConsulta.md) é explicado como resolvemos isso.

## Gerando relatório
Inicialmente, tentamos gerar o PDF utilizando a biblioteca **[PDF Writer](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/Configura%C3%A7%C3%B5es%20do%20Relat%C3%B3rio.md)**, mas encontramos uma documentação extensa, complexa e nada amigável. Portanto, após apanhar bastante, resolvemos usar o clássico HTML como *front-end* da aplicação. 


[Aqui](https://github.com/luisfcosta2015/FES-UFRJ/blob/FMF/Documenta%C3%A7%C3%A3o/Relat%C3%B3rio%20heyReport.pdf) é explicado o passo a passo de alguns fluxos de execução do software.

## Ferramentas
### Comunicação
Para marcar nossas reuniões, fazer comentários sobre o projeto, comentar sobre a aula, etc, utilizamos o Telegram ![](https://image.ibb.co/g9pY4J/68747470733a2f2f696d6167652e6962622e636f2f6341714379642f315f625f555f5662745f574a5a4b45474b534e62706a323766672e706e67.png), mas realizamos nossas reuniões efetivamente no Discord ![](https://image.ibb.co/bH5sWy/social_media_discord_128.png). Lá as sprints eram realizadas, algumas vezes usufruindo do recurso de compartilhamento de tela para não haver falhas de comunicação e, no Trello ![](https://image.ibb.co/k9ohyd/44042585718_0e6a837d5b63fd1cfc07_512.png) guardávamos nosso sprint backlog.

### Desenvolvimento
A linguagem utilizada foi Java ![](https://image.ibb.co/izAvJd/java_625.jpg) (além de bibliotecas gráficas como JavaFX) com a IDE NetBeans ![](https://image.ibb.co/e7vjBy/capa.jpg) e, para o nosso banco de dados, utilizamos o clássico MySQL e MySQL Workbench ![](https://image.ibb.co/jn0HWy/mysql_logos.gif). E, por fim, a ferramenta **wkhtmltopdf** foi crucial para que conseguíssemos converter templates HTML para o formato final PDF.

## Sailboat
Como conclusão, resolvemos realizar a retrospectiva do barco à vela.
![](https://image.ibb.co/cVF83d/Sail_Boat_Exercise_Sailboat_Retrospective_luis_goncalves.png)

- **Riscos**
    - **Não rodar algo efetivamente**: uma semana antes da entrega do projeto, nosso software ainda não estava integrado, apesar de os componentes estarem devidamente funcionais e testados, mas a impressão que passa se não houver algo rodando efetivamente é que nada foi feito.

- **Âncoras**
    - **Desmotivação**: com o pouco tempo de desenvolvimento que tínhamos, perdê-lo tentando entender bibliotecas muitas vezes complexas era muito desmotivador. 
    - **Ferramentas novas**: por mais que a documentação de alguma ferramenta estivesse clara, nada é como ter prática de como utilizá-la.
    - **Arq Comp e BD**: as disciplinas de Arquitetura de Computadores e Banco de Dados possuem uma carga de trabalho muito elevada, requerendo atenção semanal obrigatória, fazendo com que perdêssemos diversas sprints. Compensamos algumas juntando o backlog de duas em uma única sprint.

- **Ventos a favor**
    - **Luis**: nos ajudou profundamente com suas motivações em momentos de desmotivações, se mostrou bastante flexível perante a impasses encontrados pelo grupo e ministrou muito bem o ensino do conteúdo dos métodos ágeis.
    - **Competitividade e colaboração**: consultar as *wikis* ou até mesmo pessoalmente outros grupos (fator colaboração) nos deu um norte quando estávamos perdido. Além disso, quando nos sentimos "deixados para trás" no quesito desenvolvimento, o fator competitividade foi crucial para que pudéssemos dar andamento ao projeto.
    - **Brainstorm de protótipos**: sem dúvida foi o maior momento de produção da equipe, quando percebemos que nos comunicar através de simulações de fluxo de execução com a explicitação do usuário facilitou o entendimento do problema pela equipe.

Nosso objetivo é único e claro: fornecer um software funcional que atendesse às necessidades das escolas públicas. Para isso, organizamos, em ordem temporal, os 3 objetivos que tivemos ao longo do processo, além da descrição do porquê resolvemos abandoná-lo ou adotá-lo.

- **Objetivos**

    - **iReport secundário**: abandonamos rapidamente este objetivo, já que o iReport é um software bem sofisticado e desenvolvido por uma equipe profissional fortemente dedicada.
    - **Gerar relatórios**: abandonamos este por conta do tempo e não falta de conhecimento, pois com a estratégia do HTML, para gerar uma lista de presença, por exemplo, precisaríamos gerar HTML dinamicamente, o que era inviável para a situação.
    - **Gerar um boletim**: por fim, nos conformamos em gerar um boletim, cuja estrutura HTML é estática, isto é, uma quantidade fixa de páginas, bastando apenas substituir os parâmetros digitados pelo usuário, mas a estrutura do relatório em si é pré-definida.


## Testes

### Testes de Unidade
Foram feitos testes em JUnit para os métodos das classes modelo.
Para tornar possível o teste de métodos privados, nós criamos métodos públicos específicos para teste (com essa especificação declarada em seu nome, inclusive), que tinham como única funcionalidade retornar os métodos privados.

![](https://image.ibb.co/iiaXEJ/tst.png)

### Testes de Integração
Os testes de integração foram feitos ao longo de todo o desenvolvimento do projeto, sendo intensificados após sua conclusão.

## Sprints

### Sprint 1
- Entender o funcionamento de um banco de dados e produzir um banco de dados de teste para ser utilizado durante o desenvolvimento da ferramenta.
![](https://image.ibb.co/h7OVJn/sprint1.png)

### Sprint 2
- Entender como tratar o resultado de uma consulta de SQL em Java, leitura de arquivos em Java e como tratar uma requisição em SQL com passagem de parâmetros pelo usuário.

## Relação de pontuação planejada pelo time vs Relação de pontuação real pós-Sprint

![](https://image.ibb.co/c36U1J/Sprint_Review_2.png) 

## Gráfico referente à pontuação real

![](https://image.ibb.co/dJwJvd/Sprint_Review_2_gr_fico.png)

### Sprint 3
## Burndown
![](https://image.ibb.co/eXqefd/Sprint3brundown.png)

## O que falta fazer? (Backlog)

- HTML dinâmico para gerar relatórios com número indefinido de linhas
- Gerar relatórios com mais de uma página
- Menu de edição de relatórios
- Estilizar as telas
- Melhorar a experiência do usuário sobre como o PDF é entregue
- Gerar pré visualização do PDF
- Pré visualizar o template na tela de edição
- Gerenciamento de seção para as escolas (login, senha)
- Criar uma tela onde o usuário configure a conexão do banco de dados