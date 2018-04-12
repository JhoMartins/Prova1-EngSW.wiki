### 1. Criando um servlet

* a. Após criado o projeto, localizá-lo na aba `Package Explorer`.

* b. Clicar com o botão direito, e selecionar a opção `New`, e selecionar o tipo `Servlet`.

* c. Se esse tipo de arquivo não aparecer nessa lista, clicar em `Other`.

* d.1. Selecionar a aba `Web`, e clicar em `Servlet` e clicar em `Next`.

* e. No campo `Java Package` coloque o nome do pacote.

* f. No campo `Class Name` coloque o nome da classe que irá utilizar esse servlet.

* g. Clicar em `Finish`.

* h. Será criada uma tela referente ao Servlet, nesta tela na seção `protected void doGet`

* i Digite as seguintes linhas: `String nome = request.getParameter("nome");`
		                `String sobrenome = request.getParameter("sobrenome");`
		                `response.getWriter().print("Olá Mundo !" + nome + sobrenome);`

* j. Clicar em `Run Servlet`, que fica localizado na aba superior da tela para testar o seu Servlet.

* k. Irá aparecer uma nova janela apresentando a mensagem que foi digitada anteriormente.