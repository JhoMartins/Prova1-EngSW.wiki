### 1. Procedimentos para Criar um Projeto Maven
* a. No Sts ou no Eclipse, com o plugin M2Eclipse, vamos criar um projeto do tipo Maven com wizard `File` > `New Project` > `Maven` > `Maven Project`;

* b. No Wizard escolha o tipo `maven-archetype-webapp`;

* c. Digite `br.com.livro` no campo `Group Id` e `carros` no campo `Artifact Id`. No campo `Version` aceite o padrão `0.0.1-SNAPSHOT`. Feito isso clique em `Finish` para criar o projeto;

* d. Renomeie o projeto para `Carros`, entre nas propriedades do projeto e selecione o item `Web Project Setting`. No campo `Context root` altere para `Carros`;

* e. Com o projeto já criado, copie todas as classes do projeto que foi feito no capítulo anterior para pasta `_src/main/java_`;

* f. Copie o arquivo `_web.xml_` para a pasta `_/src/main/webapp/WEB-INF_`, pois no `_web.xml_` está configurado o `_jersey_`;

* g. Nas propriedades do projeto, no item `Java Build Path`, garanta que o `JDK1.8`  está sendo utilizado. Por padrão, o STD utiliza JRE compatível com java 1.5, que pode nos causar problemas;

* h. Ainda nas propriedades do projeto, no item `Java Compiller`, altere o nível de compilação para `Java 1.8`;

* i. Altere também no item `Project Faces` para `Java 1.8`.