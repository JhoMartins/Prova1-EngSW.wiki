# Procedimentos para Criar um Projeto Maven
* a. No Sts ou no Eclipse, com o plugin M2Eclipse, vamos criar um projeto do tipo Maven com wizard `File` > New Project>Maven>Maven Project**

* b. No Wizard escolha o tipo **maven-archetype-webapp**,A palavra archetype é referente a um plugin que gera o código do projeto web,Na verdade, o Maven é independente de IDE, e você pode crair, compilar e distribuir projetos, tudo por linha de comando, portanto, neste caso,o Eclipse ou o STS estão apenas simplificando o trabalho.

* c. Digite br.com.livro no campo **Group Id** e carros no campo **Artifact Id**. No campo **Version** aceite o padrão **0.0.1-SNAPSHOT**. Feito isso clique em **Finish** para criar o projeto.
Renomei o projeto para **Carros**,Entre nas propriedades do projeto e selecione o item **Web Project Setting**. No campo
**Context root** Altere para **Carros**

* d. Com o projeto já criado, copie todas as classes do projeto que foi feito no capitulo anterior para pasta _src/main/java_.
copie o arquivo _web.xml_ para a pasta _/src/main/webapp/WEB-INF _, pois no _web.xml_ está configurado o _jersey_.
Nas propriedades do projeto, no intem **Java Build Path**, Garanta que o JDK1.8  está sendo utilizado,Por padrão, o STD utiliza JRE compativél com java 1.5, que pode nos causar problemas.

* e. Ainda nas propriedades do projeto, no item **Java Compiller**,altere o nivel de compilação para Java 1.8.

* f. Altere também no item **Project Faces** para Java 1.8, pois essa informação é utilizada nas configurações do projeto web.