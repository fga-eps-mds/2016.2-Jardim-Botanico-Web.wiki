# Política de uso do repositório

# 1.  Política de Branches
O repositório do JBB-Web será dividido em duas branches principais e *n* branches para funcionalidades em desenvolvimento.
* A branch *master* será a principal branch do repositório, além de ser a branch que contém a versão estável do projeto. Apenas a equipe de gestão terá permissão para modificá-la.

* A branch *development* será a branch de desenvolvimento, onde o trabalho de toda a equipe será unificado. Caso a branch esteja estável e gere uma build funcional um pull request para a branch *master* deverá ser realizado para que a equipe de gestão possa validar e realizar o merge.

* As outras branches deverão ser criadas para o desenvolvimento de uma funcionalidade *x* e devem ter o mesmo nome da funcionalidade em questão. Após a conclusão(código estável e devidamente testado) da funcionalidade deverá ser feito o merge na branch *development*.

* No início de cada dia, antes de desenvolver qualquer funcionalidade o desenvolvedor deve atualizar a branch na qual vai trabalhar com a branch *development*, para garantir que a sua branch esteja com todo o trabalho realizado no dia anterior e evitar maiores problemas.

* Ao final de cada dia de trabalho, o desenvolvedor deve submeter um pull request da sua branch *funcionalidadeX* para a branch *development*, assim alguém da equipe de gestão poderá validar o pull request e aceitar ou recusar o mesmo.

Após a conclusão e a integração de cada funcionalidade, deverá ser respeitado o prazo de 5 dias para a exclusão daquela branch.

# 2.  Política de commits
1. Todos os commits devem ser feitos em inglês e com letra maiúscula no início.
2. Todos os commits deverão ser atômicos, ou seja, contemplar o mínimo possível de código, um método por exemplo.
3. Todos os commits devem seguir o seguinte padrão:

>git commit

Onde após o comando será aberto o editor de texto utilizado pelo usuário e ele deve colocar o seguinte padrão:

[Exemplo](http://imgur.com/Nx1i1Km)

Com um título para o commit, geralmente o nome da funcionalidade em desenvolvimento e uma breve descrição para o que foi feito naquele commit.

# 3.  Issues
O uso de issues é obrigatório para todos aqueles que forem desenvolver uma funcionalidade ou fazer qualquer alteração no código. A issue deverá ter o nome da funcionalidade em desenvolvimento ou do problema a ser resolvido, e deverá obrigatoriamente estar assinada para algum membro da equipe(caso esteja sendo realizado o pareamento previsto no XP a issue deverá estar assinada para a dupla). A issue deverá ter uma label para indicar o seu estado e após a sua conclusão e integração deverá ser fechada.
