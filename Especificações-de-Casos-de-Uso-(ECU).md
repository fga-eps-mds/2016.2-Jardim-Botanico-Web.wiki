# Especificações de Casos de Uso (ECU)

___
| **Versão** | **Data** | **Descrição da Atualização** | **Responsável** |
|------------|------------------------|------------|------------------------|
| 1.0.0 | 27/08/2016 | Criação do Documento | Isaque Alves |
| 1.0.1 | 27/08/2016 | Manter Usuário, Agendar visita | Bernardo Henrique, Diego França |
| 1.0.2 | 27/08/2016 | Solicitar Visita, Cancelar Solicitação de Visita, Solicitar Evento, Cancelar Solicitação de Evento | Diego França |
| 1.1.0 | 29/08/2016 | Manter Usuário, Solicitar Visita, Cancelar Solicitação de Visita, Confirmar Visita, Recusar Visita, Cancelar Visita, Solicitar Evento, Cancelar Solicitação de Evento, Confirmar Evento, Recusar Evento, Cancelar Evento e Visualizar Agendamentos | Bernardo Henrique, Diego França |
___
## Sumário


####   [1. C1UC1 - Solicitar visita](#1-c1uc1---solicitar-visita-1)
####   [2. C1UC2 - Cancelar solicitação de visita](#2-c1uc2---cancelar-solicitação-de-visita-1)
####   [3. C1UC3 - Confirmar agendamento de visita](#3-c1uc3---confirmar-agendamento-de-visita-1)
####   [4. C1UC4 - Recusar agendamento de visita](#4-c1uc4---recusar-agendamento-de-visita-1)
####   [5. C1UC5 - Cancelar agendamento de visita](#5-c1uc5---cancelar-agendamento-de-visita-1)
####   [6. C2UC6 - Solicitar evento](#6-c1uc6---solicitar-evento-1)
####   [7. C2UC7 - Cancelar solicitação de evento](#7-c1uc7---cancelar-solicitação-de-evento-1)
####   [8. C2UC8 - Confirmar agendamento de evento](#8-c1uc8---confirmar-agendamento-de-evento-1)
####   [9. C2UC9 - Recusar agendamento de evento](#9-c1uc9---recusar-agendamento-de-evento-1)
####   [10. C2UC10 - Cancelar agendamento de evento](#10-c1uc10---cancelar-agendamento-de-evento-1)
####   [11. C1C2UC11 - Visualizar agendamentos](#11-c1c2uc11---visualizar-agendamentos-1)
####   [12. C3UC12 - Manter Usuário](#12-c3uc12---manter-usuário-1)


## 1. C1UC1 - Solicitar Visita
* **Descrição:**
Permite ao usuário solicitar o agendamento de uma visita ao Jardim Botânico.

* **Atores:**
Usuário Cadastrado

* **Precondições:**
Estar logado na aplicação web.

* **Fluxo Básico(FB)**
	O caso de uso se inicia quando o usuário seleciona a funcionalidade Agendar uma Visita:
>* **1** - O sistema apresenta os campos de entrada para as informações sobre a visita requisitada.
>* **2** - O usuário preenche os campos [FA01].
>* **3** - O usuário seleciona a opção de enviar o pedido de agendamento [FE01 e FE02].
>* **4** - O caso de uso é encerrado.


* **Fluxo Alternativo**
>* **FA01** - O usuário cancela o procedimento:
>> - O usuário seleciona a opção de cancelar o procedimento
>> - O sistema retorna para a área de agendamentos da aplicação web.
>> - O caso de uso é encerrado.

* **Fluxo de Exceção**
>* **FE01** - O usuário não insere todos os dados obrigatórios.
>> - O sistema apresenta uma mensagem ao usuário [ME02].
>> - O sistema destacará os campos que não foram preenchidos.
>> - O caso de uso retorna ao passo 2 do FB.
>* **FE02** - O usuário seleciona um dia e horário onde não é possível realizar uma visita.
>> - O sistema apresenta uma mensagem ao usuário [ME03].
>> - O caso de uso retorna ao ao passo 4.2 do FB.

* **Pós Condições**
O sistema apresenta uma mensagem ao usuário confirmando que o pedido de agendamento foi efetuado com sucesso e que a resposta virá no e-mail cadastrado [ME01].

* **Mensagem**
>* **1 - ME01**: “O pedido de agendamento foi efetuado com sucesso! A resposta ao seu pedido será enviada ao e-mail cadastrado no seu perfil.”.
>* **2 - ME02**: “Preencha todos os campos marcados como obrigatórios.”.
>* **3 - ME03**: “O dia e horário escolhidos não estão disponíveis para uma visita. Por favor, selecione outro dia e horário.”.

* **Regras de Negócio**
Não se aplica.



## 2. C1UC2 - Cancelar Solicitação de Visita
* **Descrição:** 
Permite ao usuário cancelar uma visita previamente agendada ao Jardim Botânico.
* **Atores:**
Usuário Cadastrado
* **Precondições:**
Usuário estar logado na aplicação web.

* **Fluxo Básico(FB)**
	O caso de uso se inicia quando o usuário seleciona a funcionalidade Cancelar Solicitação de Visita:
>* **1** -  O sistema apresenta todas as visitas solicitadas pelo usuário para datas futuras [FE01].
>* **2** - O usuário seleciona a solicitação de visita que deseja cancelar [FA01].
>* **3** - O sistema apresenta uma mensagem perguntando se o usuário realmente deseja cancelar a solicitação de visita [ME01].
>* **4** - O usuário confirma o cancelamento [FA01].
>* **5** - O caso de uso é encerrado.

* **Fluxo Alternativo**
>* **FA01** - O usuário cancela o procedimento:
>> - O usuário seleciona a opção de cancelar o procedimento.
>> - O sistema retorna para a área de agendamentos da aplicação web.
>> - O caso de uso é encerrado.

* **Fluxo de Exceção**
>* **FA01** - O usuário não possui solicitações de visitas para datas futuras:
>> - O sistema apresenta uma mensagem informando que o usuário não possui visitas agendadas para datas futuras [ME03].
>> -  O usuário confirma a leitura da mensagem.
>> -  O sistema retorna para a área de agendamentos da aplicação web.

* **Pós Condições**
O sistema apresenta uma mensagem confirmando que o cancelamento foi realizado com sucesso [ME02].

* **Mensagem**
>* **ME01** - “Você realmente deseja cancelar esta solicitação de visita?” 
>* **ME02** - “O cancelamento da solicitação de visita foi efetuado com sucesso!”
>* **ME03** - “Você não possui solicitações de visitas, em datas futuras, no nosso sistema.”

* **Regras de Negócio**
Não se aplica.


## 3. C1UC3 - Confirmar agendamento de visita
* **Descrição**
Permite ao funcionário confirmar pedidos de agendamento de visitas feitos por usuários cadastrados.

* **Atores**
Funcionário

* **Precondições**
Estar logado na aplicação web.

* **Fluxo Básico(FB)**
	O caso de uso se inicia quando o funcionário seleciona a funcionalidade Analisar Pedido de Agendamento de Visita.
>* **1** -  O sistema apresenta as informações sobre o pedido de agendamento.
>* **2** -  O funcionário seleciona a opção de confirmar o pedido de agendamento [FA01].
>* **3** -  O caso de uso é encerrado.

* **Fluxo Alternativo**
>* **FA01** - O funcionário cancela o procedimento:
>> - O funcionário seleciona a opção de cancelar o procedimento
>> - O sistema retorna para a área de administração de agendamentos da aplicação web.
>> - O caso de uso encerrado é encerrado.

* **Fluxo de Exceção**
Não se aplica.

* **Pós Condições**
O sistema exibe uma mensagem afirmando que o evento foi confirmado com sucesso [ME01].

* **Mensagem**
>* **ME01** - “Agendamento confirmado com sucesso!”

* **Regras de Negócio**
	Não se aplica.


## 4. C1UC4 - Recusar agendamento de visita
* **Descrição**
Permite ao funcionário recusar pedidos de agendamento de visitas feitos por usuários cadastrados.

* **Atores**
Funcionário

* **Precondições**
Estar logado na aplicação web


* **Fluxo Básico(FB)**
	O caso de uso se inicia quando o funcionário seleciona a funcionalidade Analisar Pedido de Agendamento de Visita.
>* **1** -  O sistema apresenta as informações sobre o pedido de agendamento.
>* **2** -  O funcionário seleciona a opção de recusar o pedido de agendamento [FA01].
>* **3** -  O sistema apresenta uma mensagem perguntando se o funcionário realmente deseja recusar o pedido de agendamento [FA01].
>* **4** -  O funcionário confirma a recusa do agendamento.
>* **5** -  O caso de uso é encerrado.


* **Fluxo Alternativo**
>* **FA01** - O funcionário cancela o procedimento:
>> - O funcionário seleciona a opção de cancelar o procedimento
>> - O sistema retorna para a área de administração de agendamentos da aplicação web.
>> - O caso de uso encerrado é encerrado.

* **Fluxo de Exceção**
Não se aplica.

* **Pós Condições**
O sistema exibe uma mensagem afirmando que o evento foi recusado com sucesso [ME01].

* **Mensagem**
>* **ME01** - “Agendamento recusado com sucesso!”

* **Regras de Negócio**
	Não se aplica.


## 5. C1UC5 - Cancelar Agendamento de Visita
* **Descrição**
Permite ao funcionário cancelar pedidos de agendamento de visitas já confirmados feitos por usuários cadastrados.

* **Atores**
Funcionário

* **Precondições**
Estar logado na aplicação web

* **Fluxo Básico(FB)**
	O caso de uso se inicia quando o funcionário seleciona a funcionalidade Cancelar Pedido de Agendamento de Visita.
>* **1** -  O sistema apresenta as informações sobre o pedido de agendamento.
>* **2** -  O funcionário seleciona a opção de cancelar o agendamento [FA01].
>* **3** -  O sistema apresenta uma mensagem perguntando se o agendamento realmente deve ser cancelado [ME01].
>* **4** -  O funcionário confirma o cancelamento do agendamento [FA01].
>* **5** -  O caso de uso é encerrado.


* **Fluxo Alternativo**
>* **FA01** - O funcionário cancela o procedimento:
>> - O funcionário seleciona a opção de cancelar o procedimento
>> - O sistema retorna para a área de administração de agendamentos da aplicação web.
>> - O caso de uso encerrado é encerrado.

* **Fluxo de Exceção**
Não se aplica.

* **Pós Condições**
O sistema exibe uma mensagem afirmando que o evento foi cancelado com sucesso [ME02].

* **Mensagem**
>* **ME01** - “O agendamento foi cancelado com sucesso!”

* **Regras de Negócio**
	Não se aplica.

## 6. C2UC6 - Solicitar Evento
* **Descrição**
	Permite ao usuário solicitar o agendamento de um evento no Jardim Botânico.

* **Atores**
Usuário Cadastrado

* **Precondições**
Estar logado na aplicação web.

* **Fluxo Básico(FB)**
	O caso de uso se inicia quando o usuário seleciona a funcionalidade Agendar um Evento:
>* **1** -  O sistema apresenta os campos de entrada para as informações sobre o evento a ser realizado. [FA01]
>* **2** -  O usuário preenche os campos.
>* **3** -  O usuário seleciona a opção de enviar o pedido de agendamento [FE01] [FE02].
>* **4** -  O caso de uso é encerrado.

>* **1** -  
>* **FA01** -
>> - 

* **Fluxo Alternativo**
>* **FA01** - O usuário cancela o procedimento:
>> - O usuário seleciona a opção de cancelar o procedimento.
>> - O sistema retorna para a área de agendamentos da aplicação web.
>> - O caso de uso é encerrado.

* **Fluxo de Exceção**
>* **FA01** - O usuário não insere todos os dados obrigatórios.
>> - O sistema apresenta uma mensagem ao usuário [ME02].
>> - O sistema destacará os campos que não foram preenchidos.
>> - O caso de uso retorna ao passo 2 do FB.
>* **FA02** - O usuário seleciona um dia e horário onde não é possível realizar um evento.
>> - O sistema apresenta uma mensagem ao usuário [ME03].
>> - O caso de uso retorna ao ao passo 2 do FB.

* **Pós Condições**
O sistema apresenta uma mensagem ao usuário confirmando que o pedido de agendamento foi efetuado com sucesso e que a resposta virá no e-mail cadastrado [ME01].

* **Mensagem**
>* **ME01** - “O pedido de agendamento foi efetuado com sucesso! A resposta ao seu pedido será enviada ao e-mail cadastrado no seu perfil.”
>* **ME02** - “Preencha todos os campos marcados como obrigatórios.”
>* **ME03** - “O dia e horário escolhidos não estão disponíveis para a realização de um evento. Por favor, selecione outro dia e horário.”

* **Regras de Negócio**
Não se aplica.

## 7. C2UC7 - Cancelar solicitação de evento
* **Descrição**
	Permite ao usuário cancelar um evento previamente agendada no Jardim Botânico.

* **Atores**
Usuário Cadastrado

* **Precondições**
Usuário estar logado na aplicação web.


* **Fluxo Básico(FB)**
	O caso de uso se inicia quando o usuário seleciona a funcionalidade Cancelar Solicitação de Visita:
>* **1** -  O sistema apresenta todos os eventos solicitados pelo usuário para datas futuras [FE01].
>* **2** -  O usuário seleciona a solicitação de evento que deseja cancelar [FA01].
>* **3** -  O sistema apresenta uma mensagem perguntando se o usuário realmente deseja cancelar a solicitação de evento [ME01].
>* **4** -  O usuário confirma o cancelamento [FA01].
>* **5** -  Caso de uso encerrado.
 

* **Fluxo Alternativo**
>* **FA01** - O usuário cancela o procedimento:
>> - O usuário seleciona a opção de cancelar o procedimento
>> - O sistema retorna para a área de agendamentos da aplicação web.
>> - O caso de uso é encerrado.

* **Fluxo de Exceção**
>* **FA01** - O usuário não possui solicitações de eventos para datas futuras:
>> - O sistema apresenta uma mensagem informando que o usuário não possui eventos solicitados para datas futuras [ME03].
>> - O usuário confirma a leitura da mensagem.
>> - O sistema retorna para a área de agendamentos da aplicação web.

* **Pós Condições**
O sistema apresenta uma mensagem confirmando que o cancelamento foi realizado com sucesso [ME02].

* **Mensagem**
>* **ME01** - “Você realmente deseja cancelar esta solicitação de visita?”
>* **ME02** - “O cancelamento da solicitação de visita foi efetuado com sucesso!”
>* **ME03** - “Você não possui solicitações de visitas, em datas futuras, no nosso sistema.”

* **Regras de Negócio**
	Não se aplica.

## 8. C2UC8 - Confirmar agendamento de evento
* **Descrição**
Permite ao funcionário confirmar pedidos de agendamento de eventos feitos por usuários cadastrados.

* **Atores**
Funcionário

* **Precondições**
Estar logado na aplicação web.

* **Fluxo Básico(FB)**
	O caso de uso se inicia quando o funcionário seleciona a funcionalidade Analisar Pedido de Agendamento de Evento.
>* **1** -  O sistema apresenta as informações sobre o pedido de agendamento.
>* **2** -  O funcionário seleciona a opção de confirmar o pedido de agendamento [FA01].
>* **3** -  O caso de uso é encerrado.

* **Fluxo Alternativo**
>* **FA01** - O funcionário cancela o procedimento:
>> -O funcionário seleciona a opção de cancelar o procedimento
>> -O sistema retorna para a área de administração de agendamentos da aplicação web.
>> -O caso de uso encerrado é encerrado.

* **Fluxo de Exceção**
Não se aplica.

* **Pós Condições**
O sistema exibe uma mensagem afirmando que o evento foi confirmado com sucesso [ME01].

* **Mensagem**
>* **ME01** - “Agendamento confirmado com sucesso!”

* **Regras de Negócio**
	Não se aplica.


## 9. C2UC9 - Recusar agendamento de evento
* **Descrição**
Permite ao funcionário recusar pedidos de agendamento de eventos feitos por usuários cadastrados.

* **Atores**
Funcionário

* **Precondições**
Estar logado na aplicação web.

* **Fluxo Básico(FB)**
	O caso de uso se inicia quando o funcionário seleciona a funcionalidade Analisar Pedido de Agendamento de Evento.
>* **1** -  O sistema apresenta as informações sobre o pedido de agendamento.
>* **2** - O funcionário seleciona a opção de recusar o pedido de agendamento [FA01].
>* **3** - O sistema apresenta uma mensagem perguntando se o funcionário realmente deseja recusar o pedido de agendamento [FA01].
>* **4** - O funcionário confirma a recusa do agendamento.
>* **5** - O caso de uso é encerrado.

* **Fluxo Alternativo**
>* **FA01** -O funcionário cancela o procedimento:
>> - O funcionário seleciona a opção de cancelar o procedimento.
>> - O sistema retorna para a área de administração de agendamentos da aplicação web.
>> - O caso de uso encerrado é encerrado.

* **Fluxo de Exceção**
Não se aplica.

* **Pós Condições**
O sistema exibe uma mensagem afirmando que o evento foi recusado com sucesso [ME01].

* **Mensagem**
>* **ME01** - “Agendamento recusado com sucesso!”

* **Regras de Negócio**
	Não se aplica.

## 10. C2UC10 - Cancelar agendamento de evento
* **Descrição**
Permite ao funcionário cancelar pedidos de agendamento de eventos já confirmados feitos por usuários cadastrados.

* **Atores**
Funcionário

* **Precondições**
Estar logado na aplicação web.

* **Fluxo Básico(FB)**
	O caso de uso se inicia quando o funcionário seleciona a funcionalidade Cancelar Pedido de Agendamento de Evento.
>* **1** - O sistema apresenta as informações sobre o pedido de agendamento.
>* **2** - O funcionário seleciona a opção de cancelar o agendamento [FA01].
>* **3** - O sistema apresenta uma mensagem perguntando se o agendamento realmente deve ser cancelado [ME01].
>* **4** - O funcionário confirma o cancelamento do agendamento [FA01].
>* **5** - O caso de uso é encerrado.

* **Fluxo Alternativo**
>* **FA01** - O funcionário cancela o procedimento:
>> - O funcionário seleciona a opção de cancelar o procedimento
>> - O sistema retorna para a área de administração de agendamentos da aplicação web.
>> - O caso de uso encerrado é encerrado.

* **Fluxo de Exceção**
Não se aplica.

* **Pós Condições**
O sistema exibe uma mensagem afirmando que o evento foi cancelado com sucesso [ME02].

* **Mensagem**
>* **ME01** - “O agendamento foi cancelado com sucesso!”

* **Regras de Negócio**
	Não se aplica.

## 11. C1C2UC11 - Visualizar agendamentos
* **Descrição:**
Permite ao funcionário visualizar os agendamentos de visitas ou eventos solicitados, confirmados, recusados e cancelados.

* **Atores:**
Funcionário

* **Precondições:**
Estar logado na aplicação web

* **Fluxo Básico(FB)**
	O caso de uso se inicia quando o funcionário seleciona a funcionalidade Visualizar Agendamentos.
>* **1** - O sistema apresenta as opções de filtragens dos agendamentos.
>* **2** - O sistema apresenta os agendamentos de acordo com o filtro selecionado pelo funcionário [FA01] [FA02].
>* **3** - O caso de uso é encerrado.

* **Fluxo Alternativo**
>* **FA01** - O funcionário seleciona uma nova opção de filtragem dos agendamentos
>> - O fluxo retorna ao passo 2 do FB.
>* **FA02** - A busca por agendamentos que se encaixem no filtro fornecido retorna nada
>> - Uma mensagem é exibida avisando que a busca não retornou resultados [ME01].


* **Fluxo de Exceção**
	Não se aplica.

* **Pós Condições**
	Não se aplica.

* **Mensagem**
>* **ME01** - “A busca utilizando o filtro fornecido não retornou resultados.”

* **Regras de Negócio**
	Não se aplica.


## 12. C3UC12 - Manter Usuario
* **Descrição**
	Permite ao usuário criar, visualizar, alterar e remover um cadastro feito.

* **Atores**
Usuário.

* **Precondições**
	Não possui precondições.

* **Fluxo Básico(FB)**
O caso de uso se inicia quando o usuário acessa a área para se cadastrar na aplicação web.
>* **1** - O usuário acessa o site.
>* **2** - O usuário acessa a área de cadastro do site [FA02] [FA03] [FA04].
>* **3** - O sistema apresenta os campos de cadastro para o usuário (nome, e-mail, CPF, telefone, data de nascimento, gênero).
>* **4** - O usuário preenche os dados relativos ao cadastro [FA01].
>* **5** - O usuário confirma seu cadastro [FE01] [FE02]
>* **6** - O sistema manda um e-mail de confirmação para o usuário.
>* **7** - O usuário acessa seu e-mail e confirma seu cadastro.
>* **8** - O sistema confirma o cadastro do usuário [M01].
>* **9** - Cadastro finalizado.

* **Fluxo Alternativo**
>* **FA01** - O usuário cancela a operação.
>> - O usuário cancela a operação.
>> - O sistema retorna mensagem de cancelamento [M04].
>> - O usuário volta à pagina inicial.
>* **FA02** - Após o cadastro, o usuário pode alterar os dados cadastrados.
>> - O usuário entra em sua conta.
>> - O usuário acessa o perfil.
>> - O usuário escolhe alterar os dados.
>> - O sistema apresenta os dados para serem alterados.
>> - O usuário altera os dados [FA01] [FE02].
>> - O usuário salva as alterações.
>> - O sistema atualiza as alterações [M02].
>> - Alteração finalizada.
>* **FA03** - Após o cadastro, o usuário pode deletar sua conta.
>> - O usuário acessa o site.
>> - O usuário entra em sua conta.
>> - O usuário acessa o perfil.
>> - O usuário escolhe deletar sua conta.
>> - O sistema pede confirmação para deletar a conta [FA01].
>> - O usuário confirma.
>> - O sistema deleta a conta do usuário [M03].
>> - Deleção confirmada.
 >* **FA04** - Após o cadastro, o usuário pode visualizar os dados cadastrados.
>> - O usuário acessa o site.
>> - O usuário entra em sua conta.
>> - O usuário acessa o perfil.
>> - O usuário escolhe visualizar os dados os dados.
>> - Visualização terminada.

* **Fluxo de Exceção**
>* **FA01** - O usuário não preenche todos os campos de cadastro.
>> - O sistema apresenta uma mensagem ao usuário [M05].
>> - O sistema destacará os campos que não foram preenchidos.
>> - O caso retorna ao passo 4 do FB.
>* **FA02** - O usuário não preenche todos os campos da forma correta.
>> - O sistema não realiza a operação.
>> - O sistema apresenta mensagem de erro [M07].
>> - O sistema pede para inserir novamente os dados.
>* **FA03** - O usuário não preenche todos os campos obrigatórios.
>> - O sistema não realiza a operação.
>> - O sistema apresenta mensagem de erro [M08].
>> - O sistema pede para inserir novamente os dados.

* **Pós Condições**
	Não se aplica.

* **Mensagem**
>* **ME01** - “Cadastro realizado com sucesso.”
>* **ME02** - “Alterações dos dados realizados com sucesso.”
>* **ME03** - “Conta deletada com sucesso.”
>* **ME04** - “Operação cancelada com sucesso.”
>* **ME05** - “Preencha todos os campos de cadastro.”
>* **ME06** - “Informações fornecidas são incoerentes.”
>* **ME07** - “Informe todos os campos obrigatórios.”

* **Regras de Negócio**
	Não se aplica a regra de negócio.
