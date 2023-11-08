Este sistema foi desenvolvido para gerenciar as operações cotidianas de uma biblioteca, incluindo o empréstimo e a devolução de livros, gerenciamento de usuários e a manutenção do catálogo de livros. Com o objetivo de modernizar e automatizar os processos de uma biblioteca, tornando uma melhor experiência para os usuários.

### Tela do Admin

Na Tela inicial (Livros), na visão do administrador.
Observe que o Administrador tem 2 opções a mais que um usuário comum, que é a opção de Editar (Onde o Admin pode alterar Qualquer einformação do Livro em especifico), e a opção Deletar (Onde o Admin pode deletar aquele Livro em especifico).
![Tela de Livros](docs/Admin-Tela-Livros.png)

Aqui observamos detalhadamente, a visao de como é feita a alteração do Livro, quando clicamos na opção de Editar, em um Livro em especifico, monstra todos os detalhes dele, e que pode-se alterar qualquer informação deste Livro.
![Tela de Livros](docs/Admin-Tela-Livro-Editar.png)

Na Tela de Emprestimo, na visão do administrador.
Observe que o Administrador tem 2 opções a mais que um usuário comum, que é a opção de Editar (Onde o Admin pode alterar as Datas, dentre outras informaçoes sobre o Emprestimo), é a opção de Deletar (Onde o Admin pode deletar aquele Emprestimo em especifico).
![Tela de Empréstimo](docs/Admin-Tela-Emprestimo.png)

Aqui observamos detalhadamente, a visao de como é feita a alteração dos emprestimos, informação que pode ser alterada quando a opção de Editar e acionada.
![Tela de Empréstimo](docs/Admin-Tela-Emprestimo-Editar.png)

Na Tela de Multas, na visão do Administrador não tem muitas diferenças do que na visão do usuario comum, porém na visão do administrador, mostra as multas de TODOS os Usuarios, no caso da visão do usuario mostra apenas a multa dele, caso tenha alguma multa.
![Tela de Multas](docs/Admin-Tela-Multas.png)

Aqui mostra as opções que podem ser selecionadas para pagar a multa. Definimos de forma proposital que o método Pix retorne um erro, para demonstração do funcionamento do padrão Strategy.
![Tela de Multas](docs/Admin-Tela-Multas-Opcoes.png)

Quando logado no admin, em sua visao quando clicado em seu nome de usuario, ele demonsta uma opção a mais que um usuario comum que é a opção de Usuarios, em que nesta opção mostra TODOS os usuarios registrado.
![Tela de Usuários](docs/Admin-Tela-Opcao-Pra-Ver-Usuarios.png)

Na Tela Usuarios, que e uma janela unica do admin, mostra todos os usuarios registrado, o admin tem 2 opções em cada usuario, em que uma delas e o Editar onde o admin pode alterar qualquer informações do usuario, é o Deletar onde o admin pode excluir o usuario.
![Tela de Usuários](docs/Admin-Tela-Usuario.png)

Aqui mostra os detalhes do funcionamento da opção de Editar do admin, em que ele pode editar qualquer informação daquele usuario em especifico.
![Tela de Usuários](docs/Admin-Tela-Criar-Novo-Usuario.png)

### Tela do Usuarios

Na Tela inicial (Livros), na visão do Usuario.
Observe que o Usuario não tem as 3 opções como no Admin, so possui a opção de Emprestar, em que nesta pagina mostra varios Livros que o usuario pode escolher para pegar emprestado. Porém, o usuario so ira conseguir realizar o emprestimo com sucesso se o livro estiver disponivel, ou seja, se a quantidade dele nao estiver sido esgotada.
![Tela de Livros](docs/Usuario-Tela-Livros.png)

Na Tela Emprestimo, na visão do Usuario. Ele possui a opção de devolver o Livro que ele pegou emprestado. Caso ele devolva o livro apos o vencimento de seu emprestimo, ou seja, quando ele ultrapassa o tempo limite para devolver o livro, ele tera que pagar uma multa.
![Tela de Livros](docs/Usuario-Tela-Emprestimo.png)

Na Tela Emprestimo, na visão do Usuario. Mostrara apenas a multa que o usuario possui, ele pode ter varias multas ou nenhuma multa. Caso tenha multa apareçera o valor da multa, e as informações do Livro que ele levou multa.
![Tela de Livros](docs/Usuario-Tela-Multas.png)

Aqui mostra as opções que o usuario possui para poder pagar esta multa.
![Tela de Livros](docs/Usuario-Tela-Multas-Opcoes.png)

Aqui diferente da visão do Admin que pode ver outros usuarios registrados, o usuario so tem a opção de deslogar de sua conta.
![Tela de Livros](docs/Usuario-Tela-Opcoes-Pra-Deslogar.png)

### Tela do Bando De Dados Do Projeto

Tela Geral Do Sistema do Banco de Dados do Projeto
![Tela de Livros](docs/Banco-De-Dados-Tela-Inicial.png)

Aqui vemos as consultas dos Emprestimo
![Tela de Livros](docs/Banco-De-Dados-Tela-Emprestimo.png)

Aqui vemos as consultas dos Livros
![Tela de Livros](docs/Banco-De-Dados-Tela-Livros.png)

Aqui vemos as consultas de Multas, que neste caso nao tem nenhuma pois o print e de antes de fazemos os testes de multa.
![Tela de Livros](docs/Banco-De-Dados-Tela-Multa.png)

Aqui vemos as consultas dos Usuario
![Tela de Livros](docs/Banco-De-Dados-Tela-Usuarios.png)


