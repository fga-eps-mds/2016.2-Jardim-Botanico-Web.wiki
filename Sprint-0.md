# 1. Planejamento da Sprint

## 1.1 Backlog da Sprint
O time definiu que a Sprint 0 seria apenas para refatorar e refinar algumas funcionalidades pendentes da Release anterior.

![Backlog da Sprint](https://uploaddeimagens.com.br/images/000/752/694/full/Captura_de_tela_de_2016-10-22_15-43-26.png?1477158307)

## 1.2 Papeis

Como foi uma Sprint de Refinação e Análise dos documentos, não houve responsabilidades de P.O e Scrum Master totalmente definidas. As atividades desses papeis foram distribuída entre os Gerentes de Projetos.

## 1.3. Histórias Técnicas

### **TS01 - Notify change of Visit's status with email** - 5 pontos

**Eu** como usuário

**Desejo** receber informações por email

**Para** que eu possa saber a situação da visita

**Critérios de aceitação:**
* Informar por email o cancelamento da visita
* Informar por email a razão para o cancelamento
* Informar por email a aceitação da visita

### **TS02 - Changing visitation's form** - 2 pontos

**Eu** como usuário

**Desejo** de solicitar uma visita

**Para** que eu possa conhecer o Jardim Botânico de Brasília

**Critérios de aceitação:**

* Mostrar custo da visita

* Poder adicionar quantas pessoas acima e abaixo de 12 anos participarão

* Mostrar opção de pagamento

### **TS03 - Display event** - 2 pontos

**Eu** como usuário

**Desejo** de acessar meus eventos

**Para** que eu possa acompanhar minhas solicitações

**Critérios de aceitação:**

* Link na parte superior da tela para redirecionar a página

* Mostrar todas as informações do evento na tela de acompanhamento

* Poder realizar alterações a partir dessa tela

### **TS04 - Change Event's form** - 2 pontos

**Eu** como usuário

**Desejo** de criar evento

**Para** solicitar um evento

###**TS05 - Notify change of Event's status with email** - 5 pontos

**Eu** como usuário

**Desejo** receber informações por email

**Para** que eu possa saber a situação do evento

**Critérios de aceitação:**

* Informar por email o cancelamento do evento

* Informar por email a razão para o cancelamento

* Informar por email a aceitação da evento

# 2. Quadros

## 2.1 Quadro de Conhecimento
![Quadro de Conhecimento](https://uploaddeimagens.com.br/images/000/748/727/original/Quadro_de_Conhecimento.png?1476840308)
## 2.2 Quadro de Pareamento
![pareamento-0](https://uploaddeimagens.com.br/images/000/750/408/full/Pareamento-0.png?1476982807)
## 2.3 Retrospectiva

Aqui foi feita a retrospectiva de toda a Release 1, o "Gostei" e "Gostaria" de cada membro, para evitar que aconteça as ações que deram errado.

| Gostei | Gostaria |
|--------|----------|
| Aprendizado da linguagem | Pontualidade |
| Reuniões aos sábados | Resolução de conflitos no código |
| Cobrança foi coerente | Reuniões com horário definido |
| Interação entre GPP e MDS | Distribuição entre backend e frontend |
| Auxílio de GPP e coaches nas dificuldades | Não haver atrasos no cronograma |
| Grupo de GPP | Mais dados do JBB |
| Coaches | Que o notebook não tivesse quebrado |
| View bonita | De não perder aulas |
| View Welcome | De resolver o problema do phone a tempo |
| Relação de commits | Que houvesse melhor comunicação |
| Git pull --rebase | Que não fosse necessário refazer os formulários |
| Muitos commits | Ter mais dados dos formulários do JBB |
| Vagrant | De fazer menos diagramações |
| Boa documentação | Fazer diagramas corretos |
| Validações sem Gem | Não errar nos diagramas |
| Relação entre GPP-MDS e MDS-MDS | |
| Reação do cliente com o resultado | |
| Cliente se oferecer para participar do processo | |

# 3. Resultados
## 3.1 EVM
[![EVM.jpg](https://s4.postimg.org/5udxdo0ql/EVM.jpg)](https://postimg.org/image/t8lwplint/)

### 3.1.1 Gráficos
#### Valor Agregado
[![Valor_Agregado.jpg](https://s3.postimg.org/qjf7dvm6b/Valor_Agregado.jpg)](https://postimg.org/image/jsyq4fz0f/)

#### Performance CPI/SPI
[![CPIxPerformance.jpg](https://s11.postimg.org/vamk27l1v/CPIx_Performance.jpg)](https://postimg.org/image/jy9ykfccv/)
#### Variação CV/SV
[![CVxSV.jpg](https://s12.postimg.org/vetprpptp/CVx_SV.jpg)](https://postimg.org/image/m71hb0ird/)
#### Burndown
[![Burndown.jpg](https://s11.postimg.org/xyfvwx0qb/Burndown.jpg)](https://postimg.org/image/bmi33j1m7/)

### 3.2 Velocity
[![Velocity.jpg](https://s17.postimg.org/l83itysxb/Velocity.jpg)](https://postimg.org/image/hbq6xz7xn/)

## 3.3 Qualidade

A definição de cada métrica, bem como os indicadores utilizados encontram-se no [Plano de Gerenciamento de Qualidade](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/Plano-de-Gerenciamento-de-Qualidade)

### Cobertura (Rspec)

![](http://imageshack.com/a/img923/9843/SOGnVs.png)
Ao final da sprint 0, a cobertura de testes unitários ficou em 76.84%, abaixo dos 90% esperados, muito pelo fato dessa sprint ser uma sprint de refatoração e débitos técnicos, além do fato de algumas classes específicas para realizar os testes estarem sendo contados para o cálculo da nossa cobertura. As classes sessions_helper, trail_spec e event_spec merecem uma atenção especial, pois apresentam uma cobertura abaixo dos 60%. Em direção a solucionar esse problema, o time irá direcionar os seus esforços no intuito de aumentar a cobertura de teste, para alcançar a cobertura desejada. 

### Rails Bests Pratiques
![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Sprint0Selecao_001.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Selecao_016.png)

### Análise dos Resultados:

A partir da análise deste gráfico, percebe-se que existem 34 pontos que apresentam alguma divergência quanto as boas práticas de arquitetura. A equipe analisou esses pontos e concluiu que não há a necessidade de refatoração neste momento. Decidindo assim que a refatoração deverá ocorrer em um momento de maior criticidade.

Alguns dos problemas apontados se devem ao fato da existencia de helpers vazios, métodos que não estão sendo utilizados e parcelas de código em local indevido.

### Saikuro
#### Complexidade por Métodos
![](http://imageshack.com/a/img922/772/iwdLhJ.png)
![](http://imageshack.com/a/img921/310/pvhYQj.png)
![](http://imageshack.com/a/img921/626/8uULPP.png)
![](http://imageshack.com/a/img923/8246/3FXy6M.png)
#### Complexidade por Classes

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Selecao_017.png)

![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Selecao_018.png)

### Análise dos Resultados:

A partir da análise de complexidade por métodos vemos que o método que apresenta maior complexidade  User#valid_name apresenta uma complexidade mediana. Deste modo conclui-se que a complexidade dos métodos encontra-se dentro dos parâmetros de normalidade definidos nos indicadores. Por fim decidiu-se não ser necessário a refatoração sob este aspecto.

Indicadores utilizados:

>Aceitável: entre 12 ... 15

>Mediano: entre 08 ... 11

>Excelente abaixo de 08

### Stats
![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Sprint0Selecao_003.png)
![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Sprint0Selecao_004.png)

### Análise dos Resultados:

O gráfico apresentado apresenta o número total de linhas de código e o número total de linhas de código de teste. Dentre as pastas e arquivos onde se concentram o maior número de linhas de código destacam-se os Javascripts, Controllers e Models. Com relação aos testes vemos que grande parte do número de linhas de teste concentram-se nas Models, nesse contexto há a necessidade de aumentar os testes de Controllers. 
Analisou-se o número de linhas por métodos e o método que apresenta maior número de linhas conta com 7 linhas. Levando em conta estes resultados, concluí-se que não é necessário a refatoração. 

### Flay
![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Sprint0Selecao_005.png)
![](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Web/wiki/imgs/Selecao_019.png)

### Análise dos Resultados:

A partir da análise do gráfico e da tabela fornecida, nota-se que existem muitos pontos de duplicação de código e estes se concentram nos formulários de paginas html. Outra pequena porção de duplicação de código é encontrada nas Controllers events_controller e visitation_controller. A equipe irá concentrar seus esforços para reduzir esses pontos de duplicação de código e melhorar os resultados dessa métrica. Para isso, a equipe irá prover ações de refatoração de código nos arquivos citados.