## Histórias de Usuário

### US01 - Formulário de Evento - 1 Ponto

**Como** Usuário

**Desejo** preencher o formulário de evento

**Para** que eu possa solicitar um evento

**Critérios de aceitação:**

* Data no formato dia/mês/ano de inicio e fim;

* Horário no formato horas e minutos de inicio e fim;

* Quantidade de pessoas;

* Espaço JBB onde será o evento;

* Se for instituição: -- Nome -- CNPJ -- Endereço;

* Se tem fotografias -- Haverá uso comercial ?;

* Se será necessário serviços de água, energia e limpeza fornecidos pelo JBB

* Outras Informações

* Descrição do evento

### US02 - Email de confirmação da criação de conta - 2 Pontos

**Como** Usuário

**Desejo** receber um e-mail de confirmação quando minha conta for criada

**Para** que eu possa ser informado que minha conta foi criada com sucesso

**Critérios de aceitação:**

* Receber e-mail de confirmação da criação da conta;

### US03 - Notificação para alteração do status da visita - 2 Pontos

**Como** Usuário

**Desejo** receber um email quando o estado da minha visita for alterado

**Para** que eu possa acompanhar minhas requisições

**Critérios de aceitação:**

* Receber e-mail de cancelamento de solicitação;

* Receber e-mail de recusa de visita com a razão da recusa;

* Receber e-mail de aceitação da visita;

### US04 - Solicitar Visita - 1 Ponto

**Como** Usuário

**Desejo** solicitar uma visita

**Para** que eu possa conhecer o jardim botânico

**Critérios de aceitação:**

* Mostrar custo da visita;

* Poder adicionar quantas pessoas acima e abaixo de 12 anos participarão;

* Mostrar opção de pagamento;


### US05 - Acessar Eventos - 0 Pontos

**Como** Usuário

**Desejo** acessar os meus eventos

**Para** que eu possa acompanhar minhas solicitações

**Critérios de aceitação:**

* Link na parte superior da tela para redirecionar a página;

* Mostrar todas as informações do evento na tela de acompanhamento;

* Poder realizar alterações a partir dessa tela;

### US06 - Solicitar Evento - 2 Pontos

**Como** Usuário

**Desejo** preencher o formulário de evento

**Para** que eu possa solicitar um evento

**Critérios de aceitação:**

* Data no formato dia/mês/ano de inicio e fim;

* Horário no formato horas e minutos de inicio e fim;

* Quantidade de pessoas;

* Espaço JBB onde será o evento;

* Se for instituição:

* Nome;

* CNPJ;

* Endereço;

* Se tem fotografias;

* Haverá uso comercial ?;

* Se será necessário serviços de água, energia e limpeza fornecidos pelo JBB;

* Outras Informações;

* Descrição do evento;

### US07 - Acessar Eventos próprios - 0 Pontos

**Como** Usuário

**Desejo** acessar os meus eventos

**Para** que eu possa acompanhar minhas solicitações

**Critérios de aceitação:**

* Link na parte superior da tela para redirecionar a página;

* Mostrar todas as informações do evento na tela de acompanhamento;

* Poder realizar alterações a partir dessa tela;

### US08 - Notificação para alteração de status de evento - 2 Pontos

**Como** Usuário

**Desejo** receber um email quando o estado do meu evento for alterado

**Para** que eu possa acompanhar minhas requisições

**Critérios de aceitação:**

* Receber e-mail de cancelamento de solicitação

* Receber e-mail de recusa de visita com a razão da recusa

* Receber e-mail de aceitação da visita

### US09 - Acesso a relatório de visitas e eventos - 2 Pontos

**Como** Usuário

**Desejo** ter acesso a um relatório de visitas e eventos

**Para** que eu tenha conhecimento em um determinado período de tempo da quantidade de eventos e visitas

**Critérios de aceitação:**

* Poder definir o tempo da pesquisa;

* Filtrar por tipo de visita;

* Mostrar valor arrecadado;

* Salvar o relatório em pdf;

### US10 - Visualizar Agenda - 2 Pontos

**Como** Usuário

**Desejo** visualizar uma agenda com todos os eventos do Jardim botânico

**Para** que eu possa me organizar melhor ao solicitar um evento ou visita

**Critérios de aceitação:**

* Deve conter todas as visitas agendadas com nomes, datas e horários;

* Deve conter opção de visualizar as visitas por dia, semana, mês e ano;

### US11 - Acesso ao mapa das trilhas - 5 Pontos

**Como** Usuário

**Desejo** ter acesso ao mapa das trilhas

**Para** eu possa conhecer suas características

**Critérios de aceitação:**

* Mostrar todas as trilhas separadas por cores;

* Mostrar rota completa das trilhas;

* Mostrar extensão da trilha;

* Abrir um saiba mais sobre a trilha;

### US12 - Mapas dos espaços do JBB - 5 Pontos

**Como** Usuário

**Desejo** ter acesso ao mapa os espaços JBB 

**Para** que eu possa conhecer suas características

**Critérios de aceitação:**

* Mostrar todos os espaços;

* Mostrar informações de todos os espaços;

* Deve ser interativo podendo aparecer acima do mapa base;

### US13 - Mapa hidrográfico - 5 Pontos

**Como** Usuário

**Desejo** ter acesso ao mapa hidrográfico

**Para** eu possa conhecer suas características

**Critérios de aceitação:**

* Mostrar todos os rios;

* Mostrar rota completa dos rios;

* Mostrar qualidade para banho;


### US14 - Mapa de vegetação 3 Pontos

**Como** Usuário

**Eu desejo** ter acesso ao mapa de vegetações do JBB

**Para que** eu possa conhecer suas características

**Critérios de aceitação:**

* Mostrar todas as vegetações separadas por cores;

* Mostrar extensão das vegetações;

* Abrir um saiba mais sobre a trilha;



## Histórias Técnicas

### **TS01 - Notify change of Visit's status with email**

**Eu** como usuário

**Desejo** receber informações por email

**Para** que eu possa saber a situação da visita

**Critérios de aceitação:**
* Informar por email o cancelamento da visita
* Informar por email a razão para o cancelamento
* Informar por email a aceitação da visita

### **TS02 - Changing visitation's form**

**Eu** como usuário

**Desejo** de solicitar uma visita

**Para** que eu possa conhecer o Jardim Botânico de Brasília

**Critérios de aceitação:**

* Mostrar custo da visita

* Poder adicionar quantas pessoas acima e abaixo de 12 anos participarão

* Mostrar opção de pagamento

### **TS03 - Display event**

**Eu** como usuário

**Desejo** de acessar meus eventos

**Para** que eu possa acomanhar minhas solicitações

**Critérios de aceitação:**

* Link na parte superior da tela para redirecionar a página

* Mostrar todas as informações do evento na tela de acompanhamento

* Poder realizar alterações a partir dessa tela

### **TS04 - Change Event's form**

[escrever história]

###**TS05 - Notify change of Event's status with email**

**Eu** como usuário

**Desejo** receber informações por email

**Para** que eu possa saber a situação do evento

**Critérios de aceitação:**

* Informar por email o cancelamento do evento

* Informar por email a razão para o cancelamento

* Informar por email a aceitação da evento

### TS06 - Refatoração de Código - 2 Pontos

**Como** Desenvolvedor

**Desejo** refatorar os códigos das sprints anteriores

**Para** que eu possa melhorar a estrutura interna do código

### TS07 - Internacionalização - 2 Pontos 

**Como** Desenvolvedor

**Eu desejo** aplicar a internacionalização na aplicação

**Para que** que eu possa utilizar o idioma de meu interesse

**Critérios de aceitação:**

* Instalar suporte I18n na aplicação;

* Configurar a API conforme documentação Rails;

* O sistema deve conter as bandeiras das nacionalidades BR e EN no topo da aplicação;

* Para cada seleção escolhida, o sistema deve identificar e aplicar as configurações da linguagem escolhida nas strings da aplicação;

### TS08 - Deploy

**Como** Desenvolvedor

**Eu desejo** fazer o deploy da aplicação

**Para que** que eu possa acessar a aplicação pela internet

**Critérios de aceitação:**

* Implantar aplicação em servidor externo;

* Utilizar ferramenta para deploy (Heroku, Docker, ou outro);

* O sistema deve estar disponível em um link para acesso na Internet;