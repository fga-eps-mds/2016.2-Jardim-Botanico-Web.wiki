##Plano de Gerenciamento de Qualidade

##Versão <1.5>

###Histórico de Versões

| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 27/08 | 1.0    | Inclusão dos tópicos principais | Nicácio Arruda |
| 01/09 | 1.1    | Inclusão/modificação do tópico metas| Nicácio Arruda |
| 02/09 | 1.2    | Reorganização da estrutura do documento, complementação de tópicos| Nicácio Arruda|
| 05/09 | 1.3    | Finalização do documento| Nicácio Arruda|
| 17/09 | 1.4    | Correção GQM| Nicácio Arruda|
| 20/09 | 1.5    | Acréscimo tópico 8| Nicácio Arruda|

###1. Introdução
Este documento descreve as métricas que serão utilizadas no processo de desenvolvimento do projeto Jardim Botânico Web, bem como, as ferramentas utilizadas e as metas estabelecidas para o processo de medição.


###2. Objetivos
A qualidade do projeto é um ponto de extrema importância para seu sucesso, o monitoramento deste atributo deve ser realizado com extremo rigor. Por esse motivo, a equipe de Gerenciamento de Projeto deve elaborar um planejamento de todas as operações de medição e análise da qualidade. 

###3. Metas
####3.1 Ferramenta
Na definição das metas de medição, utilizou-se a ferramenta GQM. Essa ferramenta possui um modelo de medição em três níveis: Conceitual (Produtos, Processos), Operacional (Perguntas que direcionam o objeto de medição), e Quantitativo (Métricas propriamente ditas, medidas).
Abrange definição de métricas direcionadas a metas, coleta  de dados, análise e interpretação e armazenamento das experiências para posteriormente serem utilizadas.

####3.2 Estabelecer Metas

| Analisar                  | Código                               |
|---------------------------|--------------------------------------|
| Com o propósito de        | Melhorar                             |
| Com respeito a            | Manutenibilidade do código           |
| Sobre o ponto de vista do | Equipe de Desenvolvimento de Sofware |
| No contexto do            | Projeto Jardim Botânico Web          |                                                     |   |

####3.3 Gerar Perguntas

Q1. Os métodos apresentam muitos ciclos de repetição quando executados ?

Q2. As classes possuem muitos métodos ?

Q3. Os métodos possuem a quantidade de linhas ideal ?

Q4. O código entregue está testado ?

Q5. Existe código duplicado ?

Q6. Os desenvolvedores estão seguindo os padrões e boas práticas recomendados pela comunidade RubyonRails ?
####3.4 Especificar Metas

R1. Verificar a complexidade ciclomática de cada método

R2. Verificar o número de métodos por classe

R3. Verificar a média de linhas de código por método

R4. Verificar a cobertura de testes do código

R5. Verificar duplicação de código

R6. Verificar utilização de boas práticas e padronização.

###4 Preparação da equipe de desenvolvimento para coleta de dados
A equipe de Gestão irá preparar a equipe de desenvolvimento para que todos os envolvidos no projeto tenham total conhecimento das métricas e medições que serão aplicadas no projeto. Para atingir esse objetivo, será ministrado um treinamento, que tem como objetivo:

* Esclarecer dúvidas a respeito das métricas.
* Informar aos integrantes a respeito do processo de coleta.
* Preparar tecnicamente a equipe de desenvolvimento para que as metas sejam atingidas.

###5 Coleta e análise de dados 

####5.1. Ferramentas de coleta
O projeto será desenvolvido utilizando a linguagem Ruby on Rails, deste modo, faz-se necessário a busca e utilização de ferramentas adequadas para esta tecnologia. Nesse contexto, a equipe de Gerenciamento definiu que serão utilizadas as seguintes ferramentas:


####1 - Metric_Fu
O metric_Fu é uma ferramenta que auxilia a realização da análise estática do código. Ela é amplamente difundida na comunidade Ruby on Rails e é repleta de recursos. Dentro os recursos existentes serão utilizados:

* _ACCM_= Ferramenta de análise de complexidade ciclomática.

ferramenta:MetricFu - Saikuro


* _NOM_= Realiza a contagem e análise do número de métodos contido em cada classe.

ferramenta:MetricFu - Stats


* _AMLOC_= Realiza a contagem e análise do número de linhas de cada método.

ferramenta:MetricFu - Saikuro


* _Duplication_= Realiza a análise da duplicação de código.

ferramenta:MetricFu - Flay


* _Boas práticas e Padronização_ = Verifica a utilização de boas práticas em projetos rails, analisa se o código está de acordo com as especificações estabelecidas pela comuidade rails. 

ferramenta:MetricFu - Rails best practices

####2 - CodeClimate
Ferramenta de análise estática de código bastante utilizada pelos desenvolvedores rubyonrails. O codeClimate analisa vários aspectos do projeto, e classifica o projeto segundo um indice. Dentre os recursos disponíveis destacam-se
* Análise de complexidade 
* Branches
* Complexidade por método
* Duplicação de código
* Quantidade de modificações no arquivo
* Quantidade de linhas de código
* Checagem de segurança
* Possui integração com o Travis

A cada commit, o CodeClimate oferece um feedback a respeito da situação atual, informando se o indice subiu ou desceu.

####3 - Ferramentas de cobertura de testes

* _Cobertura de Testes_= Avaliação da porcentagem de código testado
Ferramenta:Rspec - SimpleCov


####5.2 Analise dos dados e refatoração 

####5.2.1 Indicadores
Os indicadores são valores que temos como referência para análise dos resultados obtidos com relação as métricas. 

* Indicador para Complexidade Ciclomática:
O valor máximo permitido para a complexidade ciclomática será de 15. Serão aceitos os valores de acordo com a seguinte classificação de qualidade:

> Aceitável:  entre 12 ... 15

> Mediano: entre 08 ... 11

> Excelente abaixo de 08

* Indicador para o Número de métodos em cada classe: 
Esse indicador não possuirá um número definido, mas serão utilizados comparações entre as classes do projeto, visando identificar classes com muitos métodos, gerando baixa coesão. Após serem identificadas, serão submetidas a refatoração; 

* Indicador para o Número de linhas em cada Método: 
Esse indicador não possuirá um número definido, mas serão utilizados comparações entre os métodos do projeto, visando identificar métodos com muitas linhas, gerando baixa coesão. Após serem identificadas, serão submetidas a refatoração; 

* Indicador para a cobertura de testes: 
O CodeClimate, ferramenta escolhida para essa funcionalidade, analisa o código e verifica a cobertura de testes, fornecendo um número que representa o percentual da cobertura. A cobertura de testes mínima será 90%, a classificação de qualidade adotada será:

> Aceitável: 90%

> Mediano: entre 91% ... 95%

> Excelente: entre 95% ... 100%

* Indicador para o CodeClimate:
O indice do CodeClimate esbelece 4 para uma nota máxima para a qualidade, e zero para o pior caso. Neste contexto a classificação de qualidade adota será: 

> Aceitável: Acima de 2%

> Mediano: entre 2.5% ... 3%

> Excelente: entre 3.5% ... 4%

####5.2.3 Periodicidade
As medições serão coletadas ao fim das interações do projeto. O planejamento do projeto prevê 5 iterações, ou seja espera-se que hajam ao menos cinco aferições de qualidade. 


###6. Tomada de decisões 
####6.1 Procedimento de Refatoração
A partir da análise do relatório fornecido pela ferramenta metric_fu, a equipe de Gestão do Projeto tomará decisão a respeito da necessidade de refatoração do código fonte. Neste contexto a equipe de desenvolvimento terá  um acompanhamento mais intenso pela equipe de Gestão, certificando que a qualidade do código esteja como o esperado.

####6.2 Processo de aprendizado
A equipe de gestão estará sempre atenta a quaisquer dificuldades enfrentadas pela equipe de desenvolvimento quanto ao cumprimento das metas em cada métrica. Ao verificar que uma meta não está sendo cumprida, a equipe de gestão proverá treinamentos, e tudo o que for necessário para que todas as metas sejam satisfeitas.


###7. Objeto da medição
O objeto da medição é o código fonte do projeto Jardim Botânico Web, disponível pelo link

https://github.com/fga-gpp-mds/2016.2-Time06-Jardim-Botanico-Web 

### 8. Armazenamento e consulta das Métricas Coletadas
As métricas coletadas estarão organizadas por Iteração e estarão disponíveis por meio da página:

[Métricas Coletadas](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/Registro-de-M%C3%A9tricas-Coletadas)
