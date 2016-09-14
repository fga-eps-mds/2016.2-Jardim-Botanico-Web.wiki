# Especificação Suplementar

___
| **Versão** | **Data** | **Descrição da Atualização** | **Responsável** |
|------------|------------------------|------------|------------------------|
| 1.0.0 | 01/09 | Inicio do Documento e criação do sumário | Mariana Mendes |
| 1.0.1 | 01/09 | Introdução, Desempenho, Requisitos do sistema, Requisitos de Usabilidade, Requisitos de Confiabilidade e Componentes Adquiridos | Mariana Mendes, Isaque Alves, Diego França, Bernardo Henrique |
___
## Sumário

###   [1. Introdução ](#1-introdução-1)
>####   [1.1 Finalidade ](#11-finalidade-1)
>####   [1.2 Escopo ](#12-escopo-1)
>####   [1.3 Definições, Acrônimos e Abreviações	](#13-definições--acrônimos-e-abreviações-1)
>####   [1.4 Referências ](#14-referências-1)

###   [2. Funcionalidade ](#2-funcionalidade-1)
###   [3. Usabilidade ](#3-usabilidade-1)
###   [4. Confiabilidade ](#4-confiabilidade-1)
###   [5. Suportabilidade ](#5-suportabilidade-1)
###   [6. Restrições de Design ](#6-restrições-de-design-1)
###   [7. Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line ](#7-requisitos-de-sistema-de-ajuda-e-de-documentação-de-usuário-on-line-1)
###   [8. Componentes Adquiridos ](#8-componentes-adquiridos-1)

###   [9. Interfaces ](#9-interfaces-1)
>####   [9.1 Interfaces do Usuário ](#91-interfaces-do-usuário-1)
>####   [9.2 Interfaces de Comunicação	](#12-interfaces-de-comunicação-1)

###   [10. Observações Legais, de Copyright e Outras ](#10-observações-legais--de-copyright-outras-1)
___


## 1. Introdução
>### 1.1 Finalidade
Este documento tem como finalidade apresentar os requisitos do sistema que não foram capturados no modelo de casos de uso. Entre esses requisitos estão incluídos os requisitos legais e reguladores, incluindo padrões de aplicativo, requisitos como sistemas operacionais e ambientes, entre outros.

>### 1.2 Escopo
O site do Jardim Botânico de Brasília permite a visualização de todas as informações do espaço e também possui material de cunho educativo acerca do meio ambiente. O diferencial do Jardim Botânico Web está em sua interface mais interativa com o usuário, mapas com trilhas de localização e área para agendamento de visitas e eventos.

>### 1.3 Definições,  Acrônimos e Abreviações
| **Definições,  Acrônimos e Abreviações** | **Significado** |
|------------|------------------------|
| Jardim Botânico Web | Nome do projeto |
| JBB | Jardim Botânico de Brasília |


>### 1.4 Referências

>Rational Software Corporation. Especificação Suplementar. Disponível em: <http://www.wthreex.com/rup/webtmpl/templates/req/rup_sspec.htm>.
Acesso em: 1 de setembro de 2016.

>Rational Software Corporation. Conceitos: Requisitos. Disponível em: <http://www.wthreex.com/rup/process/workflow/requirem/co_req.htm>.
Acesso em: 1 de setembro de 2016.

><http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/req/rup_sspec.htm>.
Acesso em:  2 de setembro de 2016.

>Folha de Estilo. Disponível em:
<https://github.com/fga-gpp-mds/2016.2-Time06-Jardim-Botanico-Web/wiki/Folha-de-Estilo>.
Acesso em: 2 de setembro de 2016.


## 2. Funcionalidade

|**Requisito**|**Descrição**|
|---|---|
|RF01|O sistema deve cadastrar usuários.|
|RF02|O sistema apresentar as informações do usuário.|
|RF03|O sistema deve alterar as informações cadastradas dos usuários.|
|RF04|O sistema deve deletar o cadastro do usuário.|
|RF05|O sistema permite agendar visitas e eventos.|
|RF06|O sistema permite desmarcar visitas e eventos.|
|RF07|O sistema permite confirmar visitas e eventos.|
|RF08|O sistema permite cancelar visitas e eventos.|
|RF09|O sistema permite recusar visitas e eventos.|
|RF10|O sistema permite visualizar visitas e eventos.|


## 3. Usabilidade

|**Requisito**|**Descrição**|
|---|---|
|RU01|A aplicação deve ser de fácil manuseio e aprendizado.|
|RU02|Na ocorrência de um erro, o sistema deve mostrar a descrição e a solução do mesmo.|
|RU03|A aplicação deve prevenir erros.|
|RU04|A linguagem da aplicação deve ser semelhante á linguagem natural do usuário.|
|RU05|A aplicação deve permitir que o usuário refaça suas ações.|
|RU06|A aplicação deve permitir que o usuário cancele suas ações.|

## 4.	Confiabilidade

|**Requisitos**|**Descrição**|
|---|---|
|RC01|A aplicação deve assegurar a privacidade dos dados dos usuários e funcionários cadastrados.|
|RC02|A aplicação deve prever erros.|
|RC03|A aplicação deve possibilitar a recuperação de erros.|
|RC04|A ocorrência de falhas na aplicação deve ser minimizada ao máximo.|


## 5. Suportabilidade
Para aprimorar o suporte e manutenção da aplicação, foi criada uma Folha de Estilo do projeto com padrões de codificação e convenções de nomeação que deverão ser seguidas pelos desenvolvedores quando estiverem codificando.
Para aprimorar o suporte e manutenção da aplicação,5. Suportabilidade
Para aprimorar o suporte e manutenção da aplicação, foi criada uma Folha de Estilo do projeto com padrões de codificação e convenções de nomeação que deverão ser seguidas pelos desenvolvedores quando estiverem codificando.
foi criada uma Folha de Estilo do projeto com padrões de codificação e convenções de nomeação que deverão ser seguidas pelos desenvolvedores quando estiverem codificando.


##  6. Restrições de Design
|**Restrição**|**Descrição**|
|---|---|
|RD01|A linguagem de programação Ruby deve ser utilizada para o desenvolvimento da aplicação.|
|RD02|O framework Rails deve ser utilizado para o desenvolvimento da aplicação.|
|RD03|O padrão de arquitetura utilizado no desenvolvimento da  aplicação deve ser o MVC (model-view-controller).|
|RD04|A ferramenta de controle de versionamento GitHub deve ser utilizada para armazenar o código e a documentação da aplicação.|


## 7. Requisitos de Sistema de Ajuda e de Documentação de Usuário on-line
A aplicação possuirá uma página específica para ajudar o usuário, e um link para esta no rodapé da aplicação. Para o caso da dúvida não ser sanada, a aplicação também possuirá uma página de contato para a requisição de mais informações.


## 8. Componentes Adquiridos
A aplicação web necessita que um servidor seja adquirido para sua hospedagem.


## 9.Interfaces

>### 9.1 Interfaces com o Usuário
A aplicação deve ter interfaces com o usuário que serão visualizadas a partir do navegador utilizado por este (computador desktop e notebooks).

>### 9.2 Interfaces de Comunicação
A comunicação entre a aplicação web e o dispositivo eletrônico utilizado pelo usuário (computadores desktops e notebook) será realizada através da internet.


## 10. Observações Legais, Copyright e Outros
Esta aplicação está otimizada apenas para o uso ao qual foi documentada. Não está restrita ao uso documentado, porém não é garantido o funcionamento fora do escopo definido neste documento.
