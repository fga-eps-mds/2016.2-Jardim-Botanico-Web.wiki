# Documento de Arquitetura

 **Versão** | **Data** | **Descrição da Atualização** | **Responsável** |
|------------|------------------------|------------|------------------------|
| 1.0.0 | 20/08/2016 | Criação do Documento e Sumário | Isaque Alves, Mariana Mendes |
| 1.0.1 | 22/08/2016| Introdução e Representação da Arquitetura | Mariana Mendes |
| 1.0.2 | 22/08/2016 | Alteração na Introdução | Diego França |
| 1.0.3 | 22/08/2016 | Metas e Restrições da Arquitetura | Bernardo Henrique, Isaque Alves, João Henrique, Mariana Mendes |
| 1.0.4 | 22/08/2016 | Visão Geral de Casos de Uso | Isaque Alves, João Henrique |
| 1.0.5 | 22/08/2016 | Visão Lógica | Mariana Mendes |
| 1.0.6 | 23/08/2016 | Intervalos de Confiança | Isaque Alves, João Henrique |
| 1.0.7 | 23/08/2016 | Alteração Visão Lógica e Casos de Uso | Bernardo Henrique, Diego França, Isaque Alves, João Henrique, Mariana Mendes |
| 1.1.0 | 24/08/2016 | Adaptação dos Documentos para a Wiki | João Henrique |
| 1.2.0 | 24/08/2016 | Atualização do Documento | Bernardo Henrique |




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

>O presente documento tem como objetivo apresentar uma visão geral da arquitetura do software a ser desenvolvido neste projeto. A finalidade é expôr as decisões arquiteturais tomadas em relação ao software, tais como características da organização do sistema, da portabilidade, da confiabilidade e o desenho relacionado, guiando os desenvolvedores na construção da aplicação.


>### 1.2 Escopo

>O escopo tem o objetivo de descrever e apresentar as representações da arquitetura, a visão dos casos de uso, a visão do sistema em todo (lógico) e os demais tópicos relacionados à aplicação Jardim Botânico Web.


>### 1.3 Visão Geral

>Este documento apresenta as diferentes visões do documento. São elas: introdução, representação da arquitetura, metas e restrições, casos de uso, visão de arquitetura (lógica) e referências.

## 2. Representação Arquitetural

A aplicação será codificada em camadas, ou seja, utilizará o modelo MVC (Model-View-Controller). Desta forma, alterações feitas no layout não afetam a manipulação de dados e estes poderão ser reorganizados sem alterar aquele.


>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img923/1828/MWvDax.png)

>* Model: É responsável pelo armazenamento dos dados, assim como sua validação e manipulação.
>* View: A camada de interação com o usuário e também de exibição de dados.
>* Controller: É responsável por receber todas as requisições do usuário. Seus métodos, chamados actions, são responsáveis pela página, controlando qual model usar e qual view será mostrado ao usuário.


## 3. Metas e Restrições da Arquitetura

>A aplicação web desenvolvida possui as seguintes restrições acerca da arquitetura:
>* Linguagem e Framework: a linguagem utilizada é o Ruby (versão 2.3.0) e o framework o Rails (versão 5.0.0.1).
>* Persistência de dados: o banco de dados utilizado é o MySQL (versão 14.14 Distribuição 5.5.50), que é relacional. Nele serão mantidos tanto os dados dos usuários como os dados utilizados por eles.
>* Rede: a aplicação só pode ser utilizada se houver acesso à internet.
>* Disponibilidade: deve-se evitar ao máximo que o sistema esteja fora do ar e garantir que, no caso de quedas, estas durem o menor tempo possível.  Assim, a manutenção do sistema deve ser feita em horários que costumam ter menor fluxo de usuários.
>* Comunicação com o usuário: A interface utilizada é simples e de fácil acesso ao usuário. A mesma deve se comportar adequadamente independente da forma de acesso: navegador, celulares ou tablet.
>* Organização: com o uso de um sistema de agendamento, os funcionários do Jardim Botânico podem administrar melhor visitas e eventos.



## 4. Visão Geral de Casos de Uso

>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img924/5192/FTbe9V.png)

>### 4.1 Atores

>![Imagem não carregada, por favor verifique sua conexão com a internet](https://imagizer.imageshack.us/v2/1063x601q90/922/rzKKoF.png)

>* **Usuário do Jardim Botânico Web:** Representa um usuário visitante que possui um cadastro no site que o permite ter acesso ao agendamento de visitas, enviar fotos, ver e editar seu perfil, além de poder visitar as demais áreas do site como: mapa interativo, espaços JBB e informações a respeito da hidrografia e educação ambiental.
>* **Usuário Cadastrado na Aplicação:** Representa um usuário visitante que não realizou nenhum tipo de cadastro no site e que tem acesso à página de cadastro, ao mapa interativo, espaços JBB e informações a respeito da hidrografia e educação ambiental.
>* **Funcionário do Jardim Botânico Web :** Representa um usuário que tem acesso aos usuários agendados e pode confirmar ou cancelar as visitas.


>### 4.2 Especificação de Caso de Uso

>| ID | Casos de uso |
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
	


## 5. Visão Lógica

>### 5.1 Visão Geral

>Neste projeto, tanto o back-end quanto o front-end farão uso do framework Rails. Sua organização de pastas segue a seguinte organização:

>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img922/352/azXqoV.png)


>### 5.2 Pacote de Design Significativo do Ponto de Vista da Arquitetura


>>### 5.2.1 Data Base (Banco de Dados)

>>No projeto, será utilizado o banco de dados MySql, o qual englobará dados dos usuários e informações sobre o local, tais como: trilhas, hidrografia, vegetação, espaços especiais do parque e agendamento de visitas.

>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img923/6389/ZfKRCs.png)


>>### 5.2.2 Views

>>A View é composta por 5 pastas, sendo cada uma delas responsável por uma área da interação com os usuários, além de serem implementadas usando o framework Rails e JavaScript.

>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img924/9302/CZpGJr.png)


>>### 5.2.3 Models

>>Na Model se encontram todos os dados que foram abstraídos do mundo real. Ela é responsável pela manipulação (inserção, edição e remoção), além de também ser encarregada pelas validações.
>>As ligações abaixo representam que uma classe utilizará de algum atributo outra, como o evento que nele terá o código do Id do usuário e os espaços do Jardim Botânico que irão utilizar. <br />
>>As ligações abaixo representam: <br />
+ Associação Simples: Entre “Hydrography” e “Trail” há uma relação de contribuição dos dados da primeira com a última. <br />
+ Associação de Agregação: Entre “Trail” e “Visitation”  há uma relação da parte em um todo, em que a primeira compõe a segunda. <br />
+ Associação de Composição: Entre “User” e “Visitation” há relação de dependência, onde a segunda não pode existir sem a primeira.	


>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img923/3588/Q0w9k6.png)


>>### 5.2.4 Controlers

>>A controller define os métodos que representam as funcionalidades da aplicação. Na arquitetura definida pelo ruby cada controller tem uma view correspondente. Cada controller manipula os dados antes dos mesmos serem enviados para a view ou para o banco de dados.


>>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img921/2598/12s39T.png)




## 6. Refêrencias

IBM Knowledge Center: Definindo a arquitetura de um projeto de software. Disponível em: <https://www.ibm.com/developerworks/community/blogs/fd26864d-cb41-49cf-b719-d89c6b072893/entry/net_definindo_a_arquitetura_de_um_projeto_de_software1?lang=en> Acessado em: 22/08/2016 às 18:00

Fuentes, Vinícius B..Ruby on Rails: Colocando sua aplicação nos trilhos.1ª ed. São Paulo, Villa Mariana: Casa do codigo, 2012.




