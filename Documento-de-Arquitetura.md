# Documento de Arquitetura

 **Versão** | **Data** | **Descrição da Atualização** | **Responsável** |
|------------|------------------------|------------|------------------------|
| 1.0.0 | 20/08/2016 | Criação do Documento e Sumário | Isaque Alves, Mariana Mendes |
| 1.0.1 | 22/08/2016| Introdução e Representação da Arquitetura | Mariana Mendes |
| 1.0.2 | 22/08/2016 | Alteração na Introdução | Diego França |
| 1.0.3 | 22/08/2016 | Metas e Restições da Arquitetura | Bernardo Henrique, Isaque Alves, João Henrique, Mariana Mendes |
| 1.0.4 | 22/08/2016 | Visão Geral de Casos de Uso | Isaque Alves, João Henrique |
| 1.0.5 | 22/08/2016 | Visão Lógica | Mariana Mendes |
| 1.0.6 | 23/08/2016 | Intervalos de Confiança | Isaque Alves, João Henrique |
| 1.0.7 | 23/08/2016 | Alteração Visão Logica e Casos de Uso | Bernardo Henrique, Diego França, Isaque Alves, João Henrique, Mariana Mendes |
| 1.1.0 | 24/08/2016 | Adaptação dos Documentos para a Wiki | João Henrique |




## Sumário
___


##### [1. Introdução](#1-introdução-1)
>###### [1.1 Finalidade](#11-finalidade-1)
>###### [1.2 Escopo](#12-escopo-1)
>###### [1.3 Visão Geral](#13-visão-geral-1)

##### [2. Representação Arquitetural](#2-representação-arquitetural-1)


##### [3. Metas e Restrições da Arquitetura](#3-metas-e-restrições-da-arquitetura-1)


##### [4. Visão Geral de Casos de Uso](#4-visão-geral-de-casos-de-uso-1)
>###### [4.1 Atores](#41-atores-1)
>###### [4.2 Especificação de Caso de Uso](#42-especificação-de-caso-de-uso-1)


##### [5. Visão Lógica](#5-visão-lógica-1)
>###### [5.1 Visão Geral](#51-visão-geral-1)
>###### [5.2 Pacote de Design Significativos do Ponto de Vista da Arquitetura](#52-pacote-de-design-significativos-do-ponto-de-vista-da-arquitetura-1)
>>###### [5.2.1 Data Base(Banco de Dados)](#521-data-basebanco-de-dados-1)
>>###### [5.2.2 Views](#522-views-1)
>>###### [5.2.3 Models](#523-models-1)
>>###### [5.2.4 Controlers](#524-controlers-1)


##### [6. Referências](#6-referências-1)

___


## 1. Introdução


>### 1.1 Finalidade

>Este documento tem como objetivo apresentar uma visão geral da arquitetura do software que está sendo desenvolvido nesse projeto. A finalidade é pegar e comunicar as decisões arquiteturais tomadas em relação ao software, tais como características da organização do sistema, da portabilidade, da confiabilidade e o desenho relacionado, ajudando assim a guiar os desenvolvedores a construir essa aplicação.


>### 1.2 Escopo

>O escopo tem o objetivo de descrever e apresentar tudo aquilo que está sendo abordado nesse documento, como apresentar as representações da arquitetura, visão do casos de uso, visão do sistema em todo (lógico) e os demais tópicos relacionados a aplicação Jardim Botânico Web.


>### 1.3 Visão Geral

>Este documento apresenta as diferentes visões do documento. Elas são introdução, representação da arquitetura, metas e restrições, casos de uso, visão de arquitetura (lógica) e referências.

## 2. Representação Arquitetural

A aplicação será codificada em camadas, ou seja, utilizará o modelo MVC (Model-View-Controller). Desta forma, alterações feitas no layout não afetam a manipulação de dados, e estes poderão ser reorganizados sem alterar naquele.


>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img923/1828/MWvDax.png)

>* Model: É responsável pelo armazenamento dos dados, assim como a  validação e manipulação deles.
>* View: A camada de interação com o usuário e também de exibição de dados.
>* Controller: É responsável por receber todas as requisições do usuário. Seus métodos, chamados actions, são responsáveis pela página, controlando qual model usar e qual view será mostrado ao usuário.


## 3. Metas e Restrições da Arquitetura

>A aplicação web desenvolvida possui as seguintes restrições acerca da arquitetura:
>* Linguagem e Framework: a linguagem utilizada é o Ruby (versão 2.3.0) e o framework o Rails (versão 5.0.0.1).
>* Persistência de dados: o banco de dados utilizado é o MySQL (versão 14.14 Distribuição 5.5.50), que é relacional. Nele serão mantidos tanto os dados dos usuários como os dados utilizados por eles.
>* Rede: a aplicação só pode ser utilizada se houver acesso a internet.
>* Disponibilidade: deve-se evitar ao máximo que o sistema esteja fora do ar e que, quando quedas ocorrerem, durem o menor tempo possível.  Assim, a manutenção do sistema deve ser feita em horários que costumem ter menor fluxo de usuários.
>* Comunicação com o usuário: para a comunicação com o usuário a interface utilizada é simples e de fácil acesso ao usuário. Esta interface deve se comportar adequadamente em independente da forma de acesso: navegador, celulares ou tablet.
>* Organização: com o uso de um sistema de agendamento, os funcionários do Jardim Botânico podem administrar melhor visitas e eventos.



## 4. Visão Geral de Casos de Uso

>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img924/5192/FTbe9V.png)

>### 4.1 Atores

>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img923/7123/0snx5F.png)

>* **Usuário do Jardim Botânico Web:** Representa um usuário visitante que possui um cadastro no site onde ele passa a ter acesso ao agendamento de visitas, enviar fotos e ver e editar seu perfil, alem de poder visitar as demais áreas do site como: mapa interativo, espaços JBB e informações e estudos à respeito da hidrografia e educação ambiental.
>* **Usuário Cadastrado na Aplicação:** Representa um usuário visitante que não realizou nenhum tipo de cadastro com o site e tem acesso à página de cadastro, mapa interativo, espaços JBB e informações e estudos à respeito da hidrografia e educação ambiental.
>* **Funcionário do Jardim Botânico Web :** Representa um usuário que tem acesso usuários que agendaram visitas, cancelar as visitas ou confirmar com o visitante.


>### 4.2 Especificação de Caso de Uso

>* **Manter Usuário:** Permite ao usuário criar, visualizar, alterar e remover um cadastro feito.  
* **Solicitar Visita:** Permite ao usuário solicitar o agendamento de uma visita ao Jardim Botânico.  
* **Cancelar Visita:** Permite ao usuário cancelar uma visita previamente agendada ao Jardim Botânico.  
* **Solicitar Evento:** Permite ao usuário solicitar o agendamento de um evento ao Jardim Botânico.  
* **Cancelar Evento:** Permite ao usuário cancelar um evento previamente agendado no Jardim Botânico.  
* **Confirmar Agendamento de Visita:** Permite ao funcionário confirmar pedidos de agendamento de visitas feitos por usuários cadastrados.  
* **Confirmar Agendamento de Evento:** Permite ao funcionário confirmar pedidos de agendamento de eventos feitos por usuários cadastrados.  
* **Recusar Agendamento de Visita:** Permite ao funcionário recusar pedidos de agendamento de visitas feitos por usuários cadastrados.  
* **Recusar Agendamento de Evento:** Permite ao funcionário recusar pedidos de agendamento de eventos feitos por usuários cadastrados.  
* **Cancelar Agendamento de Visita:** Permite ao funcionário cancelar pedidos de agendamento de visitas feitos por usuários cadastrados, depois que já foram confirmados.
* **Cancelar agendamento de evento:** Permite ao funcionário cancelar pedidos de agendamento de eventos feitos por usuários cadastrados, depois que já foram confirmados.
* **Visualizar agendamentos:** Permite ao funcionário visualizar agendamentos de visitas ou eventos já confirmados ou solicitados.


## 5. Visão Lógica

>### 5.1 Visão Geral

>Neste projeto, tanto o back-end quanto o front-end farão uso do framework Rails. Sua organização de pastas segue a seguinte organização:

>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img922/352/azXqoV.png)


>### 5.2 Pacote de Design Significativos do Ponto de Vista da Arquitetura


>>### 5.2.1 Data Base(Banco de Dados)

>>No projeto, utilizaremos o banco de dados MySql. O qual englobará dados dos usuários e informações sobre o local. Tais como: trilhas, hidrografia, vegetação, espaços especiais do parque e agendamento de visitas.

>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img924/6883/u7Znuf.png)


>>### 5.2.2 Views

>>A View é composta por 5 pastas, sendo cada uma delas responsável por uma área da interação com os usuários, alem de ser implementadas usando o framework Rails e JavaScript.

>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img924/9302/CZpGJr.png)


>>### 5.2.3 Models

>>Na Model se encontra todos os dados que foram abstraídos do mundo real e responsável por sua manipulação (inserção, edição e remoção), além de também ser encarregado das validações.
>>As ligações abaixo representam que uma classe utilizará de algum atributo outra, como o evento que nele terá o código do Id do usuário e os espaços do Jardim Botânico que irão utilizar.

>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img921/1434/OZJymN.jpg)


>>### 5.2.4 Controlers

>>A controller define os metodos que representam as funcionalidades da aplicação. Na arquitetura definida pelo ruby cada controller tem uma view correspondente. Cada controller manipula os dados antes dos mesmos serem enviados para a view ou para o banco de dados.


>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img924/998/MfnRVr.png)




## 6. Refêrencias

IBM Knowledge Center: Definindo a arquitetura de um projeto de software. Disponível em: <https://www.ibm.com/developerworks/community/blogs/fd26864d-cb41-49cf-b719-d89c6b072893/entry/net_definindo_a_arquitetura_de_um_projeto_de_software1?lang=en> Acessado em: 22/08/2016 às 18:00

Fuentes, Vinícius B..Ruby on Rails: Colocando sua aplicação nos trilhos.1ª ed. São Paulo, Villa Mariana: Casa do codigo, 2012.




