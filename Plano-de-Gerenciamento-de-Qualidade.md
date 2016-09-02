##Plano de Gerenciamento de Qualidade

##Versão <1.1>

###Histórico de Versões

| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 27/08 | 1.0    | inclusão dos tópicos principais | Nicácio Arruda |
| 01/09 | 1.1    | inclusão/modificação do tópico metas| Nicácio Arruda |

Sumário

###1. Introdução
###2. Objetivos
A qualidade do projeto é um ponto de extrema importância para seu sucesso. o monitoramento deste atributo deve ser realizado com extremo rigor. Por este motivo a equipe de Gerenciamento de Projeto deve elaborar um planejamento de todas as operações de medição e análise da qualidade. 

###3. Metas
####3.1 Ferramenta
Na definição das metas de medição, utilizou-se a ferramenta GQM. Esta ferramenta possui um modelo de medição em três níveis, Conceitual (Produtos, Processos), Operacional (Perguntas que direcionam o objeto de medição, e Quantitativo (Métricas propriamente ditas, medidas).
Abrange definição de métricas direcionadas a métas, coleta  de dados, análise e interpretação e armazenamento das experiências para posteriormente serem utilizadas.

####3.2 Estabelecer Metas

| Objeto: O que será analisado?                               | Analise                | Código                                                                                |   |
|-------------------------------------------------------------|------------------------|---------------------------------------------------------------------------------------|---|
| Propósito: por que o objeto vai ser analisado?              | Finalidade de          | Avaliação e controle da qualidade do código                                           |   |
| Qualidade do foco: propriedade do objeto que será analisado | No que diz respeito ao | Coesão e acoplamento, utilização de boas práticas de programação e número de defeitos |   |
| Ponto de vista: quem vai utilizar os dados coletada         | Do ponto de vista do   | Equipe de gestão do projeto                                                           |   |
| Ambiente: ambiente que se faz a análise                     | No sequinte contexto   | Projeto Jardim Botânico web                                                           |   |

####3.3 Gerar Perguntas
Q1. Os métodos possuem a quantidade de linhas ideal ?
Q2. As classes possuem muitos métodos ?
Q3. Os métodos possuem muitos parãmetros ?
Q4. Os métodos apresentam muitos ciclos de repetição quando executados ?

####3.4 Especificar Metas
Nesta fase as perguntas são respondidas e as metas são definidas a partir das respostas.
R1. 
R2.
R3.
R4.


####3.5 Preparação para coleta de dados
####3.6 Recolha, validação e análise de dados para tomada de decisões
####3.7 Analisar os dados para realização da meta e aprendizag

###4. Ferramentas de Medição

O projeto será desenvolvido utilizando a linguagem Ruby on Rails, deste modo, faz-se necessário a busca e utilização de ferramentas adequadas para esta tecnologia. Nesse contexto, a equipe de Gerenciamento definiu que serão utilizadas as seguintes ferramentas:

####1 - Metric_Fu
O metric_Fu é uma ferramenta que auxilia a realização da análise estática do código. Ela é amplamente difundida na comunidade Ruby on Rails e possui os seguintes recursos:

FLOG = Avalia a complexidade do código

ACC = Avaliação de acoplamento entre as classes

Saikuro = Ferramenta de análise de complexidade ciclomática

NOM = Realiza a contagem e análise do número de métodos contido em cada classe

ANPM = Realiza a contagem e análise do número de parâmetros por método

AMLOC = Realiza a contagem e análise do número de linhas de cada método

Detalhamento dos Aspectos da Medição

###5. Objeto da medição
O objeto da medição é o código fonte do projeto Jardim Botânico Web, disponível pelo link

https://github.com/fga-gpp-mds/2016.2-Time06-Jardim-Botanico-Web 

###6. Periodicidade
As medições serão coletadas ao fim das interações do projeto. O planejamento do projeto prevê 5 iterações, ou seja espera-se que hajam ao menos cinco aferições de qualidade. 

###7. Procedimento de Refatoração
A partir da análise do relatório fornecido pela ferramenta metric_fu, a equipe de Gestão do Projeto tomará decisão a respeito da necessidade de refatoração do código fonte. Neste contexto a equipe de desenvolvimento terá  um acompanhamento mais intenso pela equipe de Gestão, certificando que a qualidade do código esteja como o esperado.