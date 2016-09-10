## Plano de Gerenciamento de Riscos
## Versão <1.2>
### Histórico de Versões

| Data  | Versão | Descrição                          | Responsável     |
|-------|--------|------------------------------------|-----------------|
| 27/08 | 1.0    | Finalização e revisão do documento | Gustavo Moreira |
| 03/09 | 1.1    | Revisão do documento | Gustavo Moreira |
| 08/09 | 1.2    | Adição da EAR | Gustavo Moreira |

## 1. Introdução

Este artefato tem como objetivo identificar os riscos para o andamento desejável do projeto, através dos riscos identificados, eles serão destrinchados granularmente por causa, solução e grau de impacto. A partir de todos os dados coletados e analisados, algumas estratégias serão formuladas para tentar diminuir as consequências provindas destes riscos.

## 2. Planejamento da Gerência de Riscos

Levando-se em conta a literatura do PMBOK, este planejamento busca decidir como proceder em situações de risco para o projeto, de modo que qualquer acontecimento inesperado não gere grandes prejuízos de custo e prazo.     

## 3. Identificação dos Riscos

| Riscos                                                      | Impacto                                                                           |
|-------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Greve da UnB                                                | Cronograma alterado e insatisfação do cliente, por atrasar a entrega do produto   |
| Desistência de membros da equipe                            | Sobrecarga de atividades aos membros restantes                                    |
| Alteração no cronograma inicial                             | Alto custo para alterar o cronograma em fases avançadas do projeto                |
| Mudança dos requisitos                                      | Alto custo para modificar requisitos no decorrer do projeto                       |
| Reação negativa do público                                  | Insatisfação do cliente                                                           |
| Falha no planejamento                                       | Prazo excedido                                                                    |
| Falta de conhecimento das tecnologias utilizadas no projeto | Custo elevado para a realização de treinamentos                                   |
| Falta de usabilidade e interface amigável do produto        | Insatisfação do cliente, por serem requisitos não funcionais esperados pelo mesmo |
| Roubo das aquisições do projeto                             | Custo com a compra de novos equipamentos                                          |
| Implantação erronea da arquitetura | Alto custo para refatorar o sistema |
| Entrega do produto antecipadamente                          | Satisfação do cliente e possibilidade de melhorias no produto                     |
| Aprovação do público                                        | Possibilidade da manutenção e evolução do software                                |

## 4. Análise Qualitativa e Quantitativa dos Riscos

Neste tópico os riscos serão categorizados por níveis de impacto, sendo eles: alto, médio e baixo, através de um intervalo probabilístico.
 
Impactos:
·  	Baixo: O projeto não é impactado de maneira desastrosa, porém o seu prazo é comprometido
·  	Médio: O projeto é impactado de maneira relevante
·  	Alto: O projeto é inviabilizado

| Probabilidade | Intervalo Probabilístico |
|---------------|--------------------------|
| Baixo         | 0% >= p < 30%            |
| Médio         | 30% > p <= 70%           |
| Alto          | 70% > p 100 <= 100%      |


## 5. Planejamento das Respostas aos Riscos

Para controlar os riscos de forma eficaz, um planejamento deve ser realizado, a estratégia a ser utilizada pela equipe será traçada por pontos, que serão distribuídos pelo seu nível de impacto e a sua probabilidade de ocorrer. A partir da soma dos pontos associados, teremos o grau de gravidade do risco, isto posto será traçado um plano de ação por grau de prioridade.

Impacto:

| Impacto | Pontos |
|---------|--------|
| Baixo   | 5      |
| Médio   | 10     |
| Alto    | 15     |

Probabilidade:

| Probabilidade | Pontos |
|---------------|--------|
| Baixo         | 5      |
| Médio         | 10     |
| Alto          | 15     |

Probabilidade x Risco:

| Probabilidade x Risco |       | Impacto |      |
|-----------------------|-------|---------|------|
| Probabilidade         | Baixo | Médio   | Alto |
| Baixo                 | 25    | 50      | 75   |
| Médio                 | 50    | 100     | 150  |
| Alto                  | 75    | 150     | 225  |

Prioridade:

| Prioridade | Intervalo | Ação      |
|------------|-----------|-----------|
| Baixo      | 0 - 10    | Aceitação |
| Médio      | 10 - 20   | Atuação   |
| Alto       | 20 - 30   | Prevenção |

## 6.  Monitoração e Controle dos Riscos

| Risco                                                       | Impacto    | Probabilidade | Prioridade | Estratégia                                                      |
|-------------------------------------------------------------|------------|---------------|------------|-----------------------------------------------------------------|
| Greve da UnB                                                | Alto - 15  | Alta - 15     | Alta       | Aceitar e remodelar o cronograma                                |
| Desistência de membros da equipe                            | Alto - 15  | Alta - 15     | Alta       | Divir atividades entre os membros restantes                     |
| Alteração no cronograma inicial                             | Médio - 10 | Média - 10    | Média      | Aceitar e remodelar o cronograma                                |
| Mudança dos requisitos                                      | Alto - 15  | Média - 10    | Alta       | Estar sempre monitorando o projeto                              |
| Reação negativa do público                                  | Médio - 10 | Baixa - 5     | Média      | Aceitar                                                         |
| Falha no planejamento                                       | Alto - 15  | Baixa - 5     | Alta       | Realizar os planos de gerenciamento baseados no PMBOK           |
| Falta de conhecimento das tecnologias utilizadas no projeto | Alto - 15  | Baixa - 5     | Média      | Realizar treinamentos                                           |
| Falta de usabilidade e interface amigável do produto        | Médio - 10 | Baixa - 5     | Média      | Realizar treinamentos sobre front-end e interação com o usuário |
| Roubo das aquisições do projeto                             | Baixo - 5  | Baixa - 5     | Baixa      | Aceitar e comprar novos equipamentos                            |
| Implantação erronea da arquitetura | Médio - 10 | Média - 10 | Média | Monitorar o desenvolvimento do projeto |