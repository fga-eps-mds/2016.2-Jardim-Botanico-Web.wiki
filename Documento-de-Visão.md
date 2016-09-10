# Documento de Visão


| **Versão** | **Data** | **Descrição da Atualização** | **Responsável** |
|------------|------------------------|------------|------------------------|
| 1.0.0 | 16/08/2016 | Início do documento e criação do sumário | Isaque Alves, Mariana Mendes |
| 1.0.1 | 17/08/2016| Início da Introdução | Bernardo Henrique |
| 1.0.1 | 20/08/2016 | Finalização da Introdução | João Henrique, Bernardo Henrique |
| 1.0.2 | 20/08/2016 | Posicionamento e descrição da parte interessada e do usuário | Mariana Mendes, Isaque Alves 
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
>##### [1.2 Problema](#12-problema-1)
>##### [1.3 Escopo](#13-escopo-1)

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
O presente documento tem por base a descrição do desenvolvimento de um projeto à serviço da sociedade, o Jardim Botânico Web. Serão explicitados os aspectos deste processo, seus pontos vitais e as técnicas utilizadas em sua execução, visando uma melhor definição do projeto de forma simplificada. O documento está organizado em 8 tópicos que visam uma melhor compreensão do leitor, sendo eles: introdução, posicionamento, descrição da parte interessada e do usuário, visão geral do produto, recursos do produto, restrições e intervalos de qualidade. Em todos os tópicos são abordados pontos cruciais para o desenvolvimento do projeto.


>### 1.1 Propósito

>O objetivo do documento de visão é definir todos os requisitos e o escopo inicial do projeto, selecionando os pontos principais que deverão ser abordados durante sua primeira parte.
Este documento define as necessidades dos usuários, do projeto e da equipe, especificando a importância do projeto para as partes envolvidas e também pontuando suas restrições e dificuldades.
A finalidade do projeto é desenvolver uma aplicação web que atenda à sociedade, estendendo o papel de alunos a cidadãos. Implementando uma ferramenta que permita gerenciar os eventos e dê mais visibilidade ao Jardim Botânico de Brasília (JBB), objetiva-se auxiliar e incentivar a população do Distrito Federal a visitar e conhecer a atração ecológica.


>### 1.2 Problema

>Não raro, questões ambientais e visitas a jardins botânicos são negligenciadas pela população. Em virtude da necessidade de um gerenciamento rápido e ágil das visitas e eventos do Jardim Botânico de Brasília, surgiu a proposta da aplicação Jardim Botânico Web. O objetivo é aumentar o interesse de visitantes ao JBB por meio da produção de uma plataforma que auxilie na gerência e na visibilidade do parque, além de estimular o senso crítico da população sobre a preservação ambiental


>### 1.3 Escopo

>O site do Jardim Botânico de Brasília permite a visualização de todas as informações do espaço e também possui material de cunho educativo acerca do meio ambiente. O diferencial do Jardim Botânico Web está em sua interface mais interativa com o usuário, mapas com trilhas de localização e área para agendamento de visitas e eventos.


## 2. Posicionamento

>### 2.1 Oportunidade de Negócio
>O Jardim Botânico de Brasília é um local de grande potencial turístico e educativo, mas infelizmente pouco visitado e conhecido. Uma parte significativa da população do Distrito Federal não conhece a área, assim como suas atrações e horários de funcionamento. Neste sentido, os administradores do Jardim Botânico de Brasília desejam ampliar os meios pelos quais podem proporcionar turismo e conscientização ambiental às pessoas interessadas.
Essa aplicação web busca auxiliar na visibilidade e no gerenciamento do Jardim Botânico, assim como ensinar sobre o meio ambiente e conscientizar a população acerca da importância da preservação do Cerrado.

>### 2.2 Instrução do Problema

>*Tabela 1: Tabela de descrição do problema.*

>| ID | P1 |
|------------|------------------------|
| O problema | Apesar do Jardim Botânico (JBB) ter sido inaugurado em 1985, ele ainda não possui um plano de gerenciamento efetivo. A dificuldade de agendar visitas ou eventos no JBB, tanto por parte dos funcionários quanto por parte dos visitantes, gera a falta de visibilidade do parque. |
| Afeta | o Jardim Botânico de Brasília e seus visitantes.|
| Cujo impacto é: | a experiência superficial dos visitantes do Parque |
| Uma boa solução seria | uma aplicação web que disponibilize informações sobre o parque, além de possuir suporte para agendamentos de visitas e eventos |


>### 2.3 Instrução de Posição de Produto

>*Tabela 2: Sentença de posição do produto*

>| Para | Jardim Botânico de Brasília |
|------------|------------------------|
| Que | necessita informar melhor a população sobre o seu funcionamento, suas atrações e seu caráter educativo. Também é necessária a organização eficiente de eventos e visitas para um maior proveito por parte do público |
| O (nome do produto) | Jardim Botânico Web |
| Que | é uma aplicação web |
| Diferente do | atual site do Jardim Botânico de Brasília |
| Nosso produto | apresenta mapas interativos que indicam as trilhas do Jardim Botânico de Brasília, suas informações locais, hidrográficas e fitofisionômicas, além de uma parte reservada para o agendamento de visitas e eventos |


## 3. Descrições da Parte Envolvida e do Usuário

>### 3.1 Resumo do Usuário

>*Tabela 3: Tabela de resumo do usuário*

>| Nome | Descrição |
|------------|------------------------|
| Funcionários do Jardim Botânico de Brasília | Usuários responsáveis por administrar o agendamento de visitas e eventos.|
| Visitantes da aplicação web | Usuários interessados em visitar o parque ou adquirir conhecimentos sobre educação e preservação ambiental. |


>### 3.2 Resumo da Parte Envolvida

>*Tabela 4: Tabela de resumo da parte envolvida*

>| Nome | Descrição | Responsabilidades |
|-------|-----------|-------------------|
| Equipe de programação | Alunos da disciplina de Metodologias de Desenvolvimento de Software e Gestão e Produção de Portfólios, graduandos em Engenharia de Software da Universidade de Brasília - Faculdade do Gama.| Desenvolvimento da aplicação web.|
| Equipe de Gestão de Projeto | Alunos da disciplina de Gestão de Projeto Portfólio de Software graduandos em Engenharia de Software da Universidade de Brasília - Faculdade do Gama. | Gestão do projeto e da equipe de desenvolvimento. |


>### 3.3 Ambiente do Usuário

>O ambiente de uso será uma plataforma web a ser utilizada pelos usuários  por meio de seus navegadores. Pela aplicação, os usuários poderão consultar todos os dados disponíveis. A plataforma poderá ser utilizada em notebooks, celulares e/ou computadores desktop com acesso a internet e um navegador web.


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

>>| Representantes |  |
| ---- | -------------------------- |
|| Adailson dos Santos - 13/0140724 |
|| Daniel Teles - 12/0114411 |
|| Gustavo Moreira - 11/0061250 |
|| João Paulo Alves - 10/0013929 |
|| Nicácio Arruda - 13/0015857 |
| Descrição | Gerentes |
| Tipo | Alunos da disciplina de Gestão e Produção de Portifolios graduandos em Engenharia de Software da Universidade de Brasília - Faculdade do Gama |
| Responsabilidades | Desenvolver, testar e implementar. |
| Envolvimento | Médio |


>### 3.5 Perfis dos Usuários

>>### 3.5.1 Funcionários do Jardim Botânico

>>| Representantes | Funcionários do Jardim Botânico  |
| ---- | -------------------------- |
| Descrição | Responsáveis por administrar agendamentos de visitas e eventos |
| Tipo | Usuário que possui acesso à parte restrita da aplicação e à agenda de visitas e eventos que são solicitados |
| Responsabilidade | Garantir que o agendamento seja feito |
| Envolvimento | Alto |

>>### 3.5.2 Usuários da Aplicação

>>| Representantes | Visitante |
| ---- | -------------------------- |
| Descrição | Qualquer cidadão que tem curiosidade em conhecer o Jardim Botânico de Brasília e que se interesse em aprender sobre o meio ambiente. |
| Tipo | Usuários que possuem acesso a um computador desktop e/ou notebooks e acesso à internet. |
| Responsabilidade | O usuário não terá responsabilidade sobre a aplicação web. |
| Envolvimento | Baixo |


>### 3.6 Principais Necessidades da Parte do Usuário

>*Tabela 9: Tabela das principais necessidades da parte do usuário*

>| ID | Necessidade | Prioridade | Preocupações | Proposta de Solução | Solução Atual |
|-----|-------------|------------|--------------|---------------------|---------------|
|P1N1| Gerenciar de forma eficaz os agendamentos do Jardim Botânico. | Alta | Perda de produtividade nas atividades executadas pelo Jardim Botânico de Brasília | Sistema de agendamento eletrônico com interfaces para o gerente e o usuário solicitante.|Ligações telefônicas e agendamento por papel ou planilha eletrônica.|
|P1N2| Criar visibilidade dos atrativos do Jardim Botânico de Brasília com elementos de educação ambiental. | Média | Falta de conhecimento dos atrativos do Jardim Botânico de Brasília, o que ocasiona eventuais problemas para a equipe | Site informativo do Jardim Botânico de Brasília | Um sistema com mapas interativos e informações sobre as características do Jardim Botânico |


>### 3.7 Alternativas e Concorrência


>>### 3.7.1 Site atual do Jardim Botânico de Brasília
A aplicação web do Jardim Botânico de Brasília apresenta caráter informativo, institucional e educativo. Entretanto, carente de efetividade no agendamento de eventos e visitas.  O principal diferencial do Jardim Botânico Web será um mapa interativo e um maior suporte para agendamentos de visitas e eventos.


## 4. Visão Geral do Produto


>### 4.1 Perspectiva do Produto

>A aplicação visa auxiliar a gerência do parque, otimizando a organização de eventos e melhorando a interação do usuário com o parque pelo mapa interativo e pela parte dedicada à visibilidade dos espaços do JBB.
O produto é uma aplicação web auto contida, ou seja, não faz parte de uma aplicação maior. O ambiente necessário para utilização do produto é um computador desktop e/ou um notebook com acesso a internet e um navegador web.


>### 4.2 Resumo das Capacidades

>*Tabela 10: Tabela do resumo das capacidades*

>| Benefício para o Cliente | Recursos de Suporte |
|---|---|
| Apresentar as áreas de visitação | Mapa interativo indicando os caminhos das trilhas |
| Divulgação das áreas de visitação | Mapa mostrará ao usuário os locais do parque |
| Conscientização dos usuários | Área destinada para educação ambiental |
| Possuir acesso à informações facilitado | Área destinada para informações sobre o parque |
| Facilitar agendamento e organização de visitas e eventos | Aplicação para marcar e organizar eventos e excursões |
| Visibilidade em mídias sociais | Capacidade de compartilhar em redes sociais informações sobre o site |
| Facilidade de interação entre o usuário e aplicação | Usuários poderão se comunicar com a aplicação |


## 5. Recursos do Produto

* **Mapas interativos**: o usuário poderá visualizar e interagir para obter mais informações, com mapas de localização das trilhas, da vegetação, da hidrografia, do mosaico fitofisionômico e dos espaços que o Jardim Botânico de Brasília dispõe.

* **Agendar visitas ou eventos**: o usuário da aplicação poderá agendar visitas ou eventos no Jardim Botânico.
>* **Login de Visitantes**: para agendar visitas ou eventos ao parque.

* **Administração de visitas e eventos**: funcionários do Jardim Botânico poderão acessar e administrar os pedidos de agendamento de visitas e eventos.

* **Confirmação de agendamentos**: os usuários que agendarem visitas ou eventos no Jardim Botânico irão receber um e-mail avisando se o pedido foi aceito, recusado ou se será necessário um outro contato com a administração do parque.
>* **Login de funcionários**: para acessar os dados de agendamento, os funcionários necessitarão logar na aplicação.


## 6. Restrições

Por se tratar de uma aplicação web, as restrições do produto em relação à sua portabilidade e aplicação são básicas: um aparelho com o navegador Chrome 51, Firefox 47 ou Edge XX ou suas versões mais atuais. Também é necessário o acesso à internet.
Em relação ao design, o site deve ser de fácil acesso para que todos os usuários, de variadas idades, possam utilizar. Por se tratar de uma aplicação simples, não exige manutenção frequente, mas quando necessária, deve ser feita nos horários de menor tráfego de visitantes no site e sem demora.



## 7. Intervalos de Qualidade

>### 7.1 Requisitos de Implementação

>Utilizando o MVC (Model-View-Controler) como modelo de arquitetura, será desenvolvido em duas partes: O back-end  será realizado em Ruby on Rails, utilizando como banco de dados o MySQL. A parte do front-end será feita em HTML e JavaScript.


>### 7.2 Requisitos de sistema

>A aplicação deve ser acessada em navegadores web atuais (Chrome 51, Firefox 47 ou Edge XX), tendo a necessidade de uma conexão com a internet para acesso a todos os recursos.


>### 7.3 Requisitos de Design

>A aplicação precisa ter uma boa usabilidade para ter uma fácil interação com o usuário. Deve ser intuitiva, auto explicativa. Além disso, a aplicação deve conter o menor número de bugs possível e, caso estes ocorram, devem ser passíveis de recuperação.


>### 7.4 Requisitos de Portabilidade

>A aplicação é utilizável nos sistemas operacionais Mac OS, Windows e distribuições do sistema Linux, desde que atendam os requisitos de sistema descritos no item 7.2.


>### 7.5 Requisitos de Confiança

>A aplicação deve manter uma conexão estável para uma boa experiência do cliente e também deve se comprometer em gerenciar e disponibilizar dados transparentes e confiáveis aos usuários, tais como as informações sobre a trilha e vegetação.


>### 7.6 Requisitos de Privacidade

>A aplicação deve armazenar os dados dos funcionários cadastrados para administrar os agendamentos de forma segura, garantindo que a privacidade destas informações sejam mantidas.


## 8. Referências

IBM Knowledge Center: Gerenciando e Compondo os Requisitos - Trabalhando no Web Client - Definindo Requisitos - Documento de Visão / Rational Team Concert. Disponível em: http://www.ibm.com/support/knowledgecenter/SSCP65_4.0.7/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html?lang=pt-br. Acessado em: 21/08/2016 - 17:22

Jardim Botânico de Brasília. Disponível em:
<http://www.jardimbotanico.df.gov.br/> Acessado em: 20/08/2016 - 09:30
