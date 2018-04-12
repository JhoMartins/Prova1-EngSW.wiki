### 1. Instalação e configuração do JDK:
* a. Executar o arquivo `jdk-8u161-nb-8_2-windows-x64` e prosseguir com a instalação até o final;

* b. Abrir o menu iniciar e digitar "Editar as variáveis de ambiente de sistema" e selecionar a opção que será exibida.

* c. Na aba `Avançado`, clicar no botão `Variáveis de Ambiente`;

* d. Criar ou editar a variável `PATH`, inserindo em `Valor da variável` o caminho da pasta de instalação do Java (Ex.: `C:\Program Files\Java\jdk1.8.0_161\bin`)

* e. Criar ou editar a variável "JAVA_HOME" inserindo em "Valor da variável" o caminho da pasta de instalação do Java (Ex.: C:\Program Files\Java\jdk1.8.0_161)

* f. Verificar se o JDK foi instalado e as variáveis configuradas corretamente acessando o prompt de comando e digitando o comando "javac". O prompt de comando deverá retornar uma resposta.


### 2. Instalação do Eclipse IDE:

* a. Copiar o arquivo zip `eclipse-jee-oxygen-2-win32-x86_64` no diretório `C:`;

* b. Extrair o conteúdo do arquivo zip no diretório `C:`;

* c. Acessar a pasta extraída;

* d. Clicar com o botão direito no arquivo `eclipse.exe` ir até a opção `Enviar para` e clicar em `Área de Trabalho` para criar o atalho do software.


### 3. Aceitar o convite para colaborar no projeto `UnimepEngSw02` do GitHub:

* a. Informar o e-mail referente à sua conta no GitHub;

* b. Aceitar o convite enviado no e-mail.


### 4. Instalação do Apache Tomcat:

* a. Executar o arquivo `apache-tomcat-8.5.29`;

* b. Prosseguir com a instalação até que o software solicite o caminho da JDK ou JRE. Clicar no botão `...` e selecionar o caminho da pasta de instalação do JDK instalado anteriormente (Ex.: `C:\Program Files\Java\jdk1.8.0_161`);

* c. Prosseguir com a instalação até finalizar.

### 5. Configurar a versão do JDK e JRE no Eclipse

* a. Acessar o menu superior Window > Preferences;

* b. Expandir o menu Java e clicar em Installed JREs;

* c. Caso não exista nenhuma versão JRE configurada:

- c.1. Clicar em `Add`;

- c.2. Selecionar `Standard VM` e clicar em `Next`;

- c.3. Clicar em `Directory` e localizar a pasta de instalação da versão atual do JDK (localizada por padrão em `C:\Program Files\Java\jdk[versão]`).

* d. Caso já exista uma versão `JRE`, porém, ela tenha que ser atualizada:

- d.1. Clicar em `Search`;

- d.2. Localizar a pasta de instalação da versão atual do JDK (localizada por padrão em `C:\Program Files\Java\jdk[versão]`) e clicar em OK.

* e. Clicar em `Apply and Close`.


### 6. Configurar o Apache Tomcat no Eclipse

* a. Acessar o menu superior Window > Preferences;

* b. Expandir o menu Server e clicar em Runtime Environments;

* c. Caso não exista nenhum versão do Apache Tomcat;

- c.1. Clicar em `Add`;

- c.2. Expandir o menu `Apache`; 

- c.3. Selecionar a versão desejada e clicar em Next;

- c.4. Clicar em Browse... e localizar a pasta de instalação da versão atual do ApacheTomcat (localizada por padrão em `C:\Program Files\Apache Software Foundation`), após selecionada a versão clicar em `Finish`.

* d. Caso já exista uma versão do `ApacheTomcat`, porém, ela tenha que ser atualizada:

- d.1. Clicar em `Search`;

- d.2. Localizar a pasta de instalação da versão atual do ApacheTomcat (localizada por padrão em `C:\Program Files\Apache Software Foundation`) e clicar em `Ok`;

* e. Clicar em `Apply and Close`;

* f. Após fechada a tela de configuração, ir na aba `Servers` no menu inferior;

* g. Selecionar o Tomcat da versão desejada;

* h. Clicar com o mouse direito e selecionar a opção `Start`;

### 7. Iniciar um novo Dynamic Web Project

* a. Acessar o Eclipse e acessar o menu `New > Dynamic Web Project`;

* b. Prosseguir e finalizar para iniciar o projeto;

* c. Acessar o menu `Servers` para configurar o servidor Apache;

* d. Selecionar o `Apache Tomcat 8.5`, que foi instalado anteriormente, e clicar em `Next`;

* e. Clicar no botão `Browse` e selecionar a pasta de instalação do Apache Tomcat;

* f. Manter a JRE padrão e clicar em `Next`;

* g. Clicar em `Finish`.

### 7.1 - Criando um arquivo JSP

* h. Após criado o projeto, localizá-lo na aba ´Package Explorer´.

* i. Clicar com o botão direito, e selecionar a opção `New´, e selecionar o tipo ´JSP File´.

* j. Se esse tipo de arquivo não aparecer nessa lista, clicar em ´Other´.

- j.1. Selecionar a aba ´Web´, e clicar em ´JSP File´ e clicar em ´Next´.

* k. Renomear o arquivo para ´Index.jsp´ e clicar em ´Finish´.

* l. Localizar a seção ´<body>´do arquivo e digitar ´Hello World´dentro desta seção.

* m. Clicar em ´Run Index.jsp´, que fica localizado na aba superior da tela.

* n. Irá aparecer uma nova janela apresentando a mensagem que foi digitada anteriormente.

### 7.3 - Criando um servlet

* o. Após criado o projeto, localizá-lo na aba ´Package Explorer´.

* p. Clicar com o botão direito, e selecionar a opção `New´, e selecionar o tipo ´Servlet´.

* q. Se esse tipo de arquivo não aparecer nessa lista, clicar em ´Other´.

* q.1. Selecionar a aba ´Web´, e clicar em ´Servlet´ e clicar em ´Next´.

* r. No campo ´Java Package´ coloque o nome do pacote.

* s. No campo ´Class Name´ coloque o nome da classe que irá utilizar esse servlet.

* t. Clicar em ´Finish´.

* u. Será criada uma tela referente ao Servlet, nesta tela na seção ´protected void doGet´

* u.1. Digite as seguintes linhas: ´String nome = request.getParameter("nome");´
		                    ´String sobrenome = request.getParameter("sobrenome");´
		                    ´response.getWriter().print("Olá Mundo !" + nome + sobrenome);´

* v. Clicar em ´Run Servlet´, que fica localizado na aba superior da tela.

* w. Irá aparecer uma nova janela apresentando a mensagem que foi digitada anteriormente.