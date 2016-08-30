# Documento de Visão


| **Versão** | **Data** | **Descrição da Atualização** | **Responsável** |
|------------|------------------------|------------|------------------------|
| 1.0.0 | 16/08/2016 | Início do documento e criação do sumário | Isaque Alves, Mariana Mendes |
| 1.0.1 | 17/08/2016| Início da Introdução | Bernardo Henrique |
| 1.0.1 | 20/08/2016 | Finalização da Introdução | João Henrique, Bernardo Henrique |
| 1.0.2 | 20/08/2016 | Posicionamento e descrição da parte interessada e do usuário | Mariana Mendes, Isaque Alves |
| 1.0.3 | 20/08/2016 | Visão geral do Produto | Bernardo Henrique |
| 1.0.4 | 21/08/2016 | Recursos do Produto | Diego França |

| 1.0.5 | 21/08/2016 | Intervalos de Confiança | Isaque Alves, João Henrique |
| 1.0.5 | 21/08/2016 | Referências | Isaque Alves, Mariana Mendes |

| 1.1.0 | 22/08/2016 | Revisão do Documento | Bernardo Henrique, Diego França, Isaque Alves, João Henrique, Mariana Mendes |
| 1.1.1 | 22/08/2016 | Adaptação dos Documentos para a Wiki | João Henrique |
| 1.1.2 | 25/08/2016 | Revisão | Bernardo Henrique, Isaque Alves, João Henrique, Mariana Mendes |
| 1.1.3 | 26/08/2016 | Revisão | Isaque Alves, Mariana Mendes |


## Sumário
___

#### [1. Introdução](#1-introdução-1)
>##### [1.1 Propósito](#11-propósito-1)
>##### [1.2 Escopo](#12-escopo-1)
>##### [1.3 Referências](#13-referências-1)

#### [2. Posicionamento](#2-posicionamento-1)
>##### [2.1 Oportunidade de Negócio](#21-oportunidade-de-negócio-1)
>##### [2.2 Instrução do Problema](#22-instrução-do-problema-1)
>##### [2.3 Instrução de Posição de Produto](#23-instrução-de-posição-de-produto-1)

#### [3. Descrições da Parte Envolvida e do Usuário](#3-descrições-da-parte-envolvida-e-do-usuário-1)
>##### [3.1 Resumo do Usuário](#31-resumo-do-usuário-1)
>##### [3.2 Resumo da Parte Envolvida](#32-resumo-da-parte-envolvida-1)
>##### [3.3 Ambiente do Usuário](#33-ambiente-do-usuário-1)
>##### [3.4 Perfis dos Envolvidos](#34-perfis-dos-envolvidos-1)

>>##### [3.4.1 Equipe de Gestão de Projetos](#341-equipe-de-gestão-de-projetos-1)
>>##### [3.4.2 Equipe de Desenvolvimento](#342-equipe-de-desenvolvimento-1)

>##### [3.5 Perfis dos Usuários](#35-perfis-dos-usuários-1)

>>##### [3.5.1 Funcionários do Jardim Botânico](#351-funcionários-do-jardim-botânico-1)
>>##### [3.5.2 Usuários da Aplicação](#352-usuários-da-aplicação-1)

>##### [3.6 Principais Necessidades da Parte do Usuário](#36-principais-necessidades-da-parte-do-usuário-1)
>##### [3.7 Alternativas e Concorrência](#37-alternativas-e-concorrência-1)

>>##### [3.7.1 Jardim Botânico de Brasília](#371-jardim-botânico-de-brasília-1)


#### [4. Visão Geral do Produto](#4-visão-geral-do-produto-1)
>##### [4.1 Perspectiva do Produto](#41-perspectiva-do-produto-1)
>##### [4.2 Resumo das Capacidades](#42-resumo-das-capacidades-1)

#### [5. Recursos do Produto](#5-recursos-do-produto-1)

#### [6. Restrições](#6-restrições-1)

#### [7. Intervalos de Qualidade](#7-intervalos-de-qualidade-1)
>##### [7.1 Requisitos de Implementação](#71-requisitos-de-implementação-1)
>##### [7.2 Requisitos de sistema](#72-requisitos-de-sistema-1)
>##### [7.3 Requisitos de Design](#73-requisitos-de-design-1)
>##### [7.4 Requisitos de Portabilidade](#74-requisitos-de-portabilidade-1)
>##### [7.5 Requisitos de Confiança](#75-requisitos-de-confiança-1)
>##### [7.6 Requisitos de Privacidade](#76-requisitos-de-privacidade-1)

#### [8. Referências](#8-referências-1)

___


## 1. Introdução
De forma genérica, este documento aborda o desenvolvimento de um projeto para a sociedade. Mostra os aspectos deste processo, seus pontos vitais e técnicas utilizadas.    Procura explicar de forma simplificada para o cliente as principais informações necessárias para o desenvolvimento deste.
Este documento está organizado em 8 tópicos que visam uma melhor compreensão do leitor, sendo eles: introdução, posicionamento, descrição da parte interessada e do usuário, visão geral do produto, recursos do produto, restrições e intervalos de qualidade. Em todos tópicos são abordados pontos cruciais para o desenvolvimento do projeto.


>### 1.1 Propósito

>O objetivo do documento de visão, é definir todos os requisitos e o escopo inicial do projeto. Selecionando os pontos principais que deverão ser abordados durante sua primeira parte.
Este documento define as necessidades dos usuários, do projeto e da equipe. Especificando a importância do projeto para as partes envolvidas. Mas também pontuando as restrições e dificuldades do mesmo.
A finalidade do projeto é desenvolver uma aplicação web que atenda à sociedade, estendendo o papel de alunos a cidadãos. Implementando um mapa interativo do Jardim Botânico de Brasília, visamos auxiliar e incentivar a população do DF a visitar e conhecer esta atração ecológica


>### 1.2 Escopo

>Atualmente poucas são as pessoas que se interessam em meio ambiente e/ou visitam o Jardim Botânico e por conta desse problema surgiu o [NOME DA APLICAÇÃO].
A proposta da nossa aplicação é fazer com as pessoas sejam conscientizadas à respeito do meio ambiente, tal como o Jardim Botânico e também com que cresça um interesse em visitar o Jardim através dos nossos mapas iterativos.


>### 1.3 Referências

>O site do Jardim Botânico de Brasília  mostra todas as informações do próprio lugar e também possui um material de cunho educativo acerca do meio ambiente. O diferencial da nossa aplicação é que esta tem uma interface mais interativa com o usuário, possuindo mapas com trilhas, espaços do próprio JBB e muito mais. Contém também uma área para agendamentos de visitas e eventos.


## 2. Posicionamento

>### 2.1 Oportunidade de Negócio
>O Jardim Botânico é um local de grande potencial turístico e educativo que infelizmente, não é muito visitado e conhecido. Uma parte significativa da população do Distrito Federal não sabe ao certo as características do parque assim como suas atrações e horários de funcionamento. Fora isso, os administradores do JBB desejam ampliar os meios pelos quais podem proporcionar educação e conscientização ambiental às pessoas interessadas.
>Essa aplicação web busca aumentar a visibilidade do Jardim Botânico e informações sobre o seu funcionamento, assim como ensinar sobre o meio ambiente e conscientizar a população acerca da importância da preservação do Cerrado.


>### 2.2 Instrução do Problema

>*Tabela 1: Tabela de descrição do problema.*

>| O problema | Apesar do Jardim Botânico ter sido inaugurado em 1985, ele ainda é pouco conhecido pela população de Brasília. Além disso, falta de conscientização a respeito do meio ambiente é muito grande. |
|------------|------------------------|
| Afeta | O Jardim Botânico e seus visitantes.|
| Cujo impacto é: | Não preservação do meio ambiente em virtude da falta de educação ambiental, mal uso dos recursos do parque devido à falta de informação sobre o funcionamento deste |
| Uma boa solução seria | Uma aplicação web que disponilibilize informações sobre o parque, sua flora e suas trilhas, assim como educar e conscientizar os visitantes sobre o meio ambiente e sua preservação |


>### 2.3 Instrução de Posição de Produto

>*Tabela 2: Sentença de posição do produto*

>| Para | Jardim Botânico de Brasília |
|------------|------------------------|
| Que | necessita informar melhor à população sobre o seu funcionamento e atrações, assim como informações de caráter educativo e de preservação ambiental |
| O (nome do produto) | [COLOCAR O FUTURO NOME DO PRODUTO AQUI] |
| Que | é uma aplicação web |
| Diferente do | atual site do Jardim Botânico de Brasília |
| Nosso produto | terá mapas interativos sobre trilhas, hidrografia, vegetação e espaços existentes no Jardim Botânico de Brasília. |


## 3. Descrições da Parte Envolvida e do Usuário

>### 3.1 Resumo do Usuário

>*Tabela 3: Tabela de resumo do usuário*

>| Nome | Descrição |
|------------|------------------------|
| Funcionários do Jardim Botânico responsáveis por agendamentos | Usuários responsáveis por administrar o agendamento de visitas e eventos realizados no Jardim Botânico. |
| Visitantes da aplicação web | Usuários interessados em visitar o parque ou adquirir conhecimentos sobre educação e preservação ambiental. |


>### 3.2 Resumo da Parte Envolvida

>*Tabela 4: Tabela de resumo da parte envolvida*

>| Nome | Descrição | Responsabilidades |
|---|---|---|
| Equipe de programação | Alunos da disciplina de Metodologias de Desenvolvimento de Software graduandos em Engenharia de Software da Universidade de Brasília - Faculdade do Gama | Desenvolvimento da aplicação web. |
| Equipe de Gestão de Projeto | Alunos da disciplina de Gestão Projeto e Portifólio de Software graduandos em Engenharia de Software da Universidade de Brasília - Faculdade do Gama | Gestão do projeto e da equipe de desenvolvimento. |


>### 3.3 Ambiente do Usuário

>O ambiente de uso será uma plataforma web onde o usuário poderá utilizar essa aplicação através de seus navegadores. Por essa aplicação os usuários poderão consultar todos os dados disponíveis por nossa equipe.
Essa aplicação poderá ser usada em notebooks e/ou computadores desktop com acesso a internet e um navegador web.


>### 3.4 Perfis dos Envolvidos

>>### 3.4.1 Equipe de Gestão de Projetos

>>*Tabela 5: Tabela da Equipe de Gestão de Projetos*

>>| Representantes |  |
| ---- | -------------------------- |
|| Adailson dos Santos - 13/0140724 |
|| Daniel Teles - 12/0114411 |
|| Gustavo Moreira - 11/0061250 |
|| João Paulo Alves - 10/0013929 |
|| Nicácio Arruda - 13/0015857 |
| Descrição | Gerentes |
| Tipo | Alunos da disciplina de Gestão e Produção de Portifolios graduandos em Engenharia de Software da Universidade de Brasília - Faculdade do Gama |
| Responsabilidades | Gestão do projeto e da equipe de desenvolvimento. |
| Envolvimento | Alto |


>>### 3.4.2 Equipe de Desenvolvimento

>>*Tabela 6: Tabela da equipe de desenvolvimento*

>>| Representantes |  |
| ---- | -------------------------- |
|| Bernardo Henrique Rosa - 14/0131973 |
|| Diego Barbosa da Mota França - 14/0136355 |
|| Isaque Alves - 14/0144544 |
|| João Henrique Egewarth - 14/0145575 |
|| Mariana Mendes - 14/0154027 |
| Descrição | Desenvolvedores |
| Tipo | Alunos da disciplina de Metodologias de Desenvolvimento de Software graduandos em Engenharia de Software da Universidade de Brasília - Faculdade do Gama |
| Responsabilidades | Desenvolver, testar, elaborar a arquitetura do projeto e implementar |
| Envolvimento | Alto |


>### 3.5 Perfis dos Usuários

>>### 3.5.1 Funcionários do Jardim Botânico

>>| Representantes | Funcionários do Jardim Botânico  |
| ---- | -------------------------- |
| Descrição | Funcionários do Jardim Botânico responsáveis por agendamentos de visitas e eventos |
| Tipo | Funcionário que possui acesso a parte restrita da aplicação e agenda as visitas que são solicitadas |
| Responsabilidade | Garantir que o agendamento seja feito |
| Envolvimento | Alto |

>>### 3.5.2 Usuários da Aplicação

>>| Representantes | Usuários da aplicação web |
| ---- | -------------------------- |
| Descrição | Botânico e também que tenha vontade de aprender sobre o meio ambiente. |
| Tipo | Usuários que possuem acesso à internet e acesso a um computador desktop e/ou notebooks. |
| Responsabilidade | O usuário não terá responsabilidade sobre a aplicação web. |
| Envolvimento | Baixo |


>### 3.6 Principais Necessidades da Parte do Usuário
| Necessidade        | Prioridade | Solução atual                     | Solução proposta                                 |
|--------------------|------------|-----------------------------------|--------------------------------------------------|
| Compartilhar notas | Alta       | Outras formas de compartilhamento | Web-Site que permite o compartilhamento de notas |
|                    |            |                                   |                                                  |
|                    |            |                                   |                                                  |
>*Tabela 9: Tabela das principais necessidades da parte do usuário*

>|Necessidade | Prioridade | Preocupações | Proposta de Solução |
|---|---|---|---|
| Conhecimento acerca do Jardim Botânico | Alta | Ninguém se interessar por esse assunto | Fazer um mapa e uma interface interativa e de fácil acesso para chamar atenção de todos. |
| Conscientização e educação à respeito do meio ambiente | Alta | Falta de comprometimento e interesse com o meio ambiente | Mostrar os conteúdos educativos de uma forma atrativa. |
| Agendamento de visitas e eventos | Alta | Não conseguir atender as pessoas que marcam visitas ou eventos no Jardim Botânico, ou o agendamento falhar. |Criar uma forma fácil e segura de agendamento, tanto para os visitantes quanto para o administrador dos agendamentos. |


>### 3.7 Alternativas e Concorrência


>>### 3.7.1 Jardim Botânico de Brasília
A aplicação web do Jardim Botânico de Brasília, tem funções como mostrar as informações do lugar, informar os visitantes acerca do meio ambiente e conscintiza lós sobre isso. O diferencial da nossa aplicação é a interface e uma mapa bem interativo, mostrando para os visitantes as trilhas, vegetação e tudo mais, além da possibilidade do agendamento de visitas e eventos no local.


## 4. Visão Geral do Produto


>### 4.1 Perspectiva do Produto

>O produto é uma aplicação web auto contida, ou seja, não faz parte de uma aplicação maior. O ambiente necessário para utilização do produto é um computador desktop e/ou um notebook com acesso a internet e um navegador web como Chrome 51, Firefox 47 ou Edge XX ou suas versões mais atuais.


>### 4.2 Resumo das Capacidades

>*Tabela 10: Tabela do resumo das capacidades*

>| Benefício para o Cliente | Recursos de Suporte |
|---|---|
| Delimitar o espaço de visitação | Mapa interativo indicando os caminhos das trilhas |
| Divulgação das áreas de visitação | Mapa mostrará ao usuário os locais do parque |
| Conscientização dos usuários | Área destinada para educação ambiental |
| Possuir acesso à informações facilitado | Área destinada para informações sobre o parque |
| Facilitar agendamento e organização de visitas e eventos | Aplicação para marcar e organizar eventos e excursões |


## 5. Recursos do Produto

* Mapas interativos: o usuário poderá visualizar e interagir, para obter mais informações, com mapas das trilhas, da vegetação, da hidrografia, do mosaico fitofisionômico e dos espaços que o Jardim Botânico dispõe.

* Agendar visitas ou eventos: o usuário da aplicação poderá agendar visitas ou eventos no Jardim Botânico.

* Administração de visitas e eventos: funcionários do Jardim Botânico poderão acessar e administrar os pedidos de agendamento de visitas e eventos.

* Confirmação de agendamentos: os usuários que agendarem visitas ou eventos no Jardim Botânico irão receber um e-mail avisando se o pedido foi aceito, recusado ou se será necessário um outro contato com a administração do parque.

* Login de funcionários: para acessar os dados de agendamento, os funcionários necessitarão logar na aplicação.


## 6. Restrições

Por se tratar de uma aplicativo web, as restrições do produto em relação à sua portabilidade e aplicação são básicas: um aparelho com o navegador Chrome 51, Firefox 47 ou Edge XX ou suas versões mais atuais. Também é necessário o acesso a internet.
Em relação ao design, o site deve ser de fácil acesso para que todos usuários, de várias idades, possam utilizar. Por se tratar de uma aplicação simples, não é necessária muita manutenção, e quando acontecem não devem ser demoradas. E mesmo assim devem ser feitas nos horários de menor trafego de visitantes no site.


## 7. Intervalos de Qualidade

>### 7.1 Requisitos de Implementação

>Utilizando o MVC (Model-View-Controler) como modelo de arquitetura, será desenvolvido em duas partes: O back-end  será realizado em Ruby on Rails, utilizando como banco de dados o MySQL. A parte do front-end será feita em HTML e JavaScript.


>### 7.2 Requisitos de sistema

>A aplicação deve ser acessada em navegadores web atuais (Chrome 51, Firefox 47 ou Edge XX), tendo a necessidade de uma conexão com a internet para acesso a todos os recursos.


>### 7.3 Requisitos de Design

>A aplicação deve ter uma boa usabilidade para ter uma fácil interação com usuário, deve ser de fácil aprendizado e auto explicativa, ou seja, uma aplicação intuitiva.
Além disso, a aplicação deve conter o menor número de bugs possível e, caso estes ocorra, deve ser passíveis de recuperação.


>### 7.4 Requisitos de Portabilidade

>A aplicação é utilizável nos sistemas operacionais Mac OS, Windows e distribuições do sistema Linux, desde que atendam os requisitos de sistema descritos no item 7.2.


>### 7.5 Requisitos de Confiança

>A aplicação deve manter uma conexão estável para uma boa experiencia do cliente e também deve se comprometer em gerenciar e disponibilizar dados transparentes e confiáveis aos usuários, tais como as informações sobre a trilha, vegetação e tudo mais.


>### 7.6 Requisitos de Privacidade

>A aplicação deve armazenar os dados dos funcionários cadastrados para administrar os agendamentos de forma segura, garantindo que a privacidade destas informações sejam mantidas.


## 8. Referências

IBM Knowledge Center: Gerenciando e Compondo os Requisitos - Trabalhando no Web Client - Definindo Requisitos - Documento de Visão / Rational Team Concert. Disponível em: http://www.ibm.com/support/knowledgecenter/SSCP65_4.0.7/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html?lang=pt-br. Acessado em: 21/08/2016 - 17:22

Jardim Botânico de Brasília. Disponível em:
<http://www.jardimbotanico.df.gov.br/> Acessado em: 20/08/2016 - 09:30
