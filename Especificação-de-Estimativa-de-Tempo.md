### Histórico de Versões
| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 20/09 | 1.0    | Criação do documento |Adailson Santos |


## 1.	Propósito
  Este documento tem como finalidade descrever como a equipe de gerência de projetos criou a tabela de estimativa de tempo, como funciona a tabela e quais foram os resultados obtidos a partir do desenvolvimento da mesma.
## 2.	Estimativa de Custo e Tempo
  De acordo com a técnica _PERT (Program Evaluation and Review Technique)_, há três estimativas possíveis para tratar em cada atividade: Estimativa Otimista (O), Estimativa Pessimista (P) e Estimativa Mais Provável (MP). 
Essas estimativas juntas pondera as incertezas e riscos envolvidos na atividade. 

## 3.	A Tabela
![](http://i63.tinypic.com/14947pj.png)
[Clique aqui](http://oi63.tinypic.com/14947pj.jpg) para visualizar melhor a imagem.

Nesta tabela, as fases, macro-atividades e atividades definidas no cronograma foram inseridas na tabela de tempo/custo, seguindo o modelo das fases do UP. A explicação de cada coluna é descrita na tabela abaixo:

| Coluna | Conceito  | Inserção                       | 
|-------|--------|---------------------------------|----------------|
| Duração Otimista (Ot) | Quando a execução de atividade ocorre perfeitamente.    | Inserir o tempo estimado de maneira otimista |
| Duração Pessimista (P) | Quando a execução de atividade ocorre da pior maneira possível.    | Inserir o tempo estimado de maneira pessimista |
| Duração Realista (MP) | Quando a execução da atividade ocorre normalmente, sem imprevistos.    | Inserir o tempo estimado de maneira realista |
| Estimativa de Duração Final (E) | Estimativa esperada de acordo com o cálculo das estimativas    | Para cada célula de atividade dessa coluna é feito o devido cálculo: E = (Ot + 4*MP + P)/6 |
| Duração Final Real | Duração da atividade que aconteceu realmente    | Inserir a duração da atividade de acordo com a Tabela de Horas |
| Esforço Realizado | Percentual de execução da atividade    | Inserir a porcentagem de conclusão da atividade ao fim da iteração (obs: caso o percentual seja abaixo de 100% significa que a atividade entrará como débido para próxima iteração   |
| Esforço Realizado | Percentual de execução da atividade    | Inserir a porcentagem de conclusão da atividade ao fim da iteração (obs: caso o percentual seja abaixo de 100% significa que a atividade entrará como débido para próxima iteração   |
| Valor Agregado | Cálculo do valor em Reais(R$) do que foi agregado para o cliente    | É a multiplicação do Valor Planejado com o Esforço Realizado   |
| Custo Real | Cálculo do valor em Reais(R$) do que foi gasto pela equipe    | Multiplica-se a Duração Final Real pelo Custo hora/aluno(15,30) e por 24   |
| Valor Planejado | Cálculo do valor em Reais(R$) do que foi planejado    | Multiplica-se a Estimativa de Duração Final pelo Custo hora/aluno(15,30) e por 24   |


