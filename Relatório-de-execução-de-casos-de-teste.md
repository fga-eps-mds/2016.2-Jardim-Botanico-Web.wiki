# Especificações de Casos de Teste (ECT)

___
| **Versão** | **Data** | **Descrição da Atualização** | **Responsável** |
|------------|------------------------|------------|------------------------|
| 1.0.0 | 19/09/2016 | Criação do Documento | Mariana Mendes |
| 1.0.1 | 19/09/2016 | Manter Usuário | Mariana Mendes |
| 1.0.2 | 19/09/2016 | Solicitar visita, cancelar solicitação de visita, confirmar agendamento de visita, recusar agendamento de visita, cancelar agendamento de visita | Isaque Alves |
| 1.0.3 | 28/08/2016 | Solicitar evento, cancelar solicitação de evento, confirmar agendamento de evento, recusar agendamento de evento, cancelar agendamento de evento | Isaque Alves |
| 1.2.1 | 29/08/2016| Visualizar Agendamentos | Isaque Alves |
| 1.1.0 | 29/08/2016 | Revisão do Documento | Isaque Alves |
___

## 1. C1UC1 - Solicitar Visita

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC01**|String(status), Date(data), Time(hora), Inteiro(quantidade de pessoas)|**Status:** letras, **Data:** números, **Hora:** números, **Quantidade de pessoas:** números|**Status:** números, string vazia, letras acentuadas, acento; **Data:** letras, caracteres especiais , string vazia, acentos, letras acentuadas; **Hora:**  letras, caracteres especiais , string vazia, acentos, letras acentuadas; **Quantidade de pessoas:** letras, caracteres especiais , string vazia, acentos, letras acentuadas;|OK|


|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC02**|String(status), Date(data), Time(hora), Inteiro(quantidade de pessoas)|**Status:** letras, **Data:** números, **Hora:** números, **Quantidade de pessoas:** números|**Status:** números, string vazia, letras acentuadas, acento; **Data:** letras, caracteres especiais , string vazia, acentos, letras acentuadas; **Hora:**  letras, caracteres especiais , string vazia, acentos, letras acentuadas; **Quantidade de pessoas:** letras, caracteres especiais , string vazia, acentos, letras acentuadas;|OK|


## 2. C1UC2 - Cancelar Solicitação de Visita

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC03**|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|OK|



## 3. C1UC3 - Confirmar agendamento de visita

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC04**|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|OK|


## 4. C1UC4 - Recusar agendamento de visita

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC05**|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|OK|


## 5. C1UC5 - Cancelar Agendamento de Visita

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC06**|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|OK|


## 6. C2UC6 - Solicitar Evento

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC07**|String(status), Date(data), Time(hora), Inteiro(quantidade de pessoas)|**Nome:** letras **Descrição:** letras, números e caracteres.**Status:** letras, **Data:** números, **Hora:** números, **Quantidade de pessoas:** números|**Nome:** números, string vazia, letras acentuadas, acento; **Descrição:** caracteres especiais, string vazia, letras acentuadas, acento; **Status:** números, string vazia, letras acentuadas, acento; **Data:** letras, caracteres especiais , string vazia, acentos, letras acentuadas; **Hora:**  letras, caracteres especiais , string vazia, acentos, letras acentuadas; **Quantidade de pessoas:** letras, caracteres especiais , string vazia, acentos, letras acentuadas;|OK|

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC08**|String(status), Date(data), Time(hora), Inteiro(quantidade de pessoas)|**Nome:** letras **Descrição:** letras, números e caracteres.**Status:** letras, **Data:** números, **Hora:** números, **Quantidade de pessoas:** números|**Nome:** números, string vazia, letras acentuadas, acento; **Descrição:** caracteres especiais, string vazia, letras acentuadas, acento; **Status:** números, string vazia, letras acentuadas, acento; **Data:** letras, caracteres especiais , string vazia, acentos, letras acentuadas; **Hora:**  letras, caracteres especiais , string vazia, acentos, letras acentuadas; **Quantidade de pessoas:** letras, caracteres especiais , string vazia, acentos, letras acentuadas;|OK|


## 7. C2UC7 - Cancelar solicitação de evento

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC09**|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|OK|


## 8. C2UC8 - Confirmar agendamento de evento

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC10**|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|OK|


## 9. C2UC9 - Recusar agendamento de evento

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC11**|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|OK|


## 10. C2UC10 - Cancelar agendamento de evento

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC12**|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|OK|


## 11. C1C2UC11 - Visualizar agendamentos

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC13**|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|OK|


## 12. C3UC12 - Manter Usuario

### Cadastrar Usuario

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC14**|String (email, name, cpf, gênero e senha), Boolean (is_employee), Nascimento (date)|**Email:** números, caracteres; **Nome:** Letras; **Gênero:** Letras; **CPF:** números; **Senha:** letras e números; **Data:** números;|**Email:** caracteres especiais, string vazia, letras acentuadas, acento; **Nome:** números, caracteres especiais, string vazia, letras acentuadas, acento; **Gênero:** números, string vazia, acento, letras acentuadas; **Cpf:** letras, caracteres especiais , string vazia, acentos, letras acentuadas;|OK|


|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC15**|String (email, name, cpf, gênero e senha), Boolean (is_employee), Nascimento (date)|**Email:** números, caracteres; **Nome:** Letras; **Gênero:** Letras; **CPF:** números; **Senha:** letras e números; **Data:** números;|**Email:** caracteres especiais, string vazia, letras acentuadas, acento; **Nome:** números, caracteres especiais, string vazia, letras acentuadas, acento; **Gênero:** números, string vazia, acento, letras acentuadas; **Cpf:** letras, caracteres especiais , string vazia, acentos, letras acentuadas;|OK|

### Editar Perfil

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC16**|String (email, name, cpf, gênero e senha), Boolean (is_employee), Nascimento (date)|**Email:** números, caracteres; **Nome:** Letras; **Gênero:** Letras; **CPF:** números; **Senha:** letras e números; **Data:** números;|**Email:** caracteres especiais, string vazia, letras acentuadas, acento; **Nome:** números, caracteres especiais, string vazia, letras acentuadas, acento; **Gênero:** números, string vazia, acento, letras acentuadas; **Cpf:** letras, caracteres especiais , string vazia, acentos, letras acentuadas;|OK|


|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC17**|String (email, name, cpf, gênero e senha), Boolean (is_employee), Nascimento (date)|**Email:** números, caracteres; **Nome:** Letras; **Gênero:** Letras; **CPF:** números; **Senha:** letras e números; **Data:** números;|**Email:** caracteres especiais, string vazia, letras acentuadas, acento; **Nome:** números, caracteres especiais, string vazia, letras acentuadas, acento; **Gênero:** números, string vazia, acento, letras acentuadas; **Cpf:** letras, caracteres especiais , string vazia, acentos, letras acentuadas;|OK|

### Visualizar Perfil

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC18**|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|OK|


### Excluir Perfil

|**Caso de Teste**|Entrada|Classes de Equivalências Válidas|Classes de Equivalências Inválidas|Status|
|---|---|---|---|---|
|**TC19**|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|Apenas visualização, nenhuma entrada|OK|


# Relatório de testes funcionais

## 1. C1UC1 - Solicitar Visita

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC01**|Solicitar visita com informações válidas|Mensagem: ” Solicitação de visita efetuada com sucesso!” , solicitação feita.|Mensagem: ” Solicitação de visita efetuada com sucesso!” , solicitação feita.|OK|

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC02**|Solicitar visita com informações inválidas|Mensagem: “Solicitação não efetuada” ou “Preencha esse campo”, solicitação não feito.|Mensagem: “Solicitação não efetuada” ou “Preencha esse campo”, solicitação não feito.|OK|


## 2. C1UC2 - Cancelar solicitação de visita

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC03**|Cancelar solicitação de visita com as informações cadastradas.|Mensagem: ” Visitação cancelada”. O status da  solicitação é alterado para “Visitação cancelada por usuário”.|Mensagem: ” Visitação cancelada”. O status da  solicitação é alterado para “Visitação cancelada por usuário”.|OK|


## 3. C1UC3 - Cancelar solicitação de visita

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC04**|Confirmar solicitação de visita com as informações cadastradas.|Mensagem: ” Visitação confirmada”. O status da solicitação é alterado para “Agendado”.|Mensagem: ” Visitação confirmada”.
O status da solicitação é alterado para “Agendado”.|OK|


## 4. C1UC4 - Recusar agendamento de visita

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC05**|Recusar solicitação de visita com as informações cadastradas.|Mensagem: “Visitação recusada” O status da solicitação é alterado para “Recusado por funcionario”.|Mensagem: “Visitação recusada” O status da solicitação é alterado para “Recusado por funcionario”.|OK|


## 5. C1UC5 - Cancelar agendamento de visita

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC06**|Cancelar agendamento de visita com as informações cadastradas.|Mensagem: “Visitação cancelada” O status da solicitação é alterado para “Recusado por funcionario”.|Mensagem: “Visitação cancelada” O status da solicitação é alterado para “Recusado por funcionario”.|OK|


## 6. C2UC6 - Solicitar evento

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC07**|Solicitar evento com informações válidas|Mensagem: ” Solicitação de evento efetuada com sucesso!” , solicitação feita.|Mensagem: ” Solicitação de evento efetuada com sucesso!” , solicitação feita.|OK|

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC08**|Solicitar evento com informações inválidas|Mensagem: “Solicitação não efetuada” ou “Preencha esse campo”, solicitação não feito.|Mensagem: “Solicitação não efetuada” ou “Preencha esse campo”, solicitação não feito.|OK|


## 7. C2UC7 - Cancelar solicitação de evento

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC09**|Cancelar solicitação de evento com as informações cadastradas.|Mensagem: ” Evento cancelado”. O status da  solicitação é alterado para “Visitação cancelada por usuário”.|Mensagem: ” Visitação cancelada”. O status da  solicitação é alterado para “Visitação cancelada por usuário”.|OK|


## 8. C2UC8 - Confirmar agendamento de evento

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC10**|Confirmar solicitação de evento com as informações cadastradas.|Mensagem: “Visitação confirmada” O status da solicitação é alterado para “Confirmado por funcionario”.|Mensagem: “Visitação confirmada” O status da solicitação é alterado para “Confirmado por funcionario”.|OK|


## 9. C2UC9 - Recusar agendamento de evento

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC11**|Recusar solicitação de evento com as informações cadastradas.|Mensagem: “Evento recusado”
O status da solicitação é alterado para “Recusado por funcionario”.|Mensagem: “Evento recusado”
O status da solicitação é alterado para “Recusado por funcionario”.|OK|


## 10. C2UC10 - Cancelar agendamento de evento

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC12**|Cancelar agendamento de evento com as informações cadastradas.|Mensagem: “Evento cancelado” O status da solicitação é alterado para “Recusado por funcionario”.|Mensagem: “Evento cancelado” O status da solicitação é alterado para “Recusado por funcionario”.|OK|

## 11. C1C2UC11 - Visualizar agendamentos

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC13**|Mostrar agendamentos com as informações cadastradas.|Após o usuário solicitar um evento ou uma visita de corretamente, ele é redirecionado para o “show_user”, página de visualização. O funcionário  é redirecionado para o “show”, página de visualização.|Após o usuário solicitar um evento ou uma visita de corretamente, ele é redirecionado para o “show_user”, página de visualização. O funcionário  é redirecionado para o “show”, página de visualização.|OK|


## 11. C1C2UC16 - Manter Usuario

### Cadastrar Usuario

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC14**|Cadastrar um usuário com informações válidas|Mensagem: ” Cadastro efetuado com sucesso!” , cadastro feito.|Mensagem: ” Cadastro efetuado com sucesso!” , cadastro feito.|OK|

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC15**|Cadastrar um usuário com informações  inválidos|Mensagem: “Cadastro não efetuado” ou “Preencha esse campo”, cadastro não feito.|MMensagem: “Cadastro não efetuado” ou “Preencha esse campo”, cadastro não feito.|OK|

### Editar Perfil

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC16**|Editar usuário com informações válidas|Mensagem: ” Perfil atualizado com sucesso!” , edição feito.|Mensagem: ” Perfil atualizado com sucesso!” , edição feito.|OK|

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC17**|Editar usuário com informações inválidos|Mensagem: “Erro ao atualizar o perfil” ou “Preencha esse campo”, edição não feita.|Mensagem: “Erro ao atualizar o perfil” ou “Preencha esse campo”, edição não feita.|OK|


### Mostrar Perfil

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC18**|Mostrar usuário com as informações cadastradas.|Após o usuário se cadastrar de forma certa, ele é redirecionado para o “show”, página de visualização de perfil.|Após o usuário se cadastrar de forma certa, ele é redirecionado para o “show”, página de visualização de perfil.|OK|

### Deletar Perfil

|**Caso de Teste**|Entrada|Resultado esperado|Resultado obtido|Status|
|---|---|---|---|---|
|**TC19**|Dentro da página de editar ou dentro da página show, o usuário entra em “deletar”.|O usuário recebe a mensagem perguntando se o usuário realmente quer excluir sua conta e se ele excluir ele é redirecionado para página de boas vindas.|O usuário recebe a mensagem perguntando se o usuário realmente quer excluir sua conta e se ele excluir ele é redirecionado para página de boas vindas.|OK|
