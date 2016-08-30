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

>O escopo tem o objetivo de descrever e delimitar o que será abordado nesse projeto. Será utilizada uma arquitetura MVC, que possui o objetivo  de que camadas diferentes do software sejam acessadas e modificadas independente das outras. Estas camadas são a Model (possui a parte da persistência de dados), a View (apresenta dados para o usuário utilizando uma interface dinâmica) e a Controller (responsável pelo controle e comunicação entre as duas outras interfaces).


>### 1.3 Visão Geral

>Este documento apresenta as diferentes visões do documento. Uma breve introdução ao problema, explicação sobre de arquitetura que será usado no projeto, os seus casos de uso e definições da  estrutura do projeto (desde a parte do banco de dados até a a parte visual).

## 2. Representação Arquitetural

>A aplicação será codificada em camadas, ou seja, utilizará o modelo MVC (Model-View-Controller). Desta forma, alterações feitas na interface não afetam a manipulação de dados, e estes poderão ser reorganizados sem alterar a interface.

>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img923/1828/MWvDax.png)

>* Model: É responsável pelo armazenamento dos dados, assim como a  validação e manipulação deles.
>* View: A camada de interação com o usuário e também de exibição de dados.
>* Controller: É responsável por receber todas as requisições do usuário. Seus métodos, chamados actions, são responsáveis pela página, controlando qual model usar e qual view será mostrado ao usuário.


## 3. Metas e Restrições da Arquitetura

>A aplicação web desenvolvida possui as seguintes restrições acerca da arquitetura:
>* Linguagem e Framework: a linguagem utilizada é o Ruby (versão 2.3.1) e o framework o Rails (versão 5.0.0.1).
>* Persistência de dados: o banco de dados utilizado é o MySQL (versão 14.14 Distribuição 5.5.50), que é relacional. Nele serão mantidos tanto os dados dos usuários como os dados utilizados por eles.
>* Rede: a aplicação só pode ser utilizada se houver acesso a internet.
>* Disponibilidade: deve-se evitar ao máximo que o sistema esteja fora do ar e que, quando quedas ocorrerem, durem o menor tempo possível.  Assim, a manutenção do sistema deve ser feita em horários que costumem ter menor fluxo de usuários.
>* Comunicação com o usuário: para a comunicação com o usuário a interface utilizada é simples e de fácil acesso ao usuário. Esta interface deve se comportar adequadamente em independente da forma de acesso: navegador, celulares ou tablet.
>* Organização: com o uso de um sistema de agendamento, os funcionários do Jardim Botânico podem administrar melhor visitas e eventos.



## 4. Visão Geral de Casos de Uso

>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img923/4949/20bHX5.png)

>### 4.1 Atores

>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img923/7123/0snx5F.png)

>* Representa um usuário visitante que não realizou nenhum tipo de cadastro com o site e tem acesso à página de cadastro, mapa interativo, espaços JBB e informações e estudos à respeito da hidrografia e educação ambiental.
>* Usuário: Representa um usuário visitante que possui um cadastro na aplicação, o que permite a ele ter acesso ao agendamento de visitas e eventos, alem de poder visitar as demais áreas do site que o Usuário pode.
>* Usuário Funcionário: Representa um usuário que tem acesso aos agendamentos de visitas e eventos, podendo recusar ou confirmar pedidos de agendamento.



>### 4.2 Especificação de Caso de Uso

>Os casos de uso relevantes para o projeto são:

>* Acessar a área de educação ambiental:  Permite ao usuário acessar a área da aplicação com informações educacionais sobre o meio ambiente
>* Ver o mapa das trilhas: Permite ao usuário ver e interagir com os mapas das trilhas do Jardim Botânico
>* Ver o mapa do mosaico: Permite ao usuário ver e interagir com o mapa que mostra o mosaico fitofisionômico existente no Jardim Botânico
>* Ver mapa da hidrografia: Permite ao usuário ver e interagir com o mapa que mostra a hidrografia existente no Jardim Botânico
>* Ver mapa da vegetação: Permite ao usuário ver e interagir com o mapa que mostra a vegetação existente no Jardim Botânico
>* Ver mapa dos espaços do Jardim Botânico: Permite ao usuário ver e interagir com o mapa que mostra a localização dos diversos espaços existentes no Jardim Botânico abertos à visitação do público
>* Cadastrar usuário: Permite que o usuário se cadastre na aplicação web para que agendar visitas ou eventos no Jardim Botânico
>* Logar: Permite ao usuário, utilizando seu login e senha cadastrados, logar no aplicativo. O login é necessário para que usuários cadastrados e funcionários acessem os recursos relacionados à agendamento de visitas e eventos.
>* Ver perfil cadastrado: Permite ao usuário ver as informações que ele cadastrou na aplicação


## 5. Visão Lógica

>### 5.1 Visão Geral

>Neste projeto, tanto o back-end quanto o front-end farão uso do framework Rails. Sua organização de pastas segue a seguinte organização:

>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img922/352/azXqoV.png)


>### 5.2 Pacote de Design Significativos do Ponto de Vista da Arquitetura


>>### 5.2.1 Data Base(Banco de Dados)

>>No projeto, utilizaremos o banco de dados MySql. O qual englobará dados dos usuários e informações sobre o local. Tais como: trilhas, hidrografia, vegetação, espaços especiais do parque e agendamento de visitas.

>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img924/5381/w0uxiT.png)


>>### 5.2.2 Views

>>A View é composta por 5 pastas, sendo cada uma delas responsável por uma área da interação com os usuários, alem de ser implementadas usando o framework Rails e JavaScript.

>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img924/9302/CZpGJr.png)


>>### 5.2.3 Models

>>Na Model se encontra todos os dados que foram abstraídos do mundo real e responsável por sua manipulação (inserção, edição e remoção), além de também ser encarregado das validações.
O diagrama da Model, por ser uma representação dos dados abstraídos, é mesmo do banco de dados encontrado no tópico 5.2.1 deste documento.

>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img922/4681/NtrYe8.png)


>>### 5.2.4 Controlers

>>A controller define os metodos que representam as funcionalidades da aplicação. Na arquitetura definida pelo ruby cada controller tem uma view correspondente. Cada controller manipula os dados antes dos mesmos serem enviados para a view ou para o banco de dados.


>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img924/998/MfnRVr.png)




## 6. Refêrencias

IBM Knowledge Center: Definindo a arquitetura de um projeto de software. Disponível em: <https://www.ibm.com/developerworks/community/blogs/fd26864d-cb41-49cf-b719-d89c6b072893/entry/net_definindo_a_arquitetura_de_um_projeto_de_software1?lang=en> Acessado em: 22/08/2016 às 18:00
