# Especificações de Casos de Teste (ECT)


| **Versão** | **Data** | **Descrição da Atualização** | **Responsável** |
|------------|------------------------|------------|------------------------|
| 1.0.0 | 27/08/2016 | Criação do Documento | Isaque Alves |
| 1.0.1 | 27/08/2016 | Manter Usuário | Isaque Alves e Mariana Mendes |
| 1.0.2 | 27/08/2016 | Agendar visita/evento e Desagendar visita/evento | Mariana Mendes |
| 1.0.3 | 28/08/2016 | Término do Documento | Mariana Mendes |
| 1.1.0 | 29/08/2016 | Revisão do Documento | Mariana Mendes |


## Sumário

####   [1. UC001 - Manter Usuário]()
>##### [1.1 TC001 - Cadastrar o Usuário]()
>##### [1.2 TC002 - Editar Perfil]()
>##### [1.3 TC003 - Excluir]()
>##### [1.3 TC004 - Visualizar Perfil]()

####   [2. UC002 - Solicitar Visita]()
>##### [2.1 TC005 - Criar visita]()

####   [3. UC003 - Solicitar Evento]()
>##### [3.1 TC006 - Criar evento]()

####   [4. UC004 - Cancelar Solicitação de Visita]()
>##### [4.1 TC007 - Desmarcar evento]()

####   [5. UC005 - Cancelar Solicitação de Evento]()
>##### [5.1 TC008 - Desmarcar evento]()

####   [6. UC006 - Confirmar agendamento]()
>##### [6.1 TC009 - Confirmar agendamento]()

####   [7. UC007 - Recusar agendamento]()
>##### [7.1 TC010 - Recusar agendamento]()

####   [8. UC008 - Cancelar agendamento]()
>##### [8.1 TC011 - Cancelar agendamento]()

####   [9. UC009 - Visualizar agendamentos]()
>##### [9.1 TC012 - Visualizar agendamento]()



## 1. UC001 - Manter Usuário
>### 1.1 TC001 - Cadastrar o Usuário

>|**Caso de Teste**|TC001 - Cadastrar o Usuário|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo cadastrar o usuário|
|**Pré-condições**|Não estar cadastrado no sistema. Preencher o formulário de cadastro corretamente.|
|**Pós-condições**|Cadastra o usuário com sucesso no banco de dados. O sistema exibirá a seguinte mensagem: “Cadastro efetuado com sucesso.”|

>### 1.2 TC002 - Editar Perfil

>|**Caso de Teste**|TC002 - Editar Perfil|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo possibilitar a edição do perfil do usuário.|
|**Pré-condições**|Estar cadastrado no sistema. Preencher formulário de edição corretamente.|
|**Pós-condições**|Edita as informações do usuário com sucesso no banco de dados. O sistema exibirá a seguinte mensagem: “Alterações salvas com sucesso.”|

>### 1.3 TC003 - Excluir

>|**Caso de Teste**|TC003 - Excluir|
|---|---||
|**Descrição**|Este Caso de teste tem como objetivo possibilitar a exclusão de um cadastro de usuário.|
|**Pré-condições**|Estar cadastrado no sistema. Estar logado na aplicação. Solicitar pedido de exclusão de cadastro.|
|**Pós-condições**|O sistema irá redirecionar o usuário para a página inicial.|

>### 1.4 TC004 - Visualizar Perfil

>|**Caso de Teste**|TC004 - Visualizar Perfil|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo mostrar para o usuário todos os seus dados previamente cadastrados.|
|**Pré-condições**|Estar cadastrado no sistema. Estar logado na aplicação. Solicitar visualização de perfil.|
|**Pós-condições**|Mostra as informações do usuário na tela.|


## 2. UC002 - Solicitar Visita
>### 2.1 TC005 - Criar visita

>|**Caso de Teste**|TC005 - Criar visita|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo possibilitar a criação de visitas no Jardim Botânico de Brasília.|
|**Pré-condições**|Preencher o formulário de pedido de visita corretamente. O horário escolhido não deve ter nenhuma visita marcada.|
|**Pós-condições**|Solicitação enviada para o sistema.|

## 3. UC003 - Solicitar Evento
>### 3.1 TC006 - Criar evento

>|**Caso de Teste**|TC006 - Criar evento|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo possibilitar a criação de eventos no Jardim Botânico de Brasília.|
|**Pré-condições**|Preencher o formulário de pedido de evento corretamente. O local escolhido não deve ter nenhum evento marcado.|
|**Pós-condições**|Solicitação enviada para o sistema.|


## 4. UC004 - Cancelar Solicitação de Visita
>### 4.1 TC007 - Desmarcar evento

>|**Caso de Teste**|TC007 - Desmarcar evento|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo possibilitar a desmarcação de visitas no Jardim Botânico de Brasília. |
|**Pré-condições**|O usuário deverá selecionar a opção de cancelar solicitar sua visita.|
|**Pós-condições**|Ter solicitação de visita cancelada.|


## 5. UC005 - Cancelar Solicitação de Evento
>### 5.1 TC008 - Desmarcar evento

>|**Caso de Teste**|TC008 - Desmarcar evento|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo possibilitar a desmarcação de  visitas no Jardim Botânico de Brasília.|
|**Pré-condições**|O usuário deverá selecionar a opção de cancelar solicitação de visita.|
|**Pós-condições**|Ter solicitação de evento cancelada.|


## 6. UC006 - Confirmar agendamento
>### 6.1 TC009 - Confirmar agendamento

>|**Caso de Teste**|TC009 - Confirmar agendamento|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo possibilitar a confirmação de um agendamento previamente solicitado pelo usuário.|
|**Pré-condições**|O funcionário deverá abrir a área de visualização de agendamentos e confirmar os agendamentos que desejar.|
|**Pós-condições**|Ter eventos e/ou visitas selecionados confirmados. Sistema exibirá a seguinte mensagem: “Agendamento confirmado com sucesso.”|


## 7. UC007 - Recusar agendamento
>### 7.1 TC010 - Recusar agendamento

>|**Caso de Teste**|TC010 - Recusar agendamento|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo possibilitar a opção de recursar um agendamento previamente solicitado pelo usuário.|
|**Pré-condições**|O funcionário deverá abrir a área de visualização de agendamentos. Recusar as solicitações de agendamentos que desejar.|
|**Pós-condições**|Ter eventos e/ou visitas selecionados recusados. Sistema exibirá a seguinte mensagem: “Agendamento recusado com sucesso.”|


## 8. UC008 - Cancelar agendamento
>### 8.1 TC011 - Cancelar agendamento

>|**Caso de Teste**|TC011 - Cancelar agendamento|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo possibilitar o cancelamento de um agendamento previamente feito pelo usuário.|
|**Pré-condições**|O funcionário deverá abrir a área de visualização de agendamento. Cancelar os agendamentos que já haviam sido confirmados.|
|**Pós-condições**|Ter eventos e/ou visitas selecionados cancelados. Sistema exibirá a seguinte mensagem: “Agendamento cancelado com sucesso.”|


## 9. UC009 - Visualizar agendamentos
>### 9.1 TC012 - Visualizar agendamento

>|**Caso de Teste**|TC012 - Visualizar agendamento|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo mostrar para o funcionários todas as solicitações de visitas e/ ou eventos, tantos as que foram aceitas, quanto as que foram recusadas.|
|**Pré-condições**|Ter um agendamento cadastrado no banco de dados.|
|**Pós-condições**|Mostrar todos os atributos e seus valores para o usuário/funcionário cadastrado no sistema.|

