## Documento de Visão
##Versão <1.0>
## Sumário

#### [1. Introdução](#1-introdução-1)
>##### [1.1 Finalidade](#11-finalidade-1)
>##### [1.2 Escopo](#12-escopo-1)
>##### [1.3 Definições, Acrônimos e Abreviaturas](#13-definições-acrônimos-e-abreviaturas-1)

#### [2. Técnicas de Elicitação](#2-técnicas-de-elicitação-1)
>##### [2.1 Workshop](#21-workshop-1)
>##### [2.2 Métodos](#22-métodos-1)
>##### [2.3 Prototipação](#23-prototipação-1)

#### [3. Posicionamento](#3-posicionamento-1)
>##### [3.1 Oportunidade de Negócio](#31-oportunidade-de-negócio-1)
>##### [3.2 Tema de Investimento](#32-tema-de-investimento-1)
>##### [3.3 Descrição do Problema](#33-descrição-do-problema-1)
>##### [3.4 Diagrama Causa-Efeito](#34-diagrama-causa-efeito-1)
>##### [3.5 Sentença de Posição de Produto](#35-sentença-de-posição-de-produto-1)

#### [4. Descrições dos Usuários](#4-descrições-dos-usuários-1)
>##### [4.1 Resumo dos Usuários](#41-resumo-dos-usuários-1)

#### [5. Visão Geral do Produto](#5-visão-geral-do-produto-1)
>##### [5.1 Perspectiva do Produto](#51-perspectiva-do-produto-1)

#### [6. Requisitos Funcionais](#6--1)
>##### [6.1 Épicos](#61-épicos-1)
>##### [6.2 Features](#62-features-1)
>##### [6.3 Histórias de Usuário](#63-histórias-de-usuário-1)
>##### [6.4 Matriz de Rastreabilidade de Requisitos Funcionais](#64-matriz-de-rastreabilidade-de-requisitos-funcionais-1)
>##### [6.5 Critérios de Aceitação](#65-critérios-de-aceitação-1)

#### [7. Restrições](#7--1)

#### [8. Requisitos Não Funcionais](#8-requisitos-não-funcionais-1)
>##### [8.1 Implementação](#81-implementação-1)
>##### [8.2 Confiabilidade](#82-confiabilidade-1)
>##### [8.3 Suportabilidade](#83-suportabilidade-1)
>##### [8.4 Desempenho](#84-desempenho-1)
>##### [8.5 Portabilidade](#85-portabilidade-1)

#### [9. Requisitos de Documentação](#9-requisitos-de-documentação-1)
>##### [9.1 Manual do Usuário](#91-manual-do-usuário-1)
>##### [9.2 Ajuda On-line](#92-ajuda-on-line-1)
>##### [9.3 Guias de Instalação e de Configuração, e Arquivo Leiame](#93-guias-de-instalação-e-de-configuração-e-arquivo-leiame-1)

#### [10. Roadmap](#10-roadmap-1)

#### [11. Processo de ER](#11-processo-de-er-1)

#### [12. Cronograma](#12-cronograma-1)

#### [13. Relato de Experiência](#13-relato-de-experiência-1)
>##### [13.1 Interação entre a equipe de Requisitos de Software](#131-interação-entre-a-equipe-de-requisitos-de-software-1)
>##### [13.2 Interação entre as equipes](#132-interação-entre-as-equipes-1)
>##### [13.3 Sugestão de Melhoria](#133-sugestão-de-melhoria-1)
>##### [13.4 Lições Aprendidas](#134-lições-aprendidas-1)

___


### 1. Introdução
De forma genérica, este documento aborda o desenvolvimento de um projeto para a sociedade. Mostra os aspectos deste processo, seus pontos vitais e técnicas utilizadas. Procura explicar de forma simplificada para o cliente as principais informações necessárias para o desenvolvimento deste.

Este documento está organizado em 8 tópicos que visam uma melhor compreensão do leitor, sendo eles: introdução, posicionamento, descrição da parte interessada e do usuário, visão geral do produto, recursos do produto, restrições e intervalos de qualidade. Em todos tópicos são abordados pontos cruciais para o desenvolvimento do projeto.


>#### 1.1 Propósito
O objetivo do documento de visão, é definir todos os requisitos e o escopo inicial do projeto. Selecionando os pontos principais que deverão ser abordados durante sua primeira parte.

Este documento define as necessidades dos usuários, do projeto e da equipe. Especificando a importância do projeto para as partes envolvidas. Mas também pontuando as restrições e dificuldades do mesmo.

A finalidade do projeto é desenvolver uma aplicação web que atenda à sociedade, estendendo o papel de alunos a cidadãos. Implementando um mapa interativo do Jardim Botânico de Brasília, visamos auxiliar e incentivar a população do DF a visitar e conhecer esta atração ecológica. 

>####1.2 Problema
Atualmente poucas são as pessoas que se interessam em meio ambiente e/ou visitam o Jardim Botânico e por conta desse problema surgiu o [NOME DA APLICAÇÃO]. 

A proposta da nossa aplicação é fazer com as pessoas sejam conscientizadas à respeito do meio ambiente, tal como o Jardim Botânico e também com que cresça um interesse em visitar o Jardim através dos nossos mapas iterativos.

>####1.3. Escopo
O site do Jardim Botânico de Brasília  mostra todas as informações do próprio lugar e também possui um material de cunho educativo acerca do meio ambiente. O diferencial da nossa aplicação é que esta tem uma interface mais interativa com o usuário, possuindo mapas com trilhas, espaços do próprio JBB e muito mais. Contém também uma área para agendamentos de visitas e eventos.




### 2. Posicionamento

>#### 2.1 Oportunidade de Negócio
Jardim Botânico é um local de grande potencial turístico e educativo que infelizmente, não é muito visitado e conhecido. Uma parte significativa da população do Distrito Federal não sabe ao certo as características do parque assim como suas atrações e horários de funcionamento. Fora isso, os administradores do JBB desejam ampliar os meios pelos quais podem proporcionar educação e conscientização ambiental às pessoas interessadas.

Essa aplicação web busca aumentar a visibilidade do Jardim Botânico e informações sobre o seu funcionamento, assim como ensinar sobre o meio ambiente e conscientizar a população acerca da importância da preservação do Cerrado.

>#### 2.2. Instrução do Problema

| O problema            | Apesar do Jardim Botânico ter sido inaugurado em 1985, ele ainda é pouco conhecido pela população de Brasília. Além disso, falta de conscientização a respeito do meio ambiente é muito grande. |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| afeta                 | O Jardim Botânico e seus visitantes                                                                                                                                                             |
| cujo impacto é        | Não preservação do meio ambiente em virtude da falta de educação ambiental, mal uso dos recursos do parque devido à falta de informação sobre o funcionamento deste                             |
| uma boa solução seria | Uma aplicação web que disponilibilize informações sobre o parque, sua flora e suas trilhas, assim como educar e conscientizar os visitantes sobre o meio ambiente e sua preservação.  
          |
######_Tabela 1: Tabela de descrição do problema._

>#### 2.3. Instrução de Posição do Produto
| Para                | Jardim Botânico de Brasília                                                                                                                        |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| Que                 | Necessita informar melhor à população sobre o seu funcionamento e atrações, assim como informações de caráter educativo e de preservação ambiental |
| O (nome do produto) | [COLOCAR O FUTURO NOME DO PRODUTO AQUI]                                                                                                            |
| Que                 | é uma aplicação web                                                                                                                                |
| Diferente do        | atual site do Jardim Botânico de Brasília                                                                                                          |
| Nosso produto       | terá mapas interativos sobre trilhas, hidrografia, vegetação e espaços existentes no Jardim Botânico de Brasília                                   |
######_Tabela 2: Sentença de posição do produto._

### 3. Descrições da Parte Envolvida e do Usuário

>#### 3.1 Resumo dos Usuários

| Nome                                                          | Descrição                                                                                                   |
|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Funcionários do Jardim Botânico responsáveis por agendamentos | Usuários responsáveis por administrar o agendamento de visitas e eventos realizados no Jardim Botânico.     |
| Visitantes da aplicação web                                   | Usuários interessados em visitar o parque ou adquirir conhecimentos sobre educação e preservação ambiental. |
######_Tabela 3: Tabela de resumo do usuário._

>#### 3.2 Resumo da Parte Envolvida

| Nome                        | Descrição                                                                                                                                                | Responsabilidades                                 |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------|
| Equipe de programação       | Alunos da disciplina de Metodologias de Desenvolvimento de Software graduandos em Engenharia de Software da Universidade de Brasília - Faculdade do Gama | Desenvolvimento da aplicação web.                 |
| Equipe de Gestão de Projeto | Alunos da disciplina de Metodologias de Desenvolvimento de Software graduandos em Engenharia de Software da Universidade de Brasília - Faculdade do Gama | Gestão do projeto e da equipe de desenvolvimento. |
######_Tabela 4: Tabela de resumo da parte envolvida._
 

>#### 3.3. Ambiente do Usuário

O ambiente de uso será uma plataforma web onde o usuário poderá utilizar essa aplicação através de seus navegadores. Por essa aplicação os usuários poderão consultar todos os dados disponíveis por nossa equipe.
Essa aplicação poderá ser usada em notebooks e/ou computadores desktop com acesso a internet e 
um navegador web.
	
>#### 3.4. Perfis dos Envolvidos
>>#### 3.4.1 Equipe de Gestão de Projetos
>>#### 3.4.2. Equipe de Desenvolvimento

>#### 3.5. Perfis dos Usuários
>>#### 3.5.1. Funcionários do Jardim Botânico
>>#### 3.5.2. Usuários da Aplicação Web

>#### 3.6. Principais Necessidades da Parte do Usuário

>#### 3.7. Alternativas e Concorrência
	
>>#### 3.7.1. Jardim Botânico de Brasília
A aplicação web do Jardim Botânico de Brasília, tem funções como mostrar as informações do lugar, informar os visitantes acerca do meio ambiente e concientiza-los sobre isso. O diferencial da nossa aplicação é a interface e uma mapa bem interativo, mostrando para os visitantes as trilhas, vegetação e tudo mais, além da possibilidade do agendamento de visitas e eventos no local.


### 4. Visão Geral do Produto

>#### 4.1 Perspectiva do Produto
O produto é uma aplicação web auto contida, ou seja, não faz parte de uma aplicação maior. O ambiente necessário para utilização do produto é um computador desktop e/ou um notebook com acesso a internet e um navegador web como Chrome 51, Firefox 47 ou Edge XX ou suas versões mais atuais.

>####4.2. Resumo das Capacidades


### 5. Recursos do Produto 

>#### 5.1 Mapas interativos: o usuário poderá visualizar e interagir, para obter mais informações, com mapas das trilhas, da vegetação, da hidrografia, do mosaico fitofisionômico e dos espaços que o Jardim Botânico dispõe.

>#### 5.2 Agendar visitas ou eventos: o usuário da aplicação poderá agendar visitas ou eventos no Jardim Botânico.

>#### 5.3 Administração de visitas e eventos: funcionários do Jardim Botânico poderão acessar e administrar os pedidos de agendamento de visitas e eventos.

>#### 5.4 Confirmação de agendamentos: os usuários que agendarem visitas ou eventos no Jardim Botânico irão receber um e-mail avisando se o pedido foi aceito, recusado ou se será necessário um outro contato com a administração do parque.
* Login de funcionários: para acessar os dados de agendamento, os funcionários necessitarão logar na aplicação.


>#### 6.1 Épicos

>#### 6.2 Features

>#### 6.3 Histórias de Usuário

>#### 6.4 Matriz de Rastreabilidade de Requisitos Funcionais

>#### 6.5 Critérios de Aceitação


### 7. Restrições
Por se tratar de uma aplicativo web, as restrições do produto em relação à sua portabilidade e aplicação são básicas: um aparelho com o navegador Chrome 51, Firefox 47 ou Edge XX ou suas versões mais atuais. Também é necessário o acesso a internet. 
Em relação ao design, o site deve ser de fácil acesso para que todos usuários, de várias idades, possam utilizar. Por se tratar de uma aplicação simples, não é necessária muita manutenção, e quando acontecem não devem ser demoradas. E mesmo assim devem ser feitas nos horários de menor trafego de visitantes no site.


### 8. Requisitos Não Funcionais

>#### 8.1 Implementação
Utilizando o MVC (Model-View-Controler) como modelo de arquitetura, será desenvolvido em duas partes: O back-end  será realizado em Ruby on Rails, utilizando como banco de dados o MySQL. A parte do front-end será feita em HTML e JavaScript.

>#### 8.2 Confiabilidade
A aplicação deve manter uma conexão estável para uma boa experiencia do cliente e também deve se comprometer em gerenciar e disponibilizar dados transparentes e confiáveis aos usuários, tais como as informações sobre a trilha, vegetação e tudo mais.

>#### 8.3 Suportabilidade

>#### 8.4 Desempenho

>#### 8.5 Portabilidade
 A aplicação é utilizável nos sistemas operacionais Mac OS, Windows e distribuições do sistema Linux, desde que atendam os requisitos de sistema descritos no item 7.2.

>#### 8.6 Requisitos de sistema

A aplicação deve ser acessada em navegadores web atuais (Chrome 51, Firefox 47 ou Edge XX), tendo a necessidade de uma conexão com a internet para acesso a todos os recursos.

>#### 8.7 Requisitos de Design

A aplicação deve ter uma boa usabilidade para ter uma fácil interação com usuário, deve ser de fácil aprendizado e auto explicativa, ou seja, uma aplicação intuitiva.
Além disso, a aplicação deve conter o menor número de bugs possível e, caso estes ocorra, deve ser passíveis de recuperação.

>#### 8.8 Requisitos de Privacidade 

A aplicação deve armazenar os dados dos funcionários cadastrados para administrar os agendamentos de forma segura, garantindo que a privacidade destas informações sejam mantidas.

### 9. Requisitos de Documentação

>#### 9.1 Manual do Usuário

>#### 9.2 Ajuda On-line

>#### 9.3 Guias de Instalação e de Configuração, e Arquivo Leiame

### 10. Roadmap

### 11. Processo de ER


### 12. Cronograma

### 13. Relato de Experiência

>#### 13.1 Interação entre a equipe de Requisitos de Software

>#### 13.2 Interação entre as equipes

>#### 13.3 Sugestão de Melhoria

>#### 13.4 Lições Aprendidas

