# Métricas Terceira Iteração


### Complexidade Ciclomática - ACCM

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/UsersController.png)
![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/EventController_WelcomeController.png)
![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/TrailController_Jbb_spaceController.png)
![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/EmployeesController.png)
![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/AplicationController.png)

##### Ferramenta = Metric_Fu
##### Recurso = Saikuro 
Com base nos seguintes indicadores:
>* Aceitável: entre 12 ... 15

>* Mediano: entre 08 ... 11

>* Excelente abaixo de 08

Nota-se que a complexidade ciclomática está dentro da normalidade, apenas o arquivo users_Controller.rb encontra-se com a complexidade 08, porém com base nos indicadores definidos no Plano de Gerenciamento de qualidade, a partir de 08 a complexidade encontra-se no estado mediano. Nesse caso, a equipe de desenvolvimento deve atentar-se para que a complexidade ciclomática mantenha-se nesse patamar.

### Duplicação de Código - Flay

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Flay.png)

##### Ferramenta = Metric_Fu
##### Recurso = Flay 
Em razão do projeto estar no início, ao final da terceira iteração o Metric_Fu Flay não encontrou código duplicado, ou seja, neste aspecto o projeto está excelente. 

### Número de métodos por classe - Stats

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Stats.png)

##### Ferramenta = Metric_Fu
##### Recurso = Stats 
Através da visualização da tabela nota-se que dentre todos os dados disponíveis, uma chamou a atenção da equipe de Gerenciamento do Projeto, temos uma model com 226 linhas, essa model deve ser avaliada e monitorada, a decisão de refatoração dessa model deverá ser tomada após análise prévia perante as outras models do projeto. Se for verificado que esta model possui muito mais linhas do que as demais, ele deverá ser refatorada. 

### Boas Práticas de projeto - Rails Best Pratices

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/RBP1.png)
![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/RBP2.png)
##### Ferramenta = Metric_Fu
##### Recurso = Rails Best Pratices 
Essa ferramenta analisa o código e verifica se as boas práticas de programação na linguagem Ruby com Framework Rails estão sendo utilizados.
Com base na tabela obtida nota-se que existem pequenas alterações que devem ser feitas em alguns arquivos do projeto, para que o projeto esteja em total harmonia com as boas práticas de programação. Nesse contexto a equipe de Desenvolvimento do projeto irá concentrar seus esforços para adequar o código às boas práticas.




# Métricas Quarta Iteração

### Complexidade Ciclomática - ACCM

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/user.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/events_controller.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/visitations_controller.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/users-controller.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/visitation.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/session_helper.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/session_helper.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/event_aplication_controller.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/sessions_controller_phone.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/welcome-trails-controllers.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Jbb_space_Controller.png)

##### Ferramenta = Metric_Fu
##### Recurso = Saikuro 
De acordo com os indicadores de complexidade ciclomática as classes com complexidade acima de 15 devem ser refatoradas. Neste contexto as seguintes classes serão refatoradas:
* user.rb
* events_controller.rb
* visitations_controller.rb

A equipe se dedicará a refatorar essas classes afim de se atingir complexidade ciclomática abaixo de 15.

### Duplicação de Código - Flay

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/4flay1.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/4flay2.png)

##### Ferramenta = Metric_Fu
##### Recurso = Flay 

De acordo co a tabela fornecida, identificou-se vários pontos de duplicação de código, principalmente nas páginas .html.erb. Neste caso a equipe irá analisar e buscar soluções para diminuir a duplicação de código.

### Número de métodos por classe - Stats

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/stats.png)

##### Ferramenta = Metric_Fu
##### Recurso = Stats 
Através da visualização da tabela nota-se que dentre todos os dados disponíveis, uma chamou a atenção da equipe de Gerenciamento do Projeto, temos uma controller com 271 linhas, essa model deve ser avaliada e monitorada, a decisão de refatoração dessa controller deverá ser tomada após análise prévia perante as outras controller do projeto. Se for verificado que esta model possui muito mais linhas do que as demais, ele deverá ser refatorada. 

### Cobertura de Testes 
![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Coverage.png)
##### Ferramenta = Rspec e SimpleCov

Com base nos indicadores definidos no Plano de Gerenciamento de Qualidade, a cobertura de testes satisfatória é de 90%, com base na análise fornecida pela ferramenta, nota-se que a cobertura está abaixo de 90%, neste contexto as Equipes de Gerenciamento do Projeto e Desenvolvimento do Projeto devem trabalhar juntas para melhorar o índice de cobertura de testes.
