# Política de uso do repositório

# 1.  Política de Branches
O repositório do JBB-Web será dividido em duas branches principais e *n* branches para issues (histórias de usuário) em desenvolvimento.
* A branch *master* será a principal branch do repositório, além de ser a branch que contém a versão estável do projeto. Apenas a equipe de gestão terá permissão para modificá-la.

* A branch *development* será a branch de desenvolvimento, onde o trabalho de toda a equipe será unificado. Caso a branch esteja estável e gere uma build funcional um pull request para a branch *master* deverá ser realizado para que a equipe de gestão possa validar e realizar o merge.

* As outras branches deverão ser criadas para o desenvolvimento de uma issue *x* e devem ter o mesmo nome da issue em questão. Após a conclusão(código estável e devidamente testado) da funcionalidade deverá ser feito o merge na branch *development*.

* No início de cada dia, antes de desenvolver qualquer funcionalidade o desenvolvedor deve atualizar a branch na qual vai trabalhar com a branch *development*, para garantir que a sua branch esteja com todo o trabalho realizado no dia anterior e evitar maiores problemas.

* Ao final de cada dia de trabalho, o desenvolvedor deve submeter um pull request da sua branch *issueX*, com testes, para a branch *development*, assim alguém da equipe de gestão poderá validar o pull request e aceitar ou recusar o mesmo.

Após a conclusão e a integração de cada funcionalidade, deverá ser respeitado o prazo de 5 dias para a exclusão daquela branch.

# 2.  Política de commits
1. Todos os commits devem ser feitos em inglês e com letra maiúscula no início.
2. Todos os commits deverão ser atômicos, ou seja, contemplar o mínimo possível de código, um método por exemplo.
3. Todos os commits devem seguir o seguinte padrão:

```bash
git commit -s
```

Onde após o comando será aberto o editor de texto utilizado pelo usuário e ele deve colocar o seguinte padrão:


>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img921/4092/y2MqzK.png)

Com um título para o commit, o nome da tarefa em desenvolvimento, uma breve descrição para o que foi feito naquele commit e o *Signed-off-by: "Nome do Usuario" <example@email.com>* mesmo se o commit foi dado apenas por uma pessoa. Ao fazer pareamento ou dojo deve haver o *Signed-off-by* com todos os contribuidores.

Para commits pareados deve-se usar:
```
git commit --author user_name
```
Onde user_name é o nome do usuario com o qual você está pareando.

>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img922/1792/mL5vQZ.png)


Exemplificando:

```
git commit --author Nicacioneto
```
Nesse exemplo, o usuario está pareando com 'Nicacioneto'

No git aparecerá assim:
>![Imagem não carregada, por favor verifique sua conexão com a internet](http://imageshack.com/a/img923/8324/48cBtu.png)


A issue deverá obrigatoriamente estar assinada para algum membro da equipe(caso esteja sendo realizado o pareamento previsto no XP a issue deverá estar assinada para a dupla). A issue deverá ter uma label para indicar o seu estado e após a sua conclusão e integração deverá ser fechada.
