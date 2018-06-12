### 1. Conectar o projeto ao Angular

* a. No Eclipse, acessar o arquivo `aap.js`, que está no diretório `src` > `main` > `webapp` > `resources` > `js`.

* b. Localizar o seguinte bloco de código nesse arquivo:
`angular.module('AppCarro').constant("APP_CONFIG", {
	"API_REST" : "/rest"
});`

* c. Entre as aspas à frente de `API_REST`, digitar o endereço do projeto:
`angular.module('AppCarro').constant("APP_CONFIG", {
	"API_REST" : "**http://localhost:8080/Carros**/rest"
});`