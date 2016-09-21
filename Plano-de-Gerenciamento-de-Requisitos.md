##Plano de Gerenciamento de Requisitos
###Versão <1.7>

###Histórico de Revisões
| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 27/08 | 1.0    | Criação da estrutura            | Adaílson |
| 27/08 | 1.1    | Definição da rastreabilidade    | João Paulo |
| 30/08 | 1.2    | Definição dos requisitos da segunda release | João Paulo |
| 31/08 | 1.3    | Definição e adição da árvore de rastreabilidade | João Paulo |
| 31/08 | 1.4    | Gerenciamento de requisitos, mudanças e marcos | João Paulo |
| 31/08 | 1.5    | Definição dos atributos de requisitos | João Paulo |
| 31/08 | 1.6    | Configuração do sumário | João Paulo |
| 17/09 | 1.7    | Adição das matrizes | João Paulo |

##Sumário
#### [1. Introdução](#1-introdução-1)
>##### [1.1 Finalidade](#finalidade)
>##### [1.2 Visão Geral](#visaogeral)

#### [2. Gerenciamento de Requisitos](#2-gerenciamento-de-requisitos-1)
>##### [2.1 Organização e Responsabilidades](#organizacao)
>##### [2.2 Ferramentas](#ferramentas)
>###### [2.2.1 Ferramentas de elicitação](#elicitacao)
>###### [2.2.2 Ferramentas para gerenciamento](#gerenciamento)

#### [3. O Programa de Gerenciamento de Requisitos](#3-o-programa-de-gerenciamento-de-requisitos-1)
>##### [3.1 Identificação de Requisitos](#identificacao)
>###### [3.1.1 Descrição do Problema](#problema)
>###### [3.1.2 Identificação das Necessidades](#necessidades)
>###### [3.1.3 Definição das características](#caracteristicas)
>###### [3.1.4 Definição dos casos de uso](#casosdeuso)
>##### [3.2 Rastreabilidade](#rastreabilidade)
>###### [3.2.1 Árvore de rastreabilidade](#arvorerastreabilidade)
>###### [3.2.2 Matriz de dependências](#dependenciareq)
>###### [3.2.3 Matriz de rastreabilidade de requisitos](#matrizrastreabilidade)
>##### [3.3 Atributos](#atributos)
>###### [3.3.1 Atributos de Requisitos Funcionais (Casos de Uso)](#atributosrf)
>###### [3.3.2 Matriz de atributos dos requisitos](#matrizatributos)
>##### [3.4 Gerenciamento de Mudanças de Requisitos e fluxos de trabalho](#gerenciamentodemudancas)

#### [4. Marcos](#4-marcos-1)


###1. Introdução

####1.1 Finalidade<a name="finalidade"></a>
Esse documento tem por finalidade descrever o gerenciamento dos requisitos do projeto Jardim Botânico Web, estabelecendo os documentos, atributos, rastreabilidade dos requisitos e as respectivas responsabilidades, para o gerenciamento apropriado, afim de prever e agir previamente para reduzir impactos nas mudanças dos requisitos levantados.

####1.2 Visão Geral<a name="visaogeral"></a>
Estará organizado, este documento, de forma ao leitor obter informações sobre a organização da equipe de desenvolvimento, gerência e do cliente, bem como suas responsabilidades, bem como, as ferramentas utilizadas para elicitação e gerência de mudanças dos requisitos e a definição dos próprios requisitos dentro da abordagem de desenvolvimento de software. Define também a rastreabilidade, os atributos de requisitos e os marcos do ponto de vista da gerência de requisitos.

###2. Gerenciamento de Requisitos
####2.1 Organização e Responsabilidades<a name="organizacao"></a>
No que tange ao gerenciamento de documentos e aspectos relacionados aos requisitos temos três equipes e suas responsabilidades são descritas a seguir:

* Equipe de gerência do projeto(GPP): Responsável por elicitar e manter os requisitos e atualizá-los se houverem mudanças no plano de gerenciamento de requisitos refletindo assim todos os documentos do projeto.

* Equipe de desenvolvimento de software(MDS): Responsável por desenvolver e manter os documentos de Visão, arquitetura e diagrama de casos de uso bem como seu conteúdo.

* Cliente(Jardim botânico de Brasília): Responsável por participar das reuniões de elicitação e validação fornecendo insumos para desenvolvimento do software.

####2.2 Ferramentas<a name="ferramentas"></a>
#####2.2.1 Ferramentas de elicitação<a name="elicitacao"></a>
Para a elicitação dos requisitos optou-se pelas seguintes ferramentas:

* Entrevista: Técnica simples e direta que utiliza questões sem contexto para atingir entendimento do objetivo do projeto. Como resultado, obtém-se um início para o repositório de requisitos que será utilizado durante todo o projeto.

* Brainstorm: Essa prática envolve geração de ideias e a redução das mesmas, que gera soluções criativas resultantes da combinação de múltiplas ideias que aparentemente não têm relação entre elas. Participam os principais envolvidos para que se obtenham pontos de vista de várias pessoas podendo desenvolver assim um acordo entre todos os que participam em prol do desenvolvimento de uma solução aceitável por todos.

#####2.2.2 Ferramentas para gerenciamento<a name="gerenciamento"></a>
Para o efetivo gerenciamento dos requisitos durante o desenvolvimento da primeira fase do projeto serão utilizadas as seguintes ferramentas:

* Google drive para a documentação inicial dos requisitos elicitados.

* Wiki do Github para a documentação, baseada em versionamento, para visibilidade dos envolvidos e para repositório dos requisitos elicitados ou modificados. 

###3. O Programa de Gerenciamento de Requisitos
####3.1 Identificação de Requisitos<a name="identificacao"></a>	 	 	
#####3.1.1 Descrição do Problema<a name="problema"></a>

| ID | O problema de | afeta | cujo impacto é | Uma boa solução seria |
|----|---------------|-------|----------------|-----------------------|
| P1 | Falta de gerenciamento efetivo do JBB | o público em geral | Uma experiência pobre ao conhecer/visitar o Jardim Botânico |  Uma ferramenta de gerência que permita gerenciar os eventos e permitir visibilidade do Jardim Botânico de Brasília |

#####3.1.2 Identificação das Necessidades<a name="necessidades"></a>

| ID | Necessidade | Prioridade | Preocupações | Solução Atual | Soluções Propostas |
|----|-------------|------------|--------------|---------------|--------------------|
| P1N1 | Gerenciar eficientemente e eficazmente os agendamentos do Jardim Botânico. | Alta | Perda de produtividade nas atividades executadas pelo Jardim Botânico. | Ligações telefônicas e agendamento por papel ou planilha eletrônica. | Sistema de agendamento eletrônico com interfaces para o gerente e o usuário solicitante. |
| P1N2 | Criar visibilidade dos atrativos do JBB com elementos de educação ambiental. | Média | Falta de conhecimento dos atrativos do JBB  que ocasiona eventuais problemas para a equipe. | Site informativo. | Um sistema com mapas interativos e informações sobre as características do JBB. |

#####3.1.3 Definição das características<a name="caracateristicas"></a>

| ID | Características |
|----|-----------------|
| N1C1 | Gerenciar os agendamentos de visitas |
| N1C2 | Gerenciar os agendamentos de eventos |
| N2C3 | Divulgar atrativos naturais por meio de mapas |
| N2C4 | Divulgar atrativos dos espaços do JBB |

#####3.1.4 Definição dos casos de uso<a name="casosdeuso"></a>

| ID | Casos de uso |
|----|-----------------|
| C1UC1 | Solicitar visita |
| C1UC2 | Cancelar solicitação visita |
| C1UC3 | Confirmar agendamento de visita	 |
| C1UC4 | Recusar agendamento de visita |
| C1UC5 | Cancelar agendamento de visita |
| C2UC6| Solicitar evento |
| C2UC7| Cancelar solicitação de evento |
| C2UC8| Confirmar agendamento de evento |	
| C2UC9| Recusar agendamento de evento |	
| C2UC10| Cancelar agendamento de evento |	
| C1C2UC11| Visualizar agendamentos |	
| C3UC12| Interagir com mapa de trilhas |	
| C3UC13| Interagir com mapa de hidrografia |	
| C3UC14| Interagir com mapa da vegetação |	
| C4UC15| Interagir com mapa de espaços JBB |
| C1C2UC16| Manter usuário |	
	
####3.2 Rastreabilidade<a name="rastreabilidade"></a>

#####3.2.1 Árvore de rastreabilidade<a name="arvorerastreabilidade"></a>
![Árvore de Rastreabilidade](http://i.imgur.com/YE3VVSv.png)

#####3.2.2 Matriz de dependência dos requisitos<a name="dependenciareq"></a>
![Matriz de dependência dos requisitos](http://i.imgur.com/HWNgMd7.png)

#####3.2.3 Matriz de rastreabilidade dos requisitos<a name="matrizrastreabilidade"></a>
![Matriz de rastreabilidade](http://i.imgur.com/MLrryz0.jpg)

A planilha completa pode ser conferida em detalhes através do link [Matrizes de requisitos](https://docs.google.com/spreadsheets/d/1pVrEt4H-Hff6P6yfzuY55twsUEHAr1WYElj2d4ngiZ0/edit?usp=sharing)
####3.3 Atributos<a name="atributos"></a>
#####3.3.1 Atributos de Requisitos Funcionais (Casos de Uso)<a name="atributosrf"></a>
Os atributos dos requisitos são as propriedades inerentes a estes. Capturam informações importantes que são utilizadas para uma melhor gerência de requisitos e de projeto.
Os atributos definidos para o projeto Jardim Botânico Web são:

| Atributo | Descrição |
|----------|-----------|
| Status | Indica o grau de completude do requisito. |
| Prioridade | Declara a importância relativa do requisito para os envolvidos. |
| Complexidade | Indica o nível de esforço necessário para a implementação do requisito. |

Para os atributos descritos acima foram definidos os valores que cada um pode assumir:

**Status**

| Nível | Descrição |
|-------|-----------|
| Completo | Indica que o requisito foi realizado e implementado no sistema |
| Em progresso | Indica que o requisito está em processo de implementação no sistema |
| Não iniciado | Indica que o requisito foi identificado e espera o início de sua implementação|

**Prioridade**

| Nível | Descrição |
|-------|-----------|
| Alta | Indica que o requisito é de suma importância, agregando grande valor aos usuários |
| Média | Indica que o requisito possui relativa importância, podendo ser implementado quando for de interesse do cliente |
| Baixa | Indica que o requisito  possui pequena importância, representando uma funcionalidade opcional do sistema |

**Complexidade**

| Nível | Descrição |
|-------|-----------|
| Alta | Indica que o requisito possui alto nível de dificuldade, exigindo um grande nível de esforço para sua implementação |
| Média | Indica que o requisito possui um relativo nível de dificuldade, exigindo um nível moderado de esforço para sua implementação |
| B[img]aixa | Indica que o requisito possui um baixo nível de dificuldade, exigindo um baixo nível de esforço para sua implementação |

#####3.3.2 Matriz de atributos dos requisitos<a name="matrizatributos"></a>
![Matriz de atributos dos requisitos](http://i.imgur.com/fFM3RPW.png)

####3.4 Gerenciamento de Mudanças de Requisitos e fluxos de trabalho<a name="gerenciamentodemudancas"></a>

Os requisitos elicitados serão documentados, em primeira instância, pela equipe de gerência de projeto logo após aplicação das técnicas de elicitação com o cliente. Após a documentação os requisitos serão comunicados à equipe de desenvolvimento que descreverá os níveis de requisitos até chegar no nível de desenvolvimento. Após a descrição das funcionalidades a equipe de gerência, juntamente ao cliente, validará as informações desenvolvidas e após isso os requisitos estarão prontos para serem desenvolvidos.

Quando as mudanças ocorrerem, a equipe de gerência terá por obrigação comunicar as partes envolvidas e atualizar os planos de gerenciamento, causando assim um efeito onde o cliente terá visibilidade da mudança e a equipe de desenvolvimento terá de se adequar às mudanças propostas por quaisquer partes envolvidas. 

###4. Marcos
O Plano de Gerenciamento de Requisitos deve ser revisado sempre ao fim de cada iteração, visto que as mudanças que podem ocorrer devem ser atualizadas em todos os documentos, este plano deve estar de acordo com todas as fontes de informação do projeto.

Estão previstas mais 2 (duas) revisões a partir da data atual (31/08/2016) ao fim das iterações três e quatro, quando ocorrerá a primeira entrega do projeto.