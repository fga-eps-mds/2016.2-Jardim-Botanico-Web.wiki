# Política de uso do repositório

# 1.  Política de Branches
O repositório do JBB-Web será dividido em duas branches principais e *n* branches para funcionalidades em desenvolvimento.
* A branch *master* será a principal branch do repositório, além de ser a branch que contém a versão estável do projeto. Apenas a equipe de gestão terá permissão para modificá-la.

* A branch *development* será a branch de desenvolvimento, onde o trabalho de toda a equipe será unificado. Caso a branch esteja estável e gere uma build funcional a equipe de desenvolvimento deve comunicar a equipe de gestão para que seja feito o merge ou submeter um pull request para a branch *master* para que a equipe de gestão possa validar e realizar o merge.

* As outras branches deverão ser criadas para o desenvolvimento de uma funcionalidade *x* e devem ter o mesmo nome da funcionalidade em questão. Após a conclusão(código estável e devidamente testado) da funcionalidade deverá ser feito o merge na branch *development*.

Após o merge de cada funcionalidade deverá ser respeitado o prazo de 5 dias para a exclusão daquela branch.

# 2.  Política de commits
1. Todos os commits devem ser feitos em inglês e com letra maiúscula no início.
2. Todos os commits deverão ser atômicos, ou seja, contemplar o mínimo possível de código, um método por exemplo.
3. Todos os commits devem seguir o seguinte padrão:

>git commit

Onde após o comando será aberto o editor de texto utilizado pelo usuário e ele deve colocar o seguinte padrão:

[Exemplo](http://imgur.com/Nx1i1Km)

Com um título para o commit, geralmente o nome da funcionalidade/caso de uso sendo desenvolvido e uma breve descrição para o que foi feito naquele commit.

# 3.  Issues
É desejável que toda a equipe utilize issues para indicar onde está trabalhando. Sendo esta uma prática opcional, mas fortemente recomendada. A issue deverá ter o nome da funcionalidade em desenvolvimento ou do problema a ser resolvido, e deverá obrigatoriamente estar assinada para algum membro da equipe. A issue deverá ter uma label para indicar o seu estado e após a sua conclusão deverá ser fechada.