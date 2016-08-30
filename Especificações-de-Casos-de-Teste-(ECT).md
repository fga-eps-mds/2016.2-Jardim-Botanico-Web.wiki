# Especificações de Casos de Teste (ECT)


| **Versão** | **Data** | **Descrição da Atualização** | **Responsável** |
|------------|------------------------|------------|------------------------|
| 1.0.0 | 27/08/2016 | Criação do Documento | Isaque Alves |
| 1.0.1 | 27/08/2016 | Manter Usuário | Isaque Alves e Mariana Mendes |
| 1.0.2 | 27/08/2016 | Agendar visita/evento e Desagendar visita/evento | Mariana Mendes |
| 1.0.3 | 28/08/2016 | Término do Documento | Mariana Mendes |
| 1.1.0 | 29/08/2016 | Revisão do Documento | Mariana Mendes |
| 1.2.1 | 29/08/2016| Alteração nos casos de testes e Revisão do documento | João Henrique Egewarth e Mariana Mendes |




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


>### 1.2 TC002 - Cadastrar o Usuário com informações invalidas.

>|**Caso de Teste**|TC002 - Cadastrar o Usuário com informações invalidas.|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo testar se o sistema informa o usuário caso algum dado esteja preenchido incorretamente.|
|**Pré-condições**|Não estar cadastrado no sistema. Preencher o formulário de cadastro incorretamente.|
|**Pós-condições**|Informa o usuário que algum dado está preenchido incorretamente. O sistema exibirá a seguinte mensagem: “Informações invalidas.”|


>### 1.3 TC003 - Editar Perfil

>|**Caso de Teste**|TC003 - Editar Perfil|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo possibilitar a edição do perfil do usuário.|
|**Pré-condições**|Estar cadastrado no sistema. Preencher formulário de edição corretamente.|
|**Pós-condições**|Edita as informações do usuário com sucesso no banco de dados. O sistema exibirá a seguinte mensagem: “Alterações salvas com sucesso.”|

>### 1.4 TC004 - Editar perfil com informações inválidas


>|**Caso de Teste**|TC004 - Editar perfil com informações inválidas|
|---|---||
|**Descrição**|Este caso de teste tem como objetivo testar se o sistema informa o usuário caso algum dado esteja preenchido incorretamente.|
|**Pré-condições**|Estar cadastrado no sistema. Preencher formulário de edição incorretamente.|
|**Pós-condições**|Informa o usuário que algum dado está preenchido incorretamente. O sistema exibirá a seguinte mensagem: “Informações invalidas.”|
