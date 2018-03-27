# Projeto para uso do JPA

Java Persistence API

Procedimentos
No Mysql Workbench 
1. criar um Diagrama de Entidades e Relacionamentos ([DER_exemploLoja.mwb](https://www.google.com/url?q=https://nuvem.utfpr.edu.br/index.php/s/FANu0ckQNhgm5wt&sa=D&ust=1522176273160000))
2. sincronizar com o gerenciador de banco de dados (crtl + shift + z) e seguir o assistente


No Netbeans

1. criar um novo projeto

2. criar uma Unidade de Persistência (Menu Arquivo->Novo Arquivo->Escolher categoria Persistência->Unidade de Persistência)
2.1 criar a conexão com mysql (se não existir)
2.2 criar a Unidade de Persistência (host: localhost, usuário: root, senha: suaSenha). Testar a conexão. Se concluir sem erros, criará no projeto um pacote chamado META-INF e nele um arquivo chamado Persistence.xml.

3. adicionar a biblioteca do driver do MySql no projeto. No projeto, click em Biblioteca com o botão da direita do mouse e escolha a biblioteca do MySql.

4. importar as entidades do schema (exemploLoja) para o Netbeans
4.1 criar um pacote (pasta) chamado Entidades
4.2 Menu Arquivo -> Novo documento-> categoria persistência - Classes de entidade do banco de dados
4.3 no assistente, adicione as classes de entidade (no exemplo a entidade produto)
4.4 próximo>, desmarque os itens Gerar anotações
4.5 próximo>, escolha o tipo de coleção Java.Util.List e finalize

5. criar a classe de controle (DAO)
5.1 crie um pacote chamado DAOs
5.2 copie dentro desse pacote as classes [DAOGenerico.java](https://www.google.com/url?q=https://nuvem.utfpr.edu.br/index.php/s/dgCwjMwxavj8wY2&sa=D&ust=1522176273163000) e [DAOEspecifico.java](https://www.google.com/url?q=https://nuvem.utfpr.edu.br/index.php/s/Sy1aOZpVB7ZW52P&sa=D&ust=1522176273163000)

5.3 mude o nome da classe DAOEspecifico.java para DAOProduto.java
5.4 ajuste o código

6. crie um pacote chamado GUIs
6.1 copie a classe [GUIProduto.java](https://github.com/rjhalmeman/LP3_2018_JPA/blob/master/src/GUIs/GUIListagemProduto.java) e a classe GUIListagem.java para dentro desse pacote.
6.3 Ajuste o código (corrija os erros)

7. instancie na classe classe main a classe GUIProduto.java
8. copie o pacote icones para o projeto
9. execute

 









