# Especificações de Casos de Teste (ECT)

___
| **Versão** | **Data** | **Descrição da Atualização** | **Responsável** |
|------------|------------------------|------------|------------------------|
| 1.0.0 | 27/08/2016 | Criação do Documento | Isaque Alves |
| 1.0.1 | 27/08/2016 | Manter Usuário | Isaque Alves e Mariana Mendes |
| 1.0.2 | 27/08/2016 | Agendar visita/evento e Desagendar visita/evento | Mariana Mendes |
| 1.0.3 | 28/08/2016 | Término do Documento | Mariana Mendes |
| 1.1.0 | 29/08/2016 | Revisão do Documento | Mariana Mendes |
| 1.2.1 | 29/08/2016| Alteração nos casos de testes e Revisão do documento | João Henrique Egewarth e Mariana Mendes |
| 1.3.0 | 19/09/2016 | Revisão do Documento | Isaque Alves |
___
## Sumário

####   [1 C1UC1 - Solicitar visita](#1-c1uc1---solicitar-visita-1)
####   [2 C1UC2 - Cancelar solicitação de visita](#2-c1uc2---cancelar-solicitação-de-visita-1)
####   [3 C1UC3 - Confirmar agendamento de visita](#3-c1uc3---confirmar-agendamento-de-visita-1)
####   [4 C1UC4 - Recusar agendamento de visita](#4-c1uc4---recusar-agendamento-de-visita-1)
####   [5 C1UC5 - Cancelar agendamento de visita](#5-c1uc5---cancelar-agendamento-de-visita-1)


####   [6 C2UC6 - Solicitar evento](#6-c2uc6---solicitar-evento-1)
####   [7 C2UC7 - Cancelar solicitação de evento](#7-c2uc7---cancelar-solicitação-de-evento-1)
####   [8 C2UC8 - Confirmar agendamento de evento](#8-c2uc8---confirmar-agendamento-de-evento-1)
####   [9 C2UC9 - Recusar agendamento de evento](#9-c2uc9---recusar-agendamento-de-evento-1)
####   [10 C2UC10 - Cancelar agendamento de evento](#10-c2uc10---cancelar-agendamento-de-evento-1)

####   [11 C1C2UC11 - Visualizar agendamentos](#11-c1c2uc11---visualizar-agendamentos-1)

####   [12 C1C2UC16 - Manter Usuário](#12-c3uc12---manter-usuário-1)
___

## 1. C1UC1 - Solicitar Visita

|**Caso de Teste**|TC01 - Criar visita com dados válidos|
|---|---||
|**Descrição**|Testar a criação de visitas no Jardim Botânico de Brasília.|
|**Pré-condições**|Preencher o formulário de pedido de visita corretamente. O horário escolhido não deve ter nenhuma visita marcada no mesmo dia.|
|**Pós-condições**|Solicitação enviada para o sistema.|


|**Caso de Teste**|TC02 - Criar visita com dados inválidos|
|---|---||
|**Descrição**|Testar se o sistema informa o usuário caso algum dado esteja preenchido incorretamente.|
|**Pré-condições**|Preencher o formulário de pedido de visita incorretamente. O horário escolhido pode ter nenhuma visita marcada no mesmo dia.|
|**Pós-condições**|Informa ao usuário que algum dado está preenchido incorretamente. O sistema exibirá a seguinte mensagem: “Informações inválidas.”


## 2. C1UC2 - Cancelar Solicitação de Visita

|**Caso de Teste**|TC03 - Desmarcar visita.|
|---|---||
|**Descrição**|Testar a desmarcação de visitas no Jardim Botânico de Brasília.|
|**Pré-condições**|O usuário deverá selecionar a opção de cancelar solicitar sua visita.|
|**Pós-condições**|Solicitação de visita cancelada.|


## 3. C1UC3 - Confirmar agendamento de visita

|**Caso de Teste**|TC004 - Confirmar agendamento de visita|
|---|---||
|**Descrição**|Testar a confirmação de um agendamento previamente solicitado pelo usuário.|
|**Pré-condições**|O funcionário deverá abrir a área de visualização de agendamentos e confirmar os agendamentos que desejar.|
|**Pós-condições**|Visitas selecionados confirmados. Sistema exibirá a seguinte mensagem: “Agendamento confirmado com sucesso.”|


## 4. C1UC4 - Recusar agendamento de visita

|**Caso de Teste**|TC005 - Recusar agendamento de visita|
|---|---||
|**Descrição**|Testar a opção de recusar um agendamento previamente solicitado pelo usuário..|
|**Pré-condições**|O funcionário deverá abrir a área de visualização de agendamentos. Recusar as solicitações de agendamentos que desejar.|
|**Pós-condições**|Visitas selecionados recusados. Sistema exibirá a seguinte mensagem: “Agendamento recusado com sucesso.”|


## 5. C1UC5 - Cancelar Agendamento de Visita

|**Caso de Teste**|TC06 - Cancelar agendamento de visita|
|---|---||
|**Descrição**|Testar o cancelamento de um agendamento previamente feito pelo usuário.|
|**Pré-condições**|O funcionário deverá abrir a área de visualização de agendamento. Cancelar os agendamentos que já haviam sido confirmados.|
|**Pós-condições**|Visitas selecionadas cancelados. Sistema exibirá a seguinte mensagem: “Agendamento cancelado com sucesso.”|


## 6. C2UC6 - Solicitar Evento

|**Caso de Teste**|TC07 - Criar evento com dados válidos|
|---|---||
|**Descrição**|Testar a criação de eventos no Jardim Botânico de Brasília.|
|**Pré-condições**|Preencher o formulário de pedido de evento corretamente. O local escolhido não deve ter nenhum evento marcado.|
|**Pós-condições**|Solicitação enviada para o sistema.|

|**Caso de Teste**|TC08 - Criar evento com dados inválidos|
|---|---||
|**Descrição**|Testar se o sistema informa o usuário caso algum dado esteja preenchido incorretamente.|
|**Pré-condições**|Preencher o formulário de pedido de evento incorretamente. O local escolhido pode ter um evento marcado.|
|**Pós-condições**|Informa ao usuário que algum dado está preenchido incorretamente. O sistema exibirá a seguinte mensagem: “Informações inválidas.”|

## 7. C2UC7 - Cancelar solicitação de evento

|**Caso de Teste**|TC09 - Desmarcar evento|
|---|---||
|**Descrição**|Testar a desmarcação de  visitas no Jardim Botânico de Brasília.|
|**Pré-condições**|O usuário deverá selecionar a opção de cancelar solicitação de visita.|
|**Pós-condições**|Solicitação de evento cancelada.|


## 8. C2UC8 - Confirmar agendamento de evento

|**Caso de Teste**|TC10 - Confirmar agendamento de evento|
|---|---||
|**Descrição**|Testar a confirmação de um agendamento previamente solicitado pelo usuário.|
|**Pré-condições**|O funcionário deverá abrir a área de visualização de agendamentos e confirmar os agendamentos que desejar.|
|**Pós-condições**|Eventos selecionados confirmados. Sistema exibirá a seguinte mensagem: “Agendamento confirmado com sucesso.””|


## 9. C2UC9 - Recusar agendamento de evento

|**Caso de Teste**|TC11- Recusar agendamento de evento|
|---|---||
|**Descrição**|Testar a opção de recusar um agendamento previamente solicitado pelo usuário.|
|**Pré-condições**|O funcionário deverá abrir a área de visualização de agendamentos. Recusar as solicitações de agendamentos que desejar.|
|**Pós-condições**|Eventos selecionados recusados. Sistema exibirá a seguinte mensagem: “Agendamento recusado com sucesso.”|


## 10. C2UC10 - Cancelar agendamento de evento

|**Caso de Teste**|TC12 - Cancelar agendamento de evento|
|---|---||
|**Descrição**|Testar o cancelamento de um agendamento previamente feito pelo usuário.|
|**Pré-condições**|O funcionário deverá abrir a área de visualização de agendamento. Cancelar os agendamentos que já haviam sido confirmados.|
|**Pós-condições**|Ter eventos selecionados cancelados. Sistema exibirá a seguinte mensagem: “Agendamento cancelado com sucesso.”|



## 11. C1C2UC11 - Visualizar agendamentos

|**Caso de Teste**|TC13 - Visualizar agendamento|
|---|---||
|**Descrição**|Mostrar para o funcionários todas as solicitações de visitas e/ ou eventos, tantos as que foram aceitas, quanto as que foram recusadas.|
|**Pré-condições**|Ter um agendamento cadastrado no banco de dados.|
|**Pós-condições**|Mostrar todos os atributos e seus valores para o usuário/funcionário cadastrado no sistema.|

## 12. C1C2UC16 - Manter Usuário

|**Caso de Teste**|TC14 - Cadastrar o Usuário|
|---|---||
|**Descrição**|Testar o cadastro de usuário|
|**Pré-condições**|Não estar cadastrado no sistema. Preencher o formulário de cadastro corretamente.|
|**Pós-condições**|Cadastra o usuário com sucesso no banco de dados. O sistema exibirá a seguinte mensagem: “Cadastro efetuado com sucesso.”|


|**Caso de Teste**|TC15 - Cadastrar o Usuário com informações invalidas.|
|---|---||
|**Descrição**|Testar se o sistema informa o usuário caso algum dado esteja preenchido incorretamente.|
|**Pré-condições**|Não estar cadastrado no sistema. Preencher o formulário de cadastro incorretamente.|
|**Pós-condições**|Informa o usuário que algum dado está preenchido incorretamente. O sistema exibirá a seguinte mensagem: “Informações invalidas.”|


|**Caso de Teste**|TC16 - Editar Perfil com informações válidas.|
|---|---||
|**Descrição**|Testar se o sistema informa o usuário caso algum dado esteja preenchido incorretamente..|
|**Pré-condições**|Estar cadastrado no sistema. Preencher formulário de edição corretamente.|
|**Pós-condições**|Edita as informações do usuário com sucesso no banco de dados. O sistema exibirá a seguinte mensagem: “Alterações salvas com sucesso.”|


|**Caso de Teste**|TC17 - Editar perfil com informações inválidas|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo testar se o sistema informa o usuário caso algum dado esteja preenchido incorretamente.|
|**Pré-condições**|Estar cadastrado no sistema. Preencher formulário de edição incorretamente.|
|**Pós-condições**|Informa o usuário que algum dado está preenchido incorretamente. O sistema exibirá a seguinte mensagem: “Informações invalidas.”|


|**Caso de Teste**|TC18 - Visualizar Perfil|
|---|---||
|**Descrição**|Testar a apresentação para o usuário de todos os seus dados previamente cadastrados.|
|**Pré-condições**|Estar cadastrado no sistema. Estar logado na aplicação. Solicitar visualização de perfil.|
|**Pós-condições**|Mostra as informações do usuário na tela.|


|**Caso de Teste**|TC19 - Excluir|
|---|---||
|**Descrição**|Testar a exclusão de um cadastro de usuário.|
|**Pré-condições**|Estar cadastrado no sistema. Estar logado na aplicação. Solicitar pedido de exclusão de cadastro.|
|**Pós-condições**|O sistema irá redirecionar o usuário para a página inicial.|
